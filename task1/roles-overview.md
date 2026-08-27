# Роли пользователей AxiCentra ERP

## Система управления доступом

В AxiCentra каждому пользователю назначаются две роли: System Role и RBAC Role.

**System Role**: отображается в колонке Role в Settings → Users. В демо-стенде два значения: `ADMIN` (1 пользователь) и `SALES_PERSON` (5 пользователей).

**RBAC Role**: роль с набором разрешений по модулям. Роли создаются и редактируются в Settings → Access Control → Roles & Permissions. Назначаются через Settings → Users → кнопка **Manage** → диалог «Assign Roles». При назначении роль можно привязать к конкретному филиалу или оставить для всего бизнеса. В демо-стенде три RBAC-роли: **Admin**, **Sales Person**, **Payroll Specialist**.

---

## Роли в демо-стенде

### 1. Admin

Роль для управления всем бизнесом: настройка системы, управление пользователями и ролями, операционный контроль всех филиалов.

Имеет доступ ко всем 15 модулям системы:

Inventory · Sales · CRM · Purchases · Production · Accounting · HR · Reports · Projects · POS · Automation · Settings · Portals · Dashboard · Kitchen

**Ограничения:** в модуле Production недоступны два разрешения: **Cancel Production Orders** и **Edit Production Orders (PLANNED only)**.

---

### 2. Sales Person

Обслуживание покупателей через POS-терминал: открытие смены, оформление продаж, приём оплаты, закрытие смены. В демо-стенде 5 пользователей, каждый закреплён за одним филиалом.

Доступ к трём модулям системы:

| Модуль | Разрешение |
|---|---|
| POS | Manage POS settings |
| POS | второе разрешение (не отображается в Access Control, см. вопрос №1) |
| Inventory | Products |
| Sales | Invoices |

Все остальные модули недоступны. После входа пользователь автоматически перенаправляется в POS-интерфейс.


---

### 3. Payroll Specialist

> **Примечание:** в демо-стенде роль не назначена ни одному пользователю, поэтому войти в систему под ней и проверить реальный рабочий сценарий невозможно. Назначение описано на основании названия роли и состава разрешений; точное описание задач требует уточнения у product owner.

Работа с данными по сотрудникам, расчёту зарплаты и финансовой отчётностью.

Доступ к трём модулям системы:

| Модуль | Разрешение |
|---|---|
| Accounting | Expenses |
| Accounting | Financial Reports |
| Accounting | Journal Entries |
| HR | Commissions |
| HR | Employees |
| HR | Leave Requests |
| HR | Payroll |
| Projects | Timesheets |

**Ограничения в модуле HR:** недоступны два разрешения: **Approve/reject leave requests** и **Create/calculate/approve payroll**.

Все остальные модули недоступны.

---

## Открытые вопросы к product owner

1. В модуле POS роли Sales Person назначено 2 разрешения. Одно видно в интерфейсе: **Manage POS settings**. Второе засчитывается в счётчике (2/2), но в списке Settings → Access Control → Roles & Permissions не отображается. Что это за разрешение и зачем оно нужно?

2. Роль Payroll Specialist не назначена ни одному пользователю. Это роль-заготовка для будущего или её намеренно не используют в текущей конфигурации?

3. В коде приложения обнаружены дополнительные значения System Role: `MANAGER`, `BRANCH_MANAGER`, `STAFF`, `ACCOUNTANT`, `HR`. В демо-стенде они не используются. Каков предполагаемый сценарий их применения?

4. Что именно контролирует System Role (`ADMIN` / `SALES_PERSON`) в отличие от RBAC Role? Влияет ли она на доступ к модулям или только на административные функции системы?

5. При попытке создать пользователя через POST /api/settings/users (под ролью ADMIN) API возвращает: `"Only Super Admin can create users"`. Что представляет собой роль `SUPER_ADMIN` и каков её сценарий использования?
