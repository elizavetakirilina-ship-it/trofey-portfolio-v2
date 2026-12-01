# 5. Данные

## 5.1. ER-диаграмма

![Схема 5. ER-диаграмма базы данных "Трофея"](../images/scheme-5-er-diagram.png)

*Схема 5. ER-диаграмма базы данных "Трофея"*

## 5.2. Описание таблиц

**users** - все пользователи "Трофея": клиенты и сотрудники. Персональные данные хранятся в сервисе профиля, "Трофею" достаточно сквозного идентификатора и признака активности.

| Столбец | Тип | Ограничения | Пример |
|---|---|---|---|
| user_id | VARCHAR(20) | PK | C7F2A91 |
| is_active | BOOLEAN | NOT NULL, DEFAULT true | true |
| created_dt | TIMESTAMPTZ | NOT NULL, DEFAULT now() | 2026-10-01 12:00:00+03 |
| updated_dt | TIMESTAMPTZ | \| 2026-10-15 09:30:00+03 | |

**roles** - справочник ролей: client, manager, support, admin.

| Столбец | Тип | Ограничения | Пример |
|---|---|---|---|
| id | INTEGER | PK | 2 |
| role | VARCHAR(30) | NOT NULL, UNIQUE | manager |
| description | VARCHAR(255) | \| Менеджер: создает и редактирует задания | |

**user_roles** - связь пользователей и ролей, многие ко многим. Одну роль нельзя выдать пользователю дважды: UNIQUE (user_id, role_id).

| Столбец | Тип | Ограничения | Пример |
|---|---|---|---|
| id | INTEGER | PK | 15 |
| user_id | VARCHAR(20) | FK → users.user_id, NOT NULL | M1A2B3C |
| role_id | INTEGER | FK → roles.id, NOT NULL | 2 |

**condition_types** - справочник типов условий: что считать для прогресса, к какой категории относится задание и на какое событие реагирует система.

| Столбец | Тип | Ограничения | Пример |
|---|---|---|---|
| id | INTEGER | PK | 1 |
| name | VARCHAR(100) | NOT NULL | Сумма покупок |
| category | VARCHAR(20) | NOT NULL | transactional |
| event | VARCHAR(50) | NOT NULL | order.completed |
| metric | VARCHAR(20) | NOT NULL, CHECK: sum / count / streak | sum |
| unit | VARCHAR(20) | NOT NULL | руб. |

**task_templates** - шаблоны заданий из административной панели. По одному шаблону задание назначается многим клиентам.

| Столбец | Тип | Ограничения | Пример |
|---|---|---|---|
| id | INTEGER | PK | 1 |
| title | VARCHAR(255) | NOT NULL | Покупка на 1500 рублей |
| description | TEXT | \| Соверши покупки на 1500 рублей за 3 дня | |
| reward_text | TEXT | \| Промокод 10% на следующий заказ | |
| target_value | NUMERIC | NOT NULL, CHECK > 0 | 1500.00 |
| start_date | TIMESTAMPTZ | NOT NULL | 2026-11-01 00:00:00+03 |
| end_date | TIMESTAMPTZ | NOT NULL, CHECK: end_date > start_date | 2026-11-30 23:59:59+03 |
| duration_days | INTEGER | NOT NULL, CHECK > 0 | 3 |
| created_by_user_id | VARCHAR(20) | FK → users.user_id, NOT NULL | M1A2B3C |
| condition_type_id | INTEGER | FK → condition_types.id, NOT NULL | 1 |
| status | VARCHAR(20) | NOT NULL, DEFAULT 'draft', CHECK: draft / active / archived | active |
| remind_before_hours | INTEGER | CHECK > 0 | 24 |
| created_dt | TIMESTAMPTZ | NOT NULL, DEFAULT now() | 2026-10-20 14:00:00+03 |
| updated_dt | TIMESTAMPTZ | \| 2026-10-22 11:15:00+03 | |

**task_packages** - пакеты заданий: кому и когда назначен пакет и когда он закрыт. От closed_at отсчитываются 2 недели до следующего пакета.

| Столбец | Тип | Ограничения | Пример |
|---|---|---|---|
| id | INTEGER | PK | 101 |
| user_id | VARCHAR(20) | FK → users.user_id, NOT NULL | C7F2A91 |
| assigned_at | TIMESTAMPTZ | NOT NULL | 2026-11-03 10:00:00+03 |
| closed_at | TIMESTAMPTZ | \| пусто, пока пакет не закрыт | |

**user_tasks** - задания, назначенные клиентам: статус, прогресс, цель, сроки и время напоминания. Одно задание не может попасть в пакет дважды: UNIQUE (task_package_id, task_template_id).

| Столбец | Тип | Ограничения | Пример |
|---|---|---|---|
| id | BIGINT | PK | 50 |
| user_id | VARCHAR(20) | FK → users.user_id, NOT NULL | C7F2A91 |
| task_template_id | INTEGER | FK → task_templates.id, NOT NULL | 1 |
| task_package_id | INTEGER | FK → task_packages.id, NOT NULL | 101 |
| status | VARCHAR(20) | NOT NULL, DEFAULT 'assigned', CHECK: assigned / in_progress / completed / expired | in_progress |
| current_value | NUMERIC | NOT NULL, DEFAULT 0, CHECK >= 0 | 900.00 |
| target_value | NUMERIC | NOT NULL, CHECK > 0 | 1500.00 |
| started_at | TIMESTAMPTZ | NOT NULL | 2026-11-03 10:00:00+03 |
| end_at | TIMESTAMPTZ | NOT NULL, CHECK: end_at > started_at | 2026-11-06 10:00:00+03 |
| remind_at | TIMESTAMPTZ | \| 2026-11-05 10:00:00+03 | |
| updated_dt | TIMESTAMPTZ | \| 2026-11-04 18:42:00+03 | |

## 5.3. Правила заполнения

- target_value копируется из шаблона в момент назначения: если менеджер потом изменит шаблон, у клиента останутся прежние условия;
- end_at = started_at + duration_days из шаблона;
- remind_at = end_at - remind_before_hours из шаблона, после отправки напоминания поле очищается;
- шаблоны не удаляются, а архивируются: на них ссылаются задания клиентов.

---

[← Предыдущий раздел: 4. Архитектура](04-architecture.md) | [README](../README.md) | [Следующий раздел: 6. Интеграции →](06-integrations.md)
