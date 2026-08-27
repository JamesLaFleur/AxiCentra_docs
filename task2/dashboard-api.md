# Dashboard API Reference

**Базовый URL:** `https://app.axicentra.com`  
**Аутентификация:** Bearer JWT (`Authorization: Bearer <accessToken>`)  
**Аудитория:** разработчики, тестировщики, аналитики  
**Стенд:** демо Bean & Brew Coffee  
**Дата актуальности:** 2026-08-27

---

## Формат ответов

Все ответы API используют единую обёртку:

```json
{
  "success": true,
  "message": "Success",
  "data": { ... }
}
```

При ошибке: `success: false`, `message` содержит описание, `data` отсутствует. Подробнее — в разделе [Ошибки](#ошибки).

В примерах ниже показывается только содержимое поля `data`.

---

## Аутентификация

### POST /api/auth/login

Получение токена.

**Request body:**
```json
{
  "email": "your-email@example.com",
  "password": "your-password"
}
```

**Response (200):**
```json
{
  "user": {
    "id": "49b1f81f-...",
    "email": "your-email@example.com",
    "role": "ADMIN",
    "businessId": "8cd402a8-...",
    "assignedBranchId": null,
    "permissions": ["dashboard.revenue", "dashboard.expenses", "..."]
  },
  "accessToken": "<jwt>",
  "refreshToken": "<jwt>"
}
```

**Срок жизни `accessToken`:** 24 ч (`exp - iat = 86400 сек`).  
**Срок жизни `refreshToken`:** 7 дней (`exp - iat = 604800 сек`).

---

### POST /api/auth/refresh

Обновление accessToken по refreshToken.

**Request body:**
```json
{
  "refreshToken": "<jwt>"
}
```

**Response (200):** не тестировался — при отправке accessToken вместо refreshToken сервер вернул `500` с сообщением `"invalid signature"` (ожидался `401`). Поведение при корректном refreshToken не проверялось.

---

## Dashboard

> **Примечание:** типы данных полей в примерах ответов выведены из наблюдаемых значений. Для того, чтобы указать точные типы (включая nullable-поля и enum-значения) мне необходим доступ к кодовой базе или к Swagger-спецификации.

### GET /api/dashboard

Главный эндпоинт. Возвращает все числовые KPI и последние продажи.

**Query-параметры:**

| Параметр | Тип данных | Валидация | Описание |
|---|---|---|---|
| `branchId` | UUID | Опциональный | Фильтр по филиалу |
| `period` | string | Опциональный, один из: `weekly`, `monthly`, `yearly`. По умолчанию: `monthly` | Период отображения |

**Response (200):**
```json
{
  "monthlyRevenue": 176.5,
  "monthlyExpenses": 0,
  "netProfit": 176.5,
  "cashPosition": 665.53,
  "outstandingInvoices": 0,
  "overdueAmount": 0,
  "lowStockAlerts": 0,
  "outstandingPayables": 0,
  "pendingDeliveries": 0,
  "productionActive": 0,
  "productionPlanned": 0,
  "productionOnHold": 0,
  "todayCollections": { "total": 54.25, "bank": 17.0, "cash": 37.25 },
  "monthlySoValue": 0,
  "monthlyAdvances": 0.03,
  "pendingLeaveRequests": 0,
  "openDeals": 0,
  "activeProjects": 0,
  "activePromotions": 0,
  "openCreditNotes": 0,
  "recentSales": [
    {
      "invoiceNo": "INV-00010",
      "total": "11.25",
      "status": "PAID",
      "createdAt": "2026-08-25T09:46:57.243Z",
      "customer": { "name": "Walk-in Customer" }
    }
  ]
}
```

**Поведение при невалидных параметрах:**

| Параметр | Невалидное значение | Статус | Поведение |
|---|---|---|---|
| `period` | любое значение кроме `weekly`, `monthly`, `yearly` | 200 | Игнорируется, возвращаются данные |
| `branchId` | невалидный UUID | 200 | Большинство числовых полей обнуляется, ошибки нет |

**Маппинг полей на виджеты:**

| Поле ответа | Виджет (ключ) |
|---|---|
| `monthlyRevenue` | `revenue` |
| `monthlyExpenses` | `expenses` |
| `netProfit` | `net-profit` |
| `cashPosition` | `cash-position` |
| `outstandingInvoices` | `outstanding-invoices` |
| `overdueAmount` | `overdue-amount` |
| `lowStockAlerts` | `low-stock` |
| `outstandingPayables` | `payables` |
| `pendingDeliveries` | `pending-deliveries` |
| `productionActive` | `production-active` |
| `todayCollections.total` | `today-collections` (итог) |
| `todayCollections.bank` | `today-collections` (bank) |
| `todayCollections.cash` | `today-collections` (cash) |
| `monthlySoValue` | `monthly-so-value` |
| `monthlyAdvances` | `monthly-advances` |
| `pendingLeaveRequests` | `pending-leave` |
| `openDeals` | `open-deals` |
| `activeProjects` | `active-projects` |
| `recentSales[]` | Блок Recent Invoices |

---

### GET /api/auth/dashboard-config

Конфигурация виджетов: порядок отображения и скрытые виджеты.

**Response (200):**
```json
{
  "order": [
    "revenue", "expenses", "net-profit", "cash-position",
    "outstanding-invoices", "overdue-amount", "low-stock", "payables",
    "pending-deliveries", "production-active", "today-collections",
    "monthly-so-value", "monthly-advances", "pending-leave",
    "open-deals", "active-projects"
  ],
  "hidden": []
}
```

---

### PUT /api/auth/dashboard-config

Сохранение кастомной конфигурации виджетов. Запрос отправляется автоматически при изменении видимости виджета в панели Customize Dashboard (не при нажатии кнопки сохранения).

**Request body:**
```json
{
  "order": ["revenue", "net-profit", "cash-position"],
  "hidden": ["pending-leave", "open-deals", "active-projects"]
}
```

**Response (200):** аналогично GET, возвращает сохранённую конфигурацию.

---

## Вспомогательные эндпоинты, связанные с Dashboard

### GET /api/settings/branches

Список филиалов для Branch-фильтра.

**Response (200):**
```json
[
  {
    "id": "f6570e6d-...",
    "name": "Main Cafe",
    "address": "123 Coffee Lane, Downtown",
    "isMain": true,
    "isFactory": false
  }
]
```

---

### GET /api/settings/users

Список пользователей (проверено для роли ADMIN).

**Response (200):**
```json
[
  {
    "id": "660f7330-...",
    "email": "office@coffeebardemo.com",
    "firstName": "Anna",
    "lastName": "Office",
    "role": "SALES_PERSON",
    "isActive": true,
    "assignedBranchId": "9a4c990d-..."
  }
]
```

---

## Ошибки

Все ошибки возвращаются в едином формате:

```json
{
  "success": false,
  "message": "описание ошибки",
  "stack": "Error: ...\n    at ..."
}
```

> Поле `stack` содержит серверный stack trace и присутствует в ответах демо-стенда.

| HTTP | Условие | Пример `message` |
|---|---|---|
| 400 | Невалидные или отсутствующие поля запроса | `"password: Required"` |
| 401 | Токен отсутствует или истёк | — |
| 403 | Нет разрешения на эндпоинт | — |
| 404 | Ресурс не найден | — |
| 500 | Необработанная ошибка на сервере | `"invalid signature"` |

---

## Примечания для тестировщиков

- `todayCollections` не меняется при смене `period`-параметра: всегда возвращает данные за текущий день.
- Поля `productionPlanned` и `productionOnHold` присутствуют в ответе, но не отражены в конфигурации виджетов (`dashboard-config.order`). Их использование в UI необходимо уточнить.
- Поле `recentSales[].total` передаётся как строка (`"11.25"`), а не как число.

---

## Предложения по улучшению

При наличии доступа к кодовой базе или OpenAPI-спецификации рекомендуется документировать тела запросов в табличном формате с явным указанием типов и правил валидации. Пример для `POST /api/auth/login`:

**Тело запроса: `LoginDto`**

| Параметр | Тип | Валидация | Описание |
|---|---|---|---|
| `email` | string | Обязательный, формат email | Адрес электронной почты пользователя |
| `password` | string | Обязательный | Пароль пользователя |
