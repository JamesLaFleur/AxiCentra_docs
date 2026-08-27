# AxiCentra ERP — Тестовое задание

Документация к демо-стенду [AxiCentra ERP](https://app.axicentra.com) (бизнес: Bean & Brew Coffee, 5 филиалов).

## Структура репозитория

```
axicentra-docs/
├── task1/
│   └── roles-overview.md        # Задача 1.1–1.2: роли пользователей
└── task2/
    ├── dashboard-spec.md        # Задача 2.1: описание вкладки Dashboard
    └── dashboard-api.md         # Задача 2.2: справочник API Dashboard для техкоманды
```

## Задача 1

В демо-стенде три RBAC-роли: Admin, Sales Person, Payroll Specialist. Подробное описание — в `roles-overview.md`.

**Выбранная роль для документации**: Sales Person  
**Выбранный процесс**: работа с POS — от открытия смены до закрытия.

Обоснование выбора: Sales Person — единственная роль с активными пользователями (5 человек), закреплёнными за реальными филиалами. Процесс работы с POS является основным рабочим сценарием для этой роли.

**Пользовательская документация (Задача 1.3):** [Sales Person — работа с POS](https://docs.google.com/document/d/12eXDRKOldjmIvHzo3yhYfQx1oLgjKpDryuaRpfiu-hQ/edit?usp=sharing) (Google Docs)

## Задача 2

Вкладка Dashboard — сводная панель для управленческого мониторинга. Описание охватывает все виджеты, фильтры, механизм кастомизации и API-контракт.
