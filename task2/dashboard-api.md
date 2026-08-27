# Dashboard API Reference

**Базовый URL:** `https://app.axicentra.com`  
**Аутентификация:** Bearer JWT (`Authorization: Bearer <accessToken>`)
**Аудитория:** разработчики, тестировщики, аналитики

---

## Аутентификация

### POST /api/auth/login

Получение токена.

**Request body:**
```json
{
  "email": "admin@coffeebardemo.com",
  "password": "admin123"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "49b1f81f-...",
      "email": "admin@coffeebardemo.com",
      "role": "ADMIN",
      "businessId": "8cd402a8-...",
      "assignedBranchId": null,
      "permissions": ["dashboard.revenue", "dashboard.expenses", "..."]
    },
    "accessToken": "<jwt>",
    "refreshToken": "<jwt>"
  }
}
```

**Срок жизни `accessToken`:** 24 ч (`exp - iat = 86400 сек`).  
**Срок жизни `refreshToken`:** 7 дней (`exp - iat = 604800 сек`).

---

## Dashboard

> **Примечание:** типы данных полей в примерах ответов выведены из наблюдаемых значений. Для того, чтобы указать точные типы (включая nullable-поля и enum-значения) мне необходим доступ к кодовой базе или к Swagger-спецификации.

### GET /api/dashboard

Главный эндпоинт. Возвращает все числовые KPI и последние продажи.

**Query-параметры:**

| Параметр | Тип | Обязательный | Описание |
|---|---|---|---|
| `branchId` | UUID | нет | Фильтр по филиалу |
| `period` | string | нет | Один из: `weekly`, `monthly`, `yearly`. По умолчанию: `monthly` |

**Response (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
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
}
```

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
  "success": true,
  "data": {
    "order": [
      "revenue", "expenses", "net-profit", "cash-position",
      "outstanding-invoices", "overdue-amount", "low-stock", "payables",
      "pending-deliveries", "production-active", "today-collections",
      "monthly-so-value", "monthly-advances", "pending-leave",
      "open-deals", "active-projects"
    ],
    "hidden": []
  }
}
```

---

### POST /api/auth/dashboard-config

Сохранение кастомной конфигурации виджетов.

**Request body:**
```json
{
  "order": ["revenue", "net-profit", "cash-position"],
  "hidden": ["pending-leave", "open-deals", "active-projects"]
}
```

**Response (200):** аналогично GET, возвращает сохранённую конфигурацию.

> Структура запроса и ответа выведена из формата GET, прямое тестирование POST не проводилось.

---

## Вспомогательные эндпоинты, связанные с Dashboard

### GET /api/settings/branches

Список филиалов для Branch-фильтра.

**Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "f6570e6d-...",
      "name": "Main Cafe",
      "address": "123 Coffee Lane, Downtown",
      "isMain": true,
      "isFactory": false
    }
  ]
}
```

---

### GET /api/settings/users

Список пользователей (проверено для роли ADMIN).

**Response (200):**
```json
{
  "success": true,
  "data": [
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
}
```

---

## Ошибки

| HTTP | Условие |
|---|---|
| 401 | Токен отсутствует или истёк |
| 403 | Нет разрешения на эндпоинт |
| 404 | Ресурс не найден |

---

## Примечания для тестировщиков

- `todayCollections` не меняется при смене `period`-параметра: всегда возвращает данные за текущий день.
- Поля `productionPlanned` и `productionOnHold` присутствуют в ответе, но не отражены в конфигурации виджетов (`dashboard-config.order`). Их использование в UI необходимо уточнить.
- Поле `recentSales[].total` передаётся как строка (`"11.25"`), а не как число.
