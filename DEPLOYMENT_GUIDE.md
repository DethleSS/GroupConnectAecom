# Полная инструкция по развертыванию Group Connect

## Содержание

1. [Предварительные требования](#1-предварительные-требования)
2. [Регистрация приложений в Azure AD](#2-регистрация-приложений-в-azure-ad)
   - 2.1 [User Bot App Registration](#21-user-bot-app-registration)
   - 2.2 [Author Bot App Registration](#22-author-bot-app-registration)
3. [Создание команды администраторов в Teams](#3-создание-команды-администраторов-в-teams)
4. [Развертывание ARM-шаблона в Azure](#4-развертывание-arm-шаблона-в-azure)
5. [Настройка Azure Language Service (QnA)](#5-настройка-azure-language-service-qna)
6. [Настройка App Registration после развертывания](#6-настройка-app-registration-после-развертывания)
7. [Создание и загрузка Teams App Manifest](#7-создание-и-загрузка-teams-app-manifest)
8. [Проверка развертывания](#8-проверка-развертывания)
9. [Устранение неполадок](#9-устранение-неполадок)

---

## 1. Предварительные требования

| Требование | Описание |
|---|---|
| **Подписка Azure** | Активная подписка с правами на создание ресурсов (Contributor или Owner) |
| **Microsoft 365 tenant** | Tenant с лицензиями Teams |
| **Права в Azure AD** | Global Admin или Application Administrator для создания App Registrations |
| **Права в Teams** | Teams Admin для загрузки custom apps |
| **.NET SDK 8.0** | Для локальной сборки (опционально) |
| **Node.js 18.x+** | Для сборки React клиента (опционально) |

---

## 2. Регистрация приложений в Azure AD

Необходимо создать **два** App Registration: один для пользовательского бота (User Bot), другой для авторского бота (Author Bot).

### 2.1 User Bot App Registration

1. Откройте [Azure Portal](https://portal.azure.com) → **Azure Active Directory** → **App registrations** → **New registration**

2. Заполните:
   - **Name:** `Group Connect - User Bot`
   - **Supported account types:** `Accounts in this organizational directory only (Single tenant)`
   - **Redirect URI:** оставьте пустым

3. Нажмите **Register**

4. **Запишите значения:**
   - `Application (client) ID` — это будет параметр `userClientId`
   - `Directory (tenant) ID` — это будет параметр `tenantId`

5. Перейдите в **Certificates & secrets** → **New client secret**:
   - **Description:** `Group Connect User Bot Secret`
   - **Expires:** выберите подходящий срок (рекомендуется 24 месяца)
   - Нажмите **Add**
   - **Скопируйте значение секрета сразу!** — это будет параметр `userClientSecret`

6. Перейдите в **API permissions** → **Add a permission** → **Microsoft Graph** → **Delegated permissions**, добавьте:
   - `openid`
   - `profile`
   - `offline_access`
   - `User.Read`

7. Перейдите в **API permissions** → **Add a permission** → **Microsoft Graph** → **Application permissions**, добавьте:
   - `User.Read.All`
   - `Group.Read.All`
   - `TeamsAppInstallation.ReadWriteForUser.All`
   - `AppCatalog.Read.All`

8. Нажмите **Grant admin consent for [Your Organization]**

### 2.2 Author Bot App Registration

1. Откройте **Azure Active Directory** → **App registrations** → **New registration**

2. Заполните:
   - **Name:** `Group Connect - Author Bot`
   - **Supported account types:** `Accounts in this organizational directory only (Single tenant)`
   - **Redirect URI:** оставьте пустым (настроим после развертывания)

3. Нажмите **Register**

4. **Запишите значения:**
   - `Application (client) ID` — это будет параметр `authorClientId`

5. Перейдите в **Certificates & secrets** → **New client secret**:
   - **Description:** `Group Connect Author Bot Secret`
   - **Expires:** выберите подходящий срок
   - **Скопируйте значение секрета!** — это будет параметр `authorClientSecret`

6. Перейдите в **API permissions** → **Add a permission** → **Microsoft Graph** → **Delegated permissions**, добавьте:
   - `openid`
   - `profile`
   - `offline_access`
   - `User.Read`
   - `Group.Read.All`

7. Перейдите в **API permissions** → **Add a permission** → **Microsoft Graph** → **Application permissions**, добавьте:
   - `User.Read.All`
   - `Group.Read.All`
   - `GroupMember.Read.All`
   - `TeamsAppInstallation.ReadWriteForUser.All`
   - `AppCatalog.Read.All`

8. Нажмите **Grant admin consent for [Your Organization]**

9. Перейдите в **Expose an API**:
   - Нажмите **Set** рядом с Application ID URI
   - **Пока оставьте значение по умолчанию** `api://<client-id>` — мы обновим его после развертывания на `api://<appDomain>`
   - Нажмите **Add a scope**:
     - **Scope name:** `access_as_user`
     - **Who can consent:** Admins and users
     - **Admin consent display name:** `Access Group Connect as user`
     - **Admin consent description:** `Allow the app to access Group Connect on behalf of the signed-in user`
     - **User consent display name:** `Access Group Connect`
     - **User consent description:** `Allow the app to access Group Connect on your behalf`
     - **State:** Enabled

10. В разделе **Authorized client applications**, добавьте оба Teams клиент ID:
    - `1fec8e78-bce4-4aaf-ab1b-5451cc387264` (Teams desktop/mobile)
    - `5e3ce6c0-2b1f-4285-8d4b-75ee78787346` (Teams web)
    - Для каждого выберите scope `access_as_user`

---

## 3. Создание команды администраторов в Teams

1. Откройте **Microsoft Teams**
2. Создайте новую команду (Team), например: **Group Connect - Admin**
3. Добавьте в неё всех администраторов приложения
4. Получите ссылку на команду:
   - Нажмите **⋯** (три точки) рядом с названием команды
   - Выберите **Get link to team**
   - **Скопируйте ссылку** — это будет параметр `teamLink`
   - Ссылка должна начинаться с `https://teams.microsoft.com/l/team/`

---

## 4. Развертывание ARM-шаблона в Azure

### 4.1 Через Azure Portal

1. Нажмите кнопку ниже или перейдите в Azure Portal → **Deploy a custom template**:

   [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template)

2. Выберите **Build your own template in the editor**

3. Загрузите файл `Deployment/azuredeploy.json` из репозитория

4. Нажмите **Save**, затем заполните параметры:

| Параметр | Значение | Пример |
|---|---|---|
| **Subscription** | Ваша подписка Azure | — |
| **Resource group** | Создайте новую или выберите существующую | `rg-groupconnect` |
| **Region** | Ближайший регион | `East US` |
| **baseResourceName** | Базовое имя для всех ресурсов (только буквы и цифры, маленькие) | `aecomgroupconnect` |
| **userClientId** | Client ID из шага 2.1 | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` |
| **userClientSecret** | Client Secret из шага 2.1 | `ваш_секрет` |
| **authorClientId** | Client ID из шага 2.2 | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` |
| **authorClientSecret** | Client Secret из шага 2.2 | `ваш_секрет` |
| **teamLink** | Ссылка на команду из шага 3 | `https://teams.microsoft.com/l/team/...` |
| **tenantId** | Directory (Tenant) ID из шага 2.1 | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` |
| **appDisplayName** | Отображаемое имя приложения | `Group Connect` |
| **gitRepoUrl** | URL вашего Git-репозитория | `https://github.com/...` |
| **gitBranch** | Ветка для деплоя | `main` |

> **Примечание:** Остальные параметры можно оставить по умолчанию.

5. Нажмите **Review + create** → **Create**

6. Дождитесь завершения развертывания (≈ 10–15 минут)

### 4.2 Через Azure CLI

```bash
# Логин
az login

# Создание группы ресурсов
az group create --name rg-groupconnect --location "East US"

# Развертывание
az deployment group create \
  --resource-group rg-groupconnect \
  --template-file Deployment/azuredeploy.json \
  --parameters \
    baseResourceName="aecomgroupconnect" \
    userClientId="<USER_CLIENT_ID>" \
    userClientSecret="<USER_CLIENT_SECRET>" \
    authorClientId="<AUTHOR_CLIENT_ID>" \
    authorClientSecret="<AUTHOR_CLIENT_SECRET>" \
    teamLink="<TEAM_LINK>" \
    tenantId="<TENANT_ID>" \
    gitRepoUrl="<YOUR_GIT_REPO_URL>" \
    gitBranch="main"
```

### 4.3 Что создаётся

После развертывания ARM-шаблона будут созданы следующие ресурсы:

| Ресурс | Имя | Назначение |
|---|---|---|
| **App Service** | `{baseResourceName}` | Основное веб-приложение (бот + React SPA) |
| **App Service Plan** | `{baseResourceName}` | Хостинг-план |
| **Function App** | `{baseResourceName}-prep-function` | Подготовка отправки уведомлений |
| **Function App** | `{baseResourceName}-function` | Отправка уведомлений |
| **Function App** | `{baseResourceName}-data-function` | Обработка данных и очистка |
| **Storage Account** | `{unique-string}` | Хранение данных (Table Storage, Blobs) |
| **Service Bus** | `{baseResourceName}` | Очереди сообщений |
| **Application Insights** | `{baseResourceName}` | Мониторинг и логирование |
| **Key Vault** | `{baseResourceName}vault` | Хранение секретов |
| **Bot Service (user)** | `{baseResourceName}` | Регистрация пользовательского бота |
| **Bot Service (author)** | `{baseResourceName}-author` | Регистрация авторского бота |
| **Cognitive Services** | `{baseResourceName}-lang` | Azure Language Service (QnA) |
| **Azure AI Search** | `{baseResourceName}-search` | Индекс для Custom Question Answering |

### 4.4 Запишите выходные данные (Outputs)

После успешного развертывания, на вкладке **Outputs** скопируйте:

- **appDomain** — например `aecomgroupconnect.azurewebsites.net`
- **authorBotId** — Client ID авторского бота
- **userBotId** — Client ID пользовательского бота
- **languageServiceEndpoint** — URL Language Service

---

## 5. Настройка Azure Language Service (QnA)

Шаблон автоматически создаёт **Azure Language Service** и связанный с ним **Azure AI Search** (Basic tier). Azure AI Search необходим как хранилище для Custom Question Answering.

### 5.1 Проверка связи Language Service ↔ Azure AI Search

1. Откройте Azure Portal → ваш Language Service ресурс (`{baseResourceName}-lang`)
2. Перейдите в **Features** (или **Resource Management** → **Features**)
3. Убедитесь, что **Custom question answering** включён и привязан к `{baseResourceName}-search`

> Если связь не установилась автоматически:
> 1. Нажмите **Enable custom question answering**
> 2. Выберите Azure Search ресурс `{baseResourceName}-search` из списка
> 3. Нажмите **Apply**

### 5.2 Создание Knowledge Base

1. Перейдите на [Language Studio](https://language.cognitive.azure.com/)

2. Войдите с учётной записью Azure

3. Выберите ваш Azure ресурс Language Service (`{baseResourceName}-lang`)

4. Нажмите **Create new** → **Custom question answering**

5. Создайте Knowledge Base:
   - Добавьте пары вопрос-ответ, касающиеся вашей организации и групп сотрудников
   - Например:
     - Q: *Как создать новую группу?*
     - A: *Перейдите на вкладку "Discover groups" и нажмите кнопку "Create new group"*

6. Нажмите **Deploy** для публикации Knowledge Base

7. Скопируйте **Project name** (он нужен приложению как QnA Knowledge Base ID)

> **Примечание:** Ключ подписки (`QnAMakerSubscriptionKey`) и URL эндпоинта автоматически настраиваются через Key Vault при развертывании.

---

## 6. Настройка App Registration после развертывания

После развертывания нужно обновить Author Bot App Registration, указав реальный домен приложения.

### 6.1 Обновление Application ID URI

> ⚠️ **Важно:** Домен `azurewebsites.net` не является верифицированным в вашем тенанте. Формат `api://{domain}` **не сработает**. Нужно использовать формат `api://{domain}/{clientId}`.

1. Откройте **Azure AD** → **App registrations** → **Group Connect - Author Bot**

2. Перейдите в **Manifest** (JSON-манифест приложения)

3. Найдите поле `"requestedAccessTokenVersion"` и убедитесь, что оно равно `2`:
   ```json
   "accessTokenAcceptedVersion": 2
   ```
   Если стоит `null` — измените на `2` и нажмите **Save**

4. Перейдите в **Expose an API**

5. Нажмите **Edit** рядом с Application ID URI

6. Измените значение на:
   ```
   api://groupconnectaecom.azurewebsites.net/{authorClientId}
   ```
   Например: `api://groupconnectaecom.azurewebsites.net/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`
   
   (замените `groupconnectaecom` на ваш `baseResourceName`, а `{authorClientId}` на реальный Client ID автор-бота)

7. Нажмите **Save**

### 6.2 Добавление Redirect URI

1. Перейдите в **Authentication** → **Add a platform** → **Web**

2. Добавьте Redirect URI:
   ```
   https://aecomgroupconnect.azurewebsites.net/signin-simple-end
   ```

3. В разделе **Implicit grant and hybrid flows**, включите:
   - ✅ **ID tokens**

4. Нажмите **Save**

---

## 7. Создание и загрузка Teams App Manifest

Необходимо создать **два манифеста**: для пользователей и для авторов.

### 7.1 Манифест пользовательского бота (Users)

1. Откройте файл `Manifest/manifest_users.json`

2. Замените плейсхолдеры:

| Плейсхолдер | Замена | Пример |
|---|---|---|
| `<<botId>>` | userClientId из шага 2.1 | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` |
| `<<appDomain>>` | Домен App Service (из Outputs) | `aecomgroupconnect.azurewebsites.net` |
| `<<companyName>>` | Название вашей компании | `AECOM` |
| `<<websiteUrl>>` | URL сайта компании | `https://aecom.com` |
| `<<privacyUrl>>` | URL политики конфиденциальности | `https://aecom.com/privacy` |
| `<<termsOfUseUrl>>` | URL условий использования | `https://aecom.com/terms` |

3. Убедитесь, что в обоих манифестах `webApplicationInfo.resource` имеет правильный формат:
   ```json
   "webApplicationInfo": {
     "id": "<<botId>>",
     "resource": "api://<<appDomain>>/<<authorClientId>>"
   }
   ```

4. Убедитесь, что файл `id` совпадает с `UserAppExternalId` (по умолчанию `fe0dfdaa-f1f7-4d85-9fd1-35b4edf4ffd1`)

4. Подготовьте иконки:
   - `color.png` — 192×192 px (цветная иконка)
   - `outline.png` — 32×32 px (контурная иконка)

5. Создайте ZIP-архив, включающий:
   - `manifest_users.json` (переименуйте в `manifest.json`)
   - `color.png`
   - `outline.png`

### 7.2 Манифест авторского бота (Authors)

1. Откройте файл `Manifest/manifest_authors.json`

2. Замените плейсхолдеры (аналогично, но `<<botId>>` = `authorClientId` из шага 2.2)

3. Создайте отдельный ZIP-архив:
   - `manifest_authors.json` (переименуйте в `manifest.json`)
   - `color.png`
   - `outline.png`

### 7.3 Загрузка в Teams Admin Center

1. Откройте [Teams Admin Center](https://admin.teams.microsoft.com/)

2. Перейдите в **Teams apps** → **Manage apps**

3. Нажмите **Upload new app** → **Upload**

4. Загрузите **оба ZIP-архива** (Users и Authors) по очереди

5. После загрузки найдите приложения в списке и убедитесь, что статус — **Allowed**

### 7.4 Альтернатива: Sideloading через Teams клиент

Если sideloading разрешён в вашей организации:

1. Откройте **Microsoft Teams**
2. Перейдите в **Apps** → **Manage your apps** → **Upload an app**
3. Выберите **Upload a custom app**
4. Загрузите ZIP-архив пользовательского приложения
5. Повторите для авторского приложения

### 7.5 Установка авторского приложения в команду администраторов

1. Откройте команду администраторов (из шага 3)
2. Нажмите **+** (добавить вкладку) в нужном канале
3. Найдите **Group Connect (Comms)**
4. Установите его как вкладку

---

## 8. Проверка развертывания

### 8.1 Проверка App Service

1. Откройте Azure Portal → ваш App Service (`{baseResourceName}`)
2. Перейдите в **Overview** → нажмите на URL
3. Должна открыться страница приложения без ошибок

### 8.2 Проверка Function Apps

1. Для каждого Function App:
   - Откройте в Azure Portal
   - Перейдите в **Functions**
   - Убедитесь, что функции отображаются и имеют статус **Enabled**

Ожидаемые функции:

| Function App | Функции |
|---|---|
| `*-prep-function` | PrepareToSendFunction, ExportFunction, PreparePairUpMatchesToSendFunction |
| `*-function` | SendFunction, SendPairUpNotificationFunction |
| `*-data-function` | DIConnectDataFunction, DIConnectCleanUpFunction |

### 8.3 Проверка Key Vault

1. Откройте Key Vault → **Secrets**
2. Должны быть секреты:
   - `AuthorAppPassword`
   - `UserAppPassword`
   - `StorageAccountConnectionString--SecretKey`
   - `ServiceBusConnection--SecretKey`
   - `QnAMakerSubscriptionKey`

### 8.4 Проверка бота

1. Откройте **Microsoft Teams**
2. Найдите приложение **Group Connect** в каталоге
3. Установите его для себя
4. Отправьте боту сообщение — он должен ответить

### 8.5 Проверка вкладки Discover

1. В Teams откройте приложение Group Connect
2. Перейдите на вкладку **Discover groups**
3. Страница должна загрузиться (React SPA)

---

## 9. Устранение неполадок

### Ошибка: `Failed to add identifier URI api://...azurewebsites.net`

**Причина:** Домен `azurewebsites.net` не является верифицированным доменом вашего тенанта. Azure AD запрещает использовать неверифицированные домены в Application ID URI без client ID.

**Решение:**
1. Используйте формат `api://{domain}/{authorClientId}` вместо `api://{domain}`
2. Или установите `accessTokenAcceptedVersion: 2` в манифесте приложения (App Registration → Manifest), после чего ограничение снимается
3. Подробнее: https://aka.ms/identifier-uri-formatting-error

### Ошибка: "Connect to Azure search" при создании Custom Question Answering

**Причина:** Custom Question Answering требует привязанный Azure AI Search ресурс. Если шаблон был развёрнут без Azure Search — его нужно создать вручную.

**Решение:**
1. Переразверните ARM-шаблон (он теперь создаёт Azure AI Search автоматически)
2. Или создайте Azure AI Search вручную:
   - Azure Portal → **Create a resource** → **Azure AI Search**
   - SKU: **Basic** (минимум)
   - После создания: откройте Language Service → **Features** → включите **Custom question answering** → выберите ваш Search ресурс

### Ошибка: `InvalidBotCreationData: Multitenant bot creation is deprecated`

**Решение:** Эта ошибка уже исправлена в текущем шаблоне `azuredeploy.json` — боты настроены как `SingleTenant` с `msaAppType` и `msaAppTenantId`.

### Ошибка: Deployment source control fails

**Причина:** Git deployment может не работать, если репозиторий приватный.

**Решение:**
- Используйте ZIP Deploy вместо Git:
  ```bash
  # Сборка проекта (.NET 8)
  dotnet publish Source/DIConnect/Microsoft.Teams.Apps.DIConnect.csproj -c Release -o ./publish
  
  # Деплой
  az webapp deploy --resource-group rg-groupconnect --name aecomgroupconnect \
    --src-path ./publish --type zip
  ```
- Или настройте GitHub Actions / Azure DevOps Pipeline

### Ошибка: 401/403 при входе в приложение

**Проверьте:**
1. Правильно ли указан `Application ID URI` = `api://{appDomain}`
2. Выдан ли Admin Consent для API permissions
3. Правильно ли настроены Authorized client applications (Teams client IDs)
4. Совпадает ли `tenantId` в App Service settings с вашим Azure AD tenant

### Ошибка: Бот не отвечает

**Проверьте:**
1. В Azure Portal → Bot Service → **Test in Web Chat** — отправьте сообщение
2. Проверьте логи: App Service → **Log stream**
3. Application Insights → **Failures** для деталей ошибок
4. Убедитесь, что endpoint бота правильный: `https://{appDomain}/api/messages/user`

### Ошибка: Function App не работает

**Проверьте:**
1. Function App → **Functions** — есть ли функции в списке
2. Проверьте **Application settings** — все ли connection strings заполнены
3. `FUNCTIONS_EXTENSION_VERSION` должен быть `~4`
4. Проверьте логи: Function App → **Log stream**

### Ошибка: QnA бот не отвечает на вопросы

**Проверьте:**
1. Создана ли Knowledge Base в Language Studio
2. Опубликована ли Knowledge Base (Deploy)
3. Проверьте Key Vault secret `QnAMakerSubscriptionKey`

### Ошибка: Pair-Up Matching не работает

**Проверьте:**
1. Включён ли Pair-Up в настройках группы (Team tab → Settings)
2. Работает ли `*-prep-function` (проверьте Log stream)
3. Есть ли сообщения в Service Bus queue `user-pairup-data`

---

## Приложение: Архитектура ресурсов

```
┌───────────────────────────────────────────────────────────┐
│                    Microsoft Teams                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐ │
│  │  User Bot     │  │  Author Bot   │  │  Tabs (React)    │ │
│  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘ │
└─────────┼─────────────────┼───────────────────┼───────────┘
          │                 │                   │
          ▼                 ▼                   ▼
┌─────────────────────────────────────────────────────────────┐
│            App Service ({baseResourceName})                   │
│        ASP.NET Core 8.0 + React SPA + Bot Framework             │
└──────────────┬──────────────────────────────┬───────────────┘
               │                              │
    ┌──────────▼──────────┐        ┌──────────▼──────────┐
    │   Azure Service Bus  │        │   Azure Key Vault    │
    │  (5 queues)          │        │  (secrets)           │
    └──┬────┬────┬────────┘        └──────────────────────┘
       │    │    │
       ▼    ▼    ▼
┌──────┐ ┌──────┐ ┌──────┐
│ Prep │ │ Send │ │ Data │   ← Azure Functions
│ Func │ │ Func │ │ Func │
└──┬───┘ └──┬───┘ └──┬───┘
   │        │        │
   └────────┼────────┘
            ▼
┌─────────────────────────┐   ┌─────────────────────────┐
│  Azure Table Storage     │   │  Language Service (QnA)  │
│  (Blob + Tables)         │   │  Knowledge Base          │
└─────────────────────────┘   └─────────────────────────┘
```

---

## Приложение: Сводная таблица параметров

| Параметр | Где взять | Обязательный |
|---|---|---|
| `baseResourceName` | Выберите сами (только a-z, 0-9) | ✅ |
| `userClientId` | Azure AD → User Bot App → Application ID | ✅ |
| `userClientSecret` | Azure AD → User Bot App → Client Secret | ✅ |
| `authorClientId` | Azure AD → Author Bot App → Application ID | ✅ |
| `authorClientSecret` | Azure AD → Author Bot App → Client Secret | ✅ |
| `teamLink` | Teams → Admin Team → Get link to team | ✅ |
| `tenantId` | Azure AD → Overview → Tenant ID | ✅ |
| `subscriptionTenantId` | По умолчанию = Subscription Tenant ID | ❌ |
| `hostingPlanSku` | Standard (рекомендуется) | ❌ |
| `hostingPlanSize` | 2 (рекомендуется) | ❌ |
| `location` | По умолчанию = Region группы ресурсов | ❌ |
| `appDisplayName` | Group Connect | ❌ |
| `gitRepoUrl` | URL вашего репозитория | ✅ |
| `gitBranch` | Ветка (main) | ❌ |
