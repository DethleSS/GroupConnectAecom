# Шаги после миграции на .NET 8

Эта инструкция описывает **что нужно сделать для развертывания** после того, как код мигрирован с .NET Core 3.1 на .NET 8.

---

## Сводка изменений в коде

| Что изменилось | Было | Стало |
|---|---|---|
| .NET SDK | 3.1.108 | 8.0.404 |
| Target Framework | `netcoreapp3.1` / `netstandard2.1` | `net8.0` |
| Azure Functions | v3 | v4 |
| Bot Builder SDK | 4.9.3 | 4.22.7 |
| Identity.Web | 0.1.3-preview | 2.17.5 |
| Node.js (Azure) | 12.18.0 | ~18 |
| `node-sass` | 4.14.1 | заменён на `sass` 1.71.0 |
| ARM-шаблон | Functions ~3, нет netFrameworkVersion | Functions ~4, netFrameworkVersion v8.0 |

---

## Step 1. Проверить локальную сборку

Убедитесь, что решение собирается без ошибок на вашей машине:

```bash
cd microsoft-teams-apps-groupconnect
dotnet build Source/Microsoft.Teams.Apps.DIConnect.sln -c Release
```

**Ожидаемый результат:** `Build succeeded. 0 Error(s)`

> Если .NET 8 SDK не установлен: `brew install dotnet@8` (macOS) или скачайте с https://dotnet.microsoft.com/download/dotnet/8.0

---

## Step 2. Закоммитить и запушить изменения

```bash
git add -A
git commit -m "Migrate to .NET 8, Azure Functions v4, update all dependencies"
git push origin main
```

> ⚠️ Если у вас настроен **Git Deployment** (Source Control в App Service привязан к репозиторию), то push автоматически запустит деплой. В этом случае переходите сразу к **Step 5** для проверки.

---

## Step 3. Обновить настройки Azure App Service

Зайдите в **Azure Portal** → ваш App Service (`aecomgroupconnect`):

### 3.1 Обновить .NET runtime stack

1. Перейдите **Settings** → **Configuration** → вкладка **General settings**
2. Убедитесь, что:
   - **Stack:** `.NET`
   - **Stack version:** `.NET 8 (LTS)`  
   - (**НЕ** .NET Core 3.1 — этот runtime уже удалён из Azure)
3. Нажмите **Save** → **Continue** (app перезапустится)

### 3.2 Обновить Node.js версию

1. Всё ещё в **Configuration** → вкладка **Application settings**
2. Найдите `WEBSITE_NODE_DEFAULT_VERSION`
3. Измените значение на `~18` (если ARM-шаблон уже переразвёртывался — значение уже обновлено)
4. Нажмите **Save**

### 3.3 Добавить NODE_OPTIONS (если React не собирается)

> Это нужно, если при деплое React SPA падает с ошибкой `ERR_OSSL_EVP_UNSUPPORTED` (webpack 4 не совместим с OpenSSL 3.0 в Node 17+).

1. В **Application settings** нажмите **+ New application setting**
2. Добавьте:
   - **Name:** `NODE_OPTIONS`  
   - **Value:** `--openssl-legacy-provider`
3. Нажмите **Save**

> Скрипт `deploy.app.cmd` уже обновлён и устанавливает эту переменную при сборке React, но на всякий случай можно добавить и в App Settings.

---

## Step 4. Обновить настройки Function Apps

Для **каждого** из трёх Function App:
- `aecomgroupconnect-prep-function`
- `aecomgroupconnect-function`
- `aecomgroupconnect-data-function`

### 4.1 Runtime stack

1. **Settings** → **Configuration** → **General settings**
2. Убедитесь, что:
   - **Runtime stack:** `.NET`
   - **Version:** `.NET 8 Isolated` или `.NET 8 (LTS)` — выберите **`.NET 8 (LTS) In-process`**
3. Нажмите **Save**

### 4.2 Functions Runtime Version

1. **Configuration** → **Application settings**
2. Найдите `FUNCTIONS_EXTENSION_VERSION`
3. Значение должно быть `~4` (**НЕ** `~3`)
4. Если значение `~3` — измените на `~4`
5. Нажмите **Save**

> ⚠️ **Важно:** Azure Functions v3 (.NET Core 3.1) больше не поддерживается. Функции не запустятся, если оставить `~3`.

---

## Step 5. Переразвернуть ARM-шаблон (рекомендуется)

Самый надёжный способ обновить все настройки разом — **переразвернуть ARM-шаблон**.  
Шаблон `Deployment/azuredeploy.json` уже обновлён и содержит:

- `FUNCTIONS_EXTENSION_VERSION: ~4`
- `netFrameworkVersion: v8.0`
- `WEBSITE_NODE_DEFAULT_VERSION: ~18`

### Через Azure Portal

1. **Azure Portal** → **Deploy a custom template**
2. Загрузите `Deployment/azuredeploy.json`
3. Заполните те же параметры, что при первом развертывании
4. **Ресурсы НЕ будут удалены** — ARM-шаблон работает в инкрементальном режиме и обновит только изменённые свойства

### Через Azure CLI

```bash
az deployment group create \
  --resource-group rg-groupconnect \
  --template-file Deployment/azuredeploy.json \
  --parameters \
    baseResourceName="aecomgroupconnect" \
    userClientId="ac8e1a50-a864-4b37-8ebd-03d735b5345f" \
    userClientSecret="<USER_CLIENT_SECRET>" \
    authorClientId="b27bdd21-4aab-445c-8b12-91e172dc86a5" \
    authorClientSecret="<AUTHOR_CLIENT_SECRET>" \
    teamLink="<TEAM_LINK>" \
    tenantId="<TENANT_ID>" \
    gitRepoUrl="<YOUR_GIT_REPO_URL>" \
    gitBranch="main"
```

---

## Step 6. Развернуть код приложения

### Вариант A: Git Deployment (автоматически)

Если App Service привязан к Git-репозиторию, деплой начнётся автоматически после push. Проверьте статус:

1. **Azure Portal** → App Service → **Deployment Center**
2. Смотрите **Logs** — должен быть статус `Success`

### Вариант B: ZIP Deploy (вручную)

Если Git Deployment не настроен или не работает:

```bash
# 1. Сборка React SPA
cd Source/DIConnect/ClientApp
npm install
NODE_OPTIONS=--openssl-legacy-provider npm run build
cd ../../..

# 2. Публикация .NET
dotnet publish Source/DIConnect/Microsoft.Teams.Apps.DIConnect.csproj \
  -c Release -o ./publish/app

# 3. Деплой App Service
az webapp deploy \
  --resource-group rg-groupconnect \
  --name aecomgroupconnect \
  --src-path ./publish/app \
  --type zip
```

### Вариант C: ZIP Deploy для Function Apps

```bash
# Prep Function
dotnet publish Source/DIConnect.Prep.Func/Microsoft.Teams.Apps.DIConnect.Prep.Func.csproj \
  -c Release -o ./publish/prep-func
cd publish/prep-func && zip -r ../prep-func.zip . && cd ../..
az functionapp deployment source config-zip \
  --resource-group rg-groupconnect \
  --name aecomgroupconnect-prep-function \
  --src ./publish/prep-func.zip

# Send Function
dotnet publish Source/DIConnect.Send.Func/Microsoft.Teams.Apps.DIConnect.Send.Func.csproj \
  -c Release -o ./publish/send-func
cd publish/send-func && zip -r ../send-func.zip . && cd ../..
az functionapp deployment source config-zip \
  --resource-group rg-groupconnect \
  --name aecomgroupconnect-function \
  --src ./publish/send-func.zip

# Data Function
dotnet publish Source/DIConnect.Data.Func/Microsoft.Teams.Apps.DIConnect.Data.Func.csproj \
  -c Release -o ./publish/data-func
cd publish/data-func && zip -r ../data-func.zip . && cd ../..
az functionapp deployment source config-zip \
  --resource-group rg-groupconnect \
  --name aecomgroupconnect-data-function \
  --src ./publish/data-func.zip
```

---

## Step 7. Проверить развертывание

### 7.1 App Service

1. **Azure Portal** → App Service → **Overview** → нажмите на URL
2. Должна открыться страница приложения **без ошибки 500.30**
3. Проверьте **Log stream** — не должно быть ошибок при старте

### 7.2 Function Apps

Для каждого Function App:

1. **Azure Portal** → Function App → **Functions**
2. Убедитесь, что функции появились в списке:

| Function App | Ожидаемые функции |
|---|---|
| `*-prep-function` | PrepareToSendFunction, ExportFunction, PreparePairUpMatchesToSendFunction |
| `*-function` | SendFunction, SendPairUpNotificationFunction |
| `*-data-function` | DIConnectDataFunction, DIConnectCleanUpFunction |

> Если функции **не появились**: проверьте `FUNCTIONS_EXTENSION_VERSION` = `~4` и перезапустите Function App.

### 7.3 Бот в Teams

1. Откройте **Microsoft Teams**
2. Найдите бот **Group Connect** 
3. Отправьте сообщение — бот должен ответить
4. Откройте вкладку — React SPA должен загрузиться

---

## Step 8. Обновить CI/CD пайплайн (если используете Azure DevOps)

Файл `azure-pipelines.yml` использует устаревшие настройки. Обновите:

### Было:
```yaml
- task: UseDotNet@2
  displayName: '.NET Core 3.1.x'
  inputs:
    version: '3.1.x'
    packageType: sdk
```

### Стало:
```yaml
- task: UseDotNet@2
  displayName: '.NET 8.0.x'
  inputs:
    version: '8.0.x'
    packageType: sdk
```

### Также:
- Удалите `demands: msbuild, visualstudio` из `pool` (не нужны для `dotnet build`)
- Задача `RoslynAnalyzers@2` с `msBuildVersion: '16.0'` может не работать — замените на встроенный анализ через `dotnet build`
- Задача `TSLint@1` устарела — TSLint заменён на ESLint (можно убрать или заменить)

---

## Возможные проблемы и решения

### ❌ HTTP Error 500.30 — ANCM In-Process Start Failure

**Причина:** Выбран неправильный .NET runtime stack в App Service.

**Решение:**
- App Service → Configuration → General settings → Stack version = **.NET 8 (LTS)**
- Перезапустите App Service

### ❌ Functions не появляются в списке

**Причина:** `FUNCTIONS_EXTENSION_VERSION` всё ещё `~3`.

**Решение:**
- Измените на `~4` в Application settings
- Перезапустите Function App

### ❌ React SPA не собирается: `ERR_OSSL_EVP_UNSUPPORTED`

**Причина:** webpack 4 (CRA 3.x) несовместим с OpenSSL 3.0 в Node.js 17+.

**Решение:**
- Добавьте `NODE_OPTIONS=--openssl-legacy-provider` в App Settings  
- Скрипт `deploy.app.cmd` уже обновлён и делает это автоматически

### ❌ `System.IO.FileNotFoundException: Could not load file or assembly 'Microsoft.Identity.Web'`

**Причина:** Старые dll остались в папке деплоя.

**Решение:**
- Выполните **Clean Deploy**: удалите содержимое `wwwroot` в Kudu Console (`https://<app>.scm.azurewebsites.net`) и переразверните

### ❌ 401 Unauthorized при входе в приложение

**Причина:** Application ID URI или Redirect URI не обновлены.

**Решение:**
1. Azure AD → Author Bot App Registration → Expose an API
2. Application ID URI: `api://aecomgroupconnect.azurewebsites.net/b27bdd21-4aab-445c-8b12-91e172dc86a5`
3. Authentication → Redirect URI: `https://aecomgroupconnect.azurewebsites.net/signin-simple-end`
4. Manifest → `accessTokenAcceptedVersion`: `2`

### ❌ NuGet restore ошибки при деплое

**Причина:** Kudu может использовать старый SDK.

**Решение:**
- Добавьте App Setting: `SCM_BUILD_ARGS=-p:KuduDeployment=1`
- Или используйте ZIP Deploy (Step 6, Вариант B) вместо Git Deploy

---

## Чеклист ✅

- [ ] Локальная сборка проходит без ошибок (`dotnet build -c Release`)
- [ ] Изменения закоммичены и запушены
- [ ] App Service → General settings → Stack = **.NET 8 (LTS)**
- [ ] App Service → Application settings → `WEBSITE_NODE_DEFAULT_VERSION` = `~18`
- [ ] Function Apps → Application settings → `FUNCTIONS_EXTENSION_VERSION` = `~4`
- [ ] Function Apps → General settings → Runtime = **.NET 8**
- [ ] Код развёрнут (Git Deploy / ZIP Deploy)
- [ ] App Service открывается без ошибки 500
- [ ] Функции отображаются в Function Apps
- [ ] Бот отвечает в Teams
- [ ] React вкладка загружается
- [ ] (Опционально) `azure-pipelines.yml` обновлён для .NET 8
