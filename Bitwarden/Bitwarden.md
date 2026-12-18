# Анализ приложения Bitwarden
Содержание:

1. [ER-диаграмма с сущностями](#1-er-диаграмма-с-сущностями)
2. [Схема сервисов приложения](#2-схема-сервисов-приложения)
3. [Основные запросы и схема взаимодействия сервисов](#3-основные-запросы-и-схема-взаимодействия-сервисов)
4. [Mind-map частей приложения](#4-mind-map-частей-приложения)



## 1. ER-диаграмма с сущностями

Модель данных описывает, какую информацию хранит приложение и как её части связаны между собой: учётные записи и устройства, записи хранилища и папки, организации и права доступа, объекты обмена, журналы синхронизации и аудита. Модель спроектирована под PostgreSQL.

![ER-диаграмма Bitwarden](images/фото2.png)

*Рисунок 1 — ER-диаграмма базы данных приложения.*

### 1.1. Сущности и связи

 Обозначение 1 : 0..N означает, что одной записи первой таблицы может соответствовать любое количество записей второй; 1 : 0..1 — не более одной записи.

#### Вход и синхронизация

| Сущности | Кратность | Внешний ключ |
|---|---|---|
| users -auth_methods | 1 : 0..N | auth_methods.user_id |
| users -devices | 1 : 0..N | devices.user_id |
| users -sessions | 1 : 0..N | sessions.user_id |
| devices -sessions | 1 : 0..N | sessions.(device_id, user_id) -devices.(id, user_id) |
| users -sync_changes | 1 : 0..N | sync_changes.user_id |
| users -sync_operations | 1 : 0..N | sync_operations.user_id |

У сеанса пользователь должен совпадать с владельцем устройства. Поле item_id в журналах синхронизации не является внешним ключом: оно сохраняется и при удалении записи.

####  Обмен данными, аудит и настройки организации

| Сущности | Кратность | Внешний ключ |
|---|---|---|
| users -sends | 1 : 0..N | sends.user_id |
| users -audit_events | 1 : 0..N | audit_events.user_id (может быть NULL) |
| organizations -audit_events | 1 : 0..N | audit_events.organization_id (может быть NULL) |
| organizations -sso_configs | 1 : 0..1 | sso_configs.organization_id — одновременно PK и FK |
| organizations -security_policies | 1 : 0..N | security_policies.organization_id |

Событие аудита может не иметь ссылки на пользователя или организацию. Для каждой организации допускается не более одной конфигурации SSO.

#### Личные и корпоративные записи хранилища

| Сущности | Кратность | Внешний ключ |
|---|---|---|
| users -folders | 1 : 0..N | folders.user_id |
| users -vault_items | 1 : 0..N | vault_items.user_id — личные записи |
| organizations -vault_items | 1 : 0..N | vault_items.organization_id — корпоративные записи |
| folders -vault_items | 1 : 0..N | vault_items.(folder_id, user_id) -folders.(id, user_id) |
| organizations -collections | 1 : 0..N | collections.organization_id |
| collections -collection_items | 1 : 0..N | collection_items.(collection_id, organization_id) |
| vault_items -collection_items | 1 : 0..N | collection_items.(item_id, organization_id) |

Каждая запись vault_items имеет ровно одного владельца пользователя или организацию, но не обоих. Папка для личной записи необязательна. Связь с коллекцией допускается только в пределах одной организации.

#### Членство в организациях и группах

| Сущности | Кратность | Внешний ключ |
|---|---|---|
| users -organization_members | 1 : 0..N | organization_members.user_id |
| organizations -organization_members | 1 : 0..N | organization_members.organization_id |
| organizations -groups | 1 : 0..N | groups.organization_id |
| groups -group_members | 1 : 0..N | group_members.(group_id, organization_id) |
| organization_members -group_members | 1 : 0..N | group_members.(organization_id, user_id) |
| organization_members -account_recovery | 1 : 0..1 | account_recovery.(organization_id, user_id) |

Составные внешние ключи гарантируют, что участник группы принадлежит той же организации. Для одного участника конкретной организации может существовать не более одной записи восстановления доступа.

#### Права доступа к коллекциям

| Сущности | Кратность | Внешний ключ |
|---|---|---|
| collections -collection_permissions | 1 : 0..N | collection_permissions.(collection_id, organization_id) |
| organization_members -collection_permissions | 1 : 0..N | collection_permissions.(organization_id, user_id) |
| collections -group_permissions | 1 : 0..N | group_permissions.(collection_id, organization_id) |
| groups -group_permissions | 1 : 0..N | group_permissions.(group_id, organization_id) |

Права на коллекцию назначаются участнику напрямую или через группу. Поле can_edit определяет возможность редактирования.

#### Связи «многие ко многим»

| Связанные сущности | Промежуточная таблица |
|---|---|
| users -  organizations | organization_members |
| organization_members -  groups | group_members |
| vault_items -  collections | collection_items |
| organization_members -  collections | collection_permissions |
| groups -  collections | group_permissions |

### 1.2. Сущности и атрибуты

Для каждой сущности приведён перечень атрибутов: название поля, тип данных в PostgreSQL, ограничения целостности и назначение поля.

#### users — учётные записи пользователей

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| id | UUID | PRIMARY KEY | Идентификатор пользователя |
| email | VARCHAR(254) | NOT NULL UNIQUE | Электронная почта (нормализованная) |
| auth_verifier | BYTEA | NOT NULL | Проверочное значение для аутентификации |
| kdf | JSONB | NOT NULL | Алгоритм и параметры деривации ключа |
| encrypted_user_key | BYTEA | NOT NULL | Зашифрованный симметричный ключ пользователя |
| public_key | BYTEA | NOT NULL | Открытый ключ для совместного доступа |
| encrypted_private_key | BYTEA | NOT NULL | Зашифрованный закрытый ключ пользователя |
| created_at | TIMESTAMPTZ | NOT NULL DEFAULT now() | Дата регистрации |

- Поле auth_verifier позволяет серверу проверить, что клиент знает мастер-пароль, не получая сам пароль;
- Параметры в kdf определяют, как этот проверочный выводится из пароля на клиенте.

####  devices — устройства и клиентские приложения пользователя

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| id | UUID | PRIMARY KEY | Идентификатор устройства |
| user_id | UUID | NOT NULL REFERENCES users(id) | Владелец |
| platform | VARCHAR(30) | NOT NULL | Платформа |
| last_seen_at | TIMESTAMPTZ | NULL | Последняя активность |

Ограничения таблицы:

- UNIQUE (id, user_id)

#### sessions — сеансы пользователей

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| id | UUID | PRIMARY KEY | Идентификатор сеанса |
| user_id | UUID | NOT NULL REFERENCES users(id) | Пользователь |
| device_id | UUID | NOT NULL | Устройство |
| refresh_token_hash | BYTEA | NOT NULL UNIQUE | Хеш токена обновления |
| expires_at | TIMESTAMPTZ | NOT NULL | Срок действия |
| revoked_at | TIMESTAMPTZ | NULL | Дата отзыва |

Ограничения таблицы:

- FOREIGN KEY (device_id, user_id) REFERENCES devices(id, user_id)

Хранится не сам токен обновления, а его хеш: утечка базы не даёт злоумышленнику действующих токенов.

#### auth_methods — способы многофакторной аутентификации и passkeys

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| id | UUID | PRIMARY KEY | Идентификатор способа |
| user_id | UUID | NOT NULL REFERENCES users(id) | Пользователь |
| method | VARCHAR(16) | NOT NULL CHECK (method IN ('totp','webauthn','passkey')) | Способ аутентификации |
| protected_secret | BYTEA | NULL | Защищённый секрет TOTP |
| credential_id | BYTEA | UNIQUE | Идентификатор WebAuthn |
| public_key | BYTEA | NULL | Открытый ключ WebAuthn |
| sign_count | BIGINT | NOT NULL DEFAULT 0 CHECK (sign_count >= 0) | Счётчик подписей |

Ограничения таблицы:

- CHECK ((method = 'totp' AND protected_secret IS NOT NULL AND credential_id IS NULL AND public_key IS NULL) OR (method IN ('webauthn','passkey') AND protected_secret IS NULL AND credential_id IS NOT NULL AND public_key IS NOT NULL))

Одна строка описывает один включённый способ проверки. Для TOTP задаётся секрет, для WebAuthn и passkeys — идентификатор и открытый ключ устройства; проверка CHECK не допускает смешивать данные разных способов в одной строке.

#### organizations — организации

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| id | UUID | PRIMARY KEY | Идентификатор организации |
| name | VARCHAR(255) | NOT NULL | Название организации |
| created_at | TIMESTAMPTZ | NOT NULL DEFAULT now() | Дата создания |

#### organization_members — членство и роли в организациях

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| organization_id | UUID | NOT NULL REFERENCES organizations(id) | Организация |
| user_id | UUID | NOT NULL REFERENCES users(id) | Участник |
| role | VARCHAR(16) | NOT NULL CHECK (role IN ('owner','admin','member')) | Роль |
| status | VARCHAR(16) | NOT NULL CHECK (status IN ('invited','active','suspended')) | Статус |
| encrypted_org_key | BYTEA | NULL | Ключ организации, зашифрованный для участника |

Ограничения таблицы:

- PRIMARY KEY (organization_id, user_id)
- CHECK (status <> 'active' OR encrypted_org_key IS NOT NULL)

Ключ организации шифруется персонально для каждого участника, поэтому сервер не знает его в открытом виде. Активный участник без полученного ключа организации считался бы ошибкой данных — это и запрещает второй CHECK.

#### groups — группы участников организации

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| id | UUID | PRIMARY KEY | Идентификатор группы |
| organization_id | UUID | NOT NULL REFERENCES organizations(id) | Организация |
| name | VARCHAR(255) | NOT NULL | Название группы |

Ограничения таблицы:

- UNIQUE (id, organization_id)
- UNIQUE (organization_id, name)

####  group_members — связь групп с участниками организации

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| group_id | UUID | NOT NULL | Группа |
| organization_id | UUID | NOT NULL | Организация |
| user_id | UUID | NOT NULL | Участник |

Ограничения таблицы:

- PRIMARY KEY (group_id, user_id)
- FOREIGN KEY (group_id, organization_id) REFERENCES groups(id, organization_id)
- FOREIGN KEY (organization_id, user_id) REFERENCES organization_members(organization_id, user_id)

Организация входит в оба внешних ключа не случайно: она связывает группу и участника и не даёт включить в группу человека из другой организации.

#### folders — личные папки хранилища

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| id | UUID | PRIMARY KEY | Идентификатор папки |
| user_id | UUID | NOT NULL REFERENCES users(id) | Владелец |
| encrypted_name | BYTEA | NOT NULL | Зашифрованное название папки |

Ограничения таблицы:

- UNIQUE (id, user_id)

#### collections — коллекции записей организации

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| id | UUID | PRIMARY KEY | Идентификатор коллекции |
| organization_id | UUID | NOT NULL REFERENCES organizations(id) | Организация |
| encrypted_name | BYTEA | NOT NULL | Зашифрованное название коллекции |

Ограничения таблицы:

- UNIQUE (id, organization_id)

#### vault_items — личные и корпоративные записи хранилища

Тип записи, название, адрес сайта и содержимое хранятся только в зашифрованном виде — сервер не располагает открытым текстом ни одного из этих полей.

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| id | UUID | PRIMARY KEY | Идентификатор записи |
| user_id | UUID | REFERENCES users(id) | Владелец личной записи |
| organization_id | UUID | REFERENCES organizations(id) | Владелец корпоративной записи |
| folder_id | UUID | NULL | Личная папка |
| encrypted_data | BYTEA | NOT NULL | Шифротекст записи |
| nonce | BYTEA | NOT NULL CHECK (octet_length(nonce) = 12) | Nonce AES-GCM |
| tag | BYTEA | NOT NULL CHECK (octet_length(tag) = 16) | Тег AES-GCM |
| mac | BYTEA | NOT NULL CHECK (octet_length(mac) = 32) | HMAC-SHA-256 |
| version | BIGINT | NOT NULL DEFAULT 1 CHECK (version > 0) | Версия записи |
| updated_at | TIMESTAMPTZ | NOT NULL DEFAULT now() | Дата изменения |
| deleted_at | TIMESTAMPTZ | NULL | Дата логического удаления |

Ограничения таблицы:

- CHECK ((user_id IS NOT NULL AND organization_id IS NULL) OR (user_id IS NULL AND organization_id IS NOT NULL))
- CHECK (folder_id IS NULL OR user_id IS NOT NULL)
- FOREIGN KEY (folder_id, user_id) REFERENCES folders(id, user_id)
- UNIQUE (id, organization_id)

Nonce — уникальное для данного ключа начальное значение шифра, тег — подпись AES-GCM, по которой получатель убеждается, что шифротекст не искажён, mac — дополнительная контрольная сумма по отдельному ключу. Поля user_id и organization_id могут быть пустыми по отдельности, но не оба сразу; папка доступна только для личной записи.

#### collection_items — связь корпоративных записей с коллекциями

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| collection_id | UUID | NOT NULL | Коллекция |
| item_id | UUID | NOT NULL | Запись |
| organization_id | UUID | NOT NULL | Организация |

Ограничения таблицы:

- PRIMARY KEY (collection_id, item_id)
- FOREIGN KEY (collection_id, organization_id) REFERENCES collections(id, organization_id)
- FOREIGN KEY (item_id, organization_id) REFERENCES vault_items(id, organization_id)

#### collection_permissions — права отдельных участников на коллекции

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| collection_id | UUID | NOT NULL | Коллекция |
| organization_id | UUID | NOT NULL | Организация |
| user_id | UUID | NOT NULL | Участник |
| can_edit | BOOLEAN | NOT NULL DEFAULT false | Право редактирования |

Ограничения таблицы:

- PRIMARY KEY (collection_id, user_id)
- FOREIGN KEY (collection_id, organization_id) REFERENCES collections(id, organization_id)
- FOREIGN KEY (organization_id, user_id) REFERENCES organization_members(organization_id, user_id)

#### group_permissions — права групп на коллекции

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| collection_id | UUID | NOT NULL | Коллекция |
| organization_id | UUID | NOT NULL | Организация |
| group_id | UUID | NOT NULL | Группа |
| can_edit | BOOLEAN | NOT NULL DEFAULT false | Право редактирования |

Ограничения таблицы:

- PRIMARY KEY (collection_id, group_id)
- FOREIGN KEY (collection_id, organization_id) REFERENCES collections(id, organization_id)
- FOREIGN KEY (group_id, organization_id) REFERENCES groups(id, organization_id)

#### sends — объекты безопасного обмена Bitwarden Send

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| id | UUID | PRIMARY KEY | Идентификатор объекта |
| user_id | UUID | NOT NULL REFERENCES users(id) | Отправитель |
| access_token_hash | BYTEA | NOT NULL UNIQUE | Хеш идентификатора доступа |
| encrypted_data | BYTEA | NOT NULL | Зашифрованное содержимое объекта обмена |
| nonce | BYTEA | NOT NULL CHECK (octet_length(nonce) = 12) | Nonce AES-GCM |
| tag | BYTEA | NOT NULL CHECK (octet_length(tag) = 16) | Тег AES-GCM |
| mac | BYTEA | NOT NULL CHECK (octet_length(mac) = 32) | HMAC-SHA-256 |
| password_verifier | BYTEA | NULL | Проверочное значение дополнительного пароля |
| expires_at | TIMESTAMPTZ | NOT NULL | Срок действия |
| max_access_count | INTEGER | CHECK (max_access_count > 0) | Максимум обращений |
| access_count | INTEGER | NOT NULL DEFAULT 0 CHECK (access_count >= 0) | Количество обращений |
| revoked_at | TIMESTAMPTZ | NULL | Дата отзыва |

Ограничения таблицы:

- CHECK (max_access_count IS NULL OR access_count <= max_access_count)

Ключ расшифрования Send хранится только в ссылке и на устройстве отправителя, поэтому в таблице есть лишь шифротекст. Хеш идентификатора доступа вместо самого идентификатора не позволяет восстановить ссылку по базе данных.

#### sync_changes — журнал изменений для инкрементальной синхронизации

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| revision | BIGINT | GENERATED ALWAYS AS IDENTITY PRIMARY KEY | Номер изменения |
| user_id | UUID | NOT NULL REFERENCES users(id) | Получатель изменения |
| item_id | UUID | NOT NULL | Идентификатор записи |
| operation | VARCHAR(10) | NOT NULL CHECK (operation IN ('upsert','delete')) | Тип изменения |
| created_at | TIMESTAMPTZ | NOT NULL DEFAULT now() | Дата изменения |

Номер изменения непрерывно растёт, поэтому устройство может запросить всё, что случилось после последней полученной им версии.

#### sync_operations — результаты обработки клиентских операций

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| user_id | UUID | NOT NULL REFERENCES users(id) | Пользователь |
| operation_id | UUID | NOT NULL | Идентификатор операции |
| item_id | UUID | NOT NULL | Идентификатор записи |
| request_hash | BYTEA | NOT NULL | Хеш запроса |
| result | VARCHAR(10) | NOT NULL CHECK (result IN ('applied','conflict','rejected')) | Результат |
| item_version | BIGINT | CHECK (item_version > 0) | Версия записи |
| created_at | TIMESTAMPTZ | NOT NULL DEFAULT now() | Дата обработки |

Ограничения таблицы:

- PRIMARY KEY (user_id, operation_id)

Запись результата обработки позволяет серверу распознать повторную отправку той же операции после обрыва связи и не применить её дважды.

#### security_policies — политики безопасности организаций

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| id | UUID | PRIMARY KEY | Идентификатор политики |
| organization_id | UUID | NOT NULL REFERENCES organizations(id) | Организация |
| policy_type | VARCHAR(64) | NOT NULL | Тип политики |
| enabled | BOOLEAN | NOT NULL DEFAULT true | Состояние |
| settings | JSONB | NOT NULL | Параметры политики |

Ограничения таблицы:

- UNIQUE (organization_id, policy_type)

#### sso_configs — настройки корпоративного единого входа

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| organization_id | UUID | PRIMARY KEY REFERENCES organizations(id) | Организация |
| protocol | VARCHAR(8) | NOT NULL CHECK (protocol IN ('SAML','OIDC')) | Протокол |
| settings | JSONB | NOT NULL | Несекретные параметры провайдера |
| protected_credentials | BYTEA | NULL | Защищённые служебные секреты |

#### account_recovery — данные корпоративного восстановления доступа

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| organization_id | UUID | NOT NULL | Организация |
| user_id | UUID | NOT NULL | Участник |
| encrypted_recovery_key | BYTEA | NOT NULL | Ключ восстановления в зашифрованном виде |
| created_at | TIMESTAMPTZ | NOT NULL DEFAULT now() | Дата регистрации |

Ограничения таблицы:

- PRIMARY KEY (organization_id, user_id)
- FOREIGN KEY (organization_id, user_id) REFERENCES organization_members(organization_id, user_id)

Ключ восстановления шифруется так, что расшифровать его могут только администраторы организации, и только для участника, заранее согласившегося на восстановление.

#### audit_events — журнал событий безопасности

| Поле | Тип данных | Ограничения | Назначение |
|---|---|---|---|
| id | BIGINT | GENERATED ALWAYS AS IDENTITY PRIMARY KEY | Идентификатор события |
| user_id | UUID | REFERENCES users(id) | Инициатор (если известен) |
| organization_id | UUID | REFERENCES organizations(id) | Организация (если применимо) |
| event_type | VARCHAR(64) | NOT NULL | Тип события |
| object_id | UUID | NULL | Идентификатор объекта |
| occurred_at | TIMESTAMPTZ | NOT NULL DEFAULT now() | Дата события |
| success | BOOLEAN | NOT NULL | Результат |

Журнал фиксирует сам факт события и его участников, но не содержимое хранилища: пароли и ключи в него не попадают.

### 1.3. Запросы на создание таблиц

Ниже приведены запросы, создающие все таблицы модели в PostgreSQL. Связи между таблицами задаются внешними ключами (FOREIGN KEY), ограничения целостности — проверками CHECK и условиями UNIQUE. 

Составные внешние ключи, включающие организацию, гарантируют, что запись, коллекция, группа и участник всегда принадлежат одной организации, а составные первичные ключи промежуточных таблиц исключают дублирование связей.

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(254) NOT NULL UNIQUE,
    auth_verifier BYTEA NOT NULL,
    kdf JSONB NOT NULL,
    encrypted_user_key BYTEA NOT NULL,
    public_key BYTEA NOT NULL,
    encrypted_private_key BYTEA NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE devices (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id),
    platform VARCHAR(30) NOT NULL,
    last_seen_at TIMESTAMPTZ,
    UNIQUE (id, user_id)
);

CREATE TABLE sessions (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id),
    device_id UUID NOT NULL,
    refresh_token_hash BYTEA NOT NULL UNIQUE,
    expires_at TIMESTAMPTZ NOT NULL,
    revoked_at TIMESTAMPTZ,
    FOREIGN KEY (device_id, user_id) REFERENCES devices(id, user_id)
);

CREATE TABLE auth_methods (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id),
    method VARCHAR(16) NOT NULL CHECK (method IN ('totp','webauthn','passkey')),
    protected_secret BYTEA,
    credential_id BYTEA UNIQUE,
    public_key BYTEA,
    sign_count BIGINT NOT NULL DEFAULT 0 CHECK (sign_count >= 0),
    CHECK ((method = 'totp' AND protected_secret IS NOT NULL AND credential_id IS NULL AND public_key IS NULL) OR (method IN ('webauthn','passkey') AND protected_secret IS NULL AND credential_id IS NOT NULL AND public_key IS NOT NULL))
);

CREATE TABLE organizations (
    id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE organization_members (
    organization_id UUID NOT NULL REFERENCES organizations(id),
    user_id UUID NOT NULL REFERENCES users(id),
    role VARCHAR(16) NOT NULL CHECK (role IN ('owner','admin','member')),
    status VARCHAR(16) NOT NULL CHECK (status IN ('invited','active','suspended')),
    encrypted_org_key BYTEA,
    PRIMARY KEY (organization_id, user_id),
    CHECK (status <> 'active' OR encrypted_org_key IS NOT NULL)
);

CREATE TABLE groups (
    id UUID PRIMARY KEY,
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name VARCHAR(255) NOT NULL,
    UNIQUE (id, organization_id),
    UNIQUE (organization_id, name)
);

CREATE TABLE group_members (
    group_id UUID NOT NULL,
    organization_id UUID NOT NULL,
    user_id UUID NOT NULL,
    PRIMARY KEY (group_id, user_id),
    FOREIGN KEY (group_id, organization_id) REFERENCES groups(id, organization_id),
    FOREIGN KEY (organization_id, user_id) REFERENCES organization_members(organization_id, user_id)
);

CREATE TABLE folders (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id),
    encrypted_name BYTEA NOT NULL,
    UNIQUE (id, user_id)
);

CREATE TABLE collections (
    id UUID PRIMARY KEY,
    organization_id UUID NOT NULL REFERENCES organizations(id),
    encrypted_name BYTEA NOT NULL,
    UNIQUE (id, organization_id)
);

CREATE TABLE vault_items (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    organization_id UUID REFERENCES organizations(id),
    folder_id UUID,
    encrypted_data BYTEA NOT NULL,
    nonce BYTEA NOT NULL CHECK (octet_length(nonce) = 12),
    tag BYTEA NOT NULL CHECK (octet_length(tag) = 16),
    mac BYTEA NOT NULL CHECK (octet_length(mac) = 32),
    version BIGINT NOT NULL DEFAULT 1 CHECK (version > 0),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at TIMESTAMPTZ,
    CHECK ((user_id IS NOT NULL AND organization_id IS NULL) OR (user_id IS NULL AND organization_id IS NOT NULL)),
    CHECK (folder_id IS NULL OR user_id IS NOT NULL),
    FOREIGN KEY (folder_id, user_id) REFERENCES folders(id, user_id),
    UNIQUE (id, organization_id)
);

CREATE TABLE collection_items (
    collection_id UUID NOT NULL,
    item_id UUID NOT NULL,
    organization_id UUID NOT NULL,
    PRIMARY KEY (collection_id, item_id),
    FOREIGN KEY (collection_id, organization_id) REFERENCES collections(id, organization_id),
    FOREIGN KEY (item_id, organization_id) REFERENCES vault_items(id, organization_id)
);

CREATE TABLE collection_permissions (
    collection_id UUID NOT NULL,
    organization_id UUID NOT NULL,
    user_id UUID NOT NULL,
    can_edit BOOLEAN NOT NULL DEFAULT false,
    PRIMARY KEY (collection_id, user_id),
    FOREIGN KEY (collection_id, organization_id) REFERENCES collections(id, organization_id),
    FOREIGN KEY (organization_id, user_id) REFERENCES organization_members(organization_id, user_id)
);

CREATE TABLE group_permissions (
    collection_id UUID NOT NULL,
    organization_id UUID NOT NULL,
    group_id UUID NOT NULL,
    can_edit BOOLEAN NOT NULL DEFAULT false,
    PRIMARY KEY (collection_id, group_id),
    FOREIGN KEY (collection_id, organization_id) REFERENCES collections(id, organization_id),
    FOREIGN KEY (group_id, organization_id) REFERENCES groups(id, organization_id)
);

CREATE TABLE sends (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id),
    access_token_hash BYTEA NOT NULL UNIQUE,
    encrypted_data BYTEA NOT NULL,
    nonce BYTEA NOT NULL CHECK (octet_length(nonce) = 12),
    tag BYTEA NOT NULL CHECK (octet_length(tag) = 16),
    mac BYTEA NOT NULL CHECK (octet_length(mac) = 32),
    password_verifier BYTEA,
    expires_at TIMESTAMPTZ NOT NULL,
    max_access_count INTEGER CHECK (max_access_count > 0),
    access_count INTEGER NOT NULL DEFAULT 0 CHECK (access_count >= 0),
    revoked_at TIMESTAMPTZ,
    CHECK (max_access_count IS NULL OR access_count <= max_access_count)
);

CREATE TABLE sync_changes (
    revision BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id),
    item_id UUID NOT NULL,
    operation VARCHAR(10) NOT NULL CHECK (operation IN ('upsert','delete')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE sync_operations (
    user_id UUID NOT NULL REFERENCES users(id),
    operation_id UUID NOT NULL,
    item_id UUID NOT NULL,
    request_hash BYTEA NOT NULL,
    result VARCHAR(10) NOT NULL CHECK (result IN ('applied','conflict','rejected')),
    item_version BIGINT CHECK (item_version > 0),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, operation_id)
);

CREATE TABLE security_policies (
    id UUID PRIMARY KEY,
    organization_id UUID NOT NULL REFERENCES organizations(id),
    policy_type VARCHAR(64) NOT NULL,
    enabled BOOLEAN NOT NULL DEFAULT true,
    settings JSONB NOT NULL,
    UNIQUE (organization_id, policy_type)
);

CREATE TABLE sso_configs (
    organization_id UUID PRIMARY KEY REFERENCES organizations(id),
    protocol VARCHAR(8) NOT NULL CHECK (protocol IN ('SAML','OIDC')),
    settings JSONB NOT NULL,
    protected_credentials BYTEA
);

CREATE TABLE account_recovery (
    organization_id UUID NOT NULL,
    user_id UUID NOT NULL,
    encrypted_recovery_key BYTEA NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (organization_id, user_id),
    FOREIGN KEY (organization_id, user_id) REFERENCES organization_members(organization_id, user_id)
);

CREATE TABLE audit_events (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    organization_id UUID REFERENCES organizations(id),
    event_type VARCHAR(64) NOT NULL,
    object_id UUID,
    occurred_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    success BOOLEAN NOT NULL
);
```

---

## 2. Схема сервисов приложения

### 2.1. Архитектурная схема

Приложение построено по клиент-серверной схеме. Клиентская часть работает в доверенной среде пользователя: в ней выполняются шифрование данных до отправки и расшифрование после получения. Серверная часть выделена по функциональному назначению; перечисленные сервисы являются логическими компонентами и не обязательно развёртываются как отдельные микросервисы.

![Схема сервисов Bitwarden](images/фото1.png)

*Рисунок 2 — Логическая схема сервисов приложения Bitwarden.*

Двунаправленные стрелки обозначают обмен запросами и ответами, однонаправленная стрелка к резервным копиям — копирование данных. Сервер работает только с шифротекстом и служебными метаданными: идентификаторами, версиями и правами доступа. Мастер-пароль и ключи расшифрования в открытом виде ему не передаются, поэтому даже полный доступ к серверу не даёт доступа к содержимому хранилища. Названия сервисов и маршруты API — проектные решения данной работы и могут отличаться от устройства промышленной версии Bitwarden.

### 2.2. Назначение сервисов

| Сервис | Назначение |
|---|---|
| API Gateway | Единая точка входа для всех клиентских запросов: принимает их и направляет нужному серверному сервису. Для защищённых маршрутов проверяет токен доступа и ограничивает частоту запросов, защищая остальные сервисы от перегрузки и подбора данных. |
| Identity Service | Отвечает за регистрацию, вход и выпуск токенов доступа. Проводит двухфакторную проверку, поддерживает вход по passkeys и корпоративный единый вход через внешних поставщиков SSO. |
| Vault Service | Хранит и изменяет зашифрованные записи, папки и их связи с коллекциями. Содержимое записей сервер не расшифровывает: поиск, фильтрация, импорт и экспорт выполняются на клиенте после локального расшифрования. |
| Sync Service | Передаёт актуальные версии записей между устройствами пользователя. Выявляет конфликты версий и досылает накопившиеся изменения после восстановления соединения. |
| Send Service | Создаёт и выдаёт зашифрованные объекты безопасного обмена по ссылке. Проверяет срок действия ссылки, лимит открытий и дополнительный пароль, если отправитель его задал. |
| Organization Service | Управляет организациями, коллекциями и совместным доступом к записям. Проверяет права участников и раздаёт им ключ организации в зашифрованном для каждого виде, не зная его открытого значения. |
| Admin Service | Служит для управления пользователями, группами, политиками безопасности и настройками единого входа. Координирует корпоративное восстановление аккаунтов и формирование отчётов. |
| Audit Service | Регистрирует значимые события безопасности и действия администраторов. Предоставляет уполномоченным сотрудникам журналы для расследования инцидентов и отчётности; пароли и ключи в журнал не записываются. |

### 2.3. Клиентские и инфраструктурные компоненты

| Компонент | Назначение |
|---|---|
| Клиентский интерфейс | Предоставляет доступ к функциям приложения через расширения браузеров, мобильные и десктопные приложения, CLI и административную панель. Поиск, фильтрация, импорт и экспорт выполняются здесь после локального расшифрования. |
| Криптографическое ядро | Выполняет шифрование и расшифрование, деривацию ключей из мастер-пароля и проверку целостности данных. Защищает ключи в памяти и использует криптографически стойкий генератор случайных чисел. |
| Генератор паролей | Локально создаёт случайные пароли и парольные фразы с заданными параметрами. Сгенерированные значения не передаются серверу в открытом виде — в этом просто нет необходимости. |
| Модуль автозаполнения | Распознаёт поля ввода на сайте или в приложении и подставляет выбранные учётные данные. Работает с записями, уже расшифрованными на устройстве. |
| Локальный кеш | Хранит зашифрованные записи и изменения, ещё не отправленные на сервер. Благодаря ему приложение остаётся пригодным для работы без сети. |
| База данных | Хранит зашифрованные объекты, учётные сведения, версии записей, права доступа и события аудита. Дополнительно защищается прозрачным шифрованием на уровне хранения (TDE). |
| Резервное копирование и репликация | Обеспечивают восстановление после сбоев и отказоустойчивость. Копии сохраняют криптографическую защиту содержимого. |
| Внешний поставщик SSO | Подтверждает личность корпоративного пользователя по протоколам SAML или OpenID Connect. Ключи расшифрования хранилища ему не передаются. |

### 2.4. Протоколы взаимодействия

| Взаимодействующие компоненты | Протокол / механизм | Передаваемые данные |
|---|---|---|
| Клиент — API Gateway | HTTPS (TLS 1.3), REST, JSON | Запросы, токены, шифротекст, метаданные |
| API Gateway — серверные сервисы | Внутренний HTTPS, REST, JSON | Проверенный контекст пользователя, запросы и ответы |
| Sync — Vault | HTTPS / REST / JSON | Версии, изменения и зашифрованные записи |
| Vault — Organization | HTTPS / REST / JSON | Идентификаторы коллекций, сведения о правах |
| Admin — Organization / Audit | HTTPS / REST / JSON | Управляющие запросы, события и отчёты |
| Identity — внешний SSO | SAML 2.0 или OpenID Connect поверх HTTPS | Утверждения об идентичности, токены |
| Серверные сервисы — БД | SQL через защищённое соединение с СУБД | Запросы и результаты операций с данными |
| БД — резервные копии и реплики | Штатные механизмы выбранной СУБД | Копии данных и изменения |
| Клиентские модули между собой | Вызовы функций / локальные интерфейсы | Данные и ключи в доверенной клиентской среде |

Для внешнего API выбран протокол REST с обменом в формате JSON. Все маршруты начинаются с префикса /api/v1 — это позволяет обновлять интерфейс, не ломая существующие клиенты. Доступ к защищённым маршрутам передаётся заголовком Authorization: Bearer с токеном доступа (OAuth 2.0 / JWT). Частота запросов ограничена ста запросами в минуту на одного пользователя. 

### 2.5. Контракты API

Ниже описаны контракты четырёх ключевых сервисов: Identity, Vault, Sync и Send. Все пути указаны относительно префикса /api/v1. Тела запросов и ответов передаются в формате JSON (application/json), кроме запроса на выдачу OAuth-токена: он отправляется как данные формы (application/x-www-form-urlencoded), как того требует стандарт OAuth 2.0. Ответы со статусом 204 тела не имеют.

#### 2.5.1. Identity Service — аутентификация

| Метод и путь | Входные данные | Успешный ответ | Ошибки |
|---|---|---|---|
| POST /auth/register | email, authVerifier, kdf, encryptedUserKey | 201: userId | 400, 409, 429 |
| POST /auth/prelogin | email | 200: kdf (параметры деривации) | 400, 429 |
| POST /auth/login | email, authProof | 200: loginTicket и признак mfaRequired либо authorizationCode (если второй фактор не требуется) | 400, 401, 429 |
| POST /auth/mfa/verify | loginTicket, method, proof | 200: authorizationCode | 400, 401, 429 |
| POST /auth/token | grant_type, code, code_verifier либо refresh_token | 200: access_token, refresh_token, token_type, expires_in | 400, 401, 429 |

Логика входа устроена так. Если у пользователя включён второй фактор, /auth/login возвращает билет loginTicket, и одноразовый код авторизации выдаётся только после успешной проверки /auth/mfa/verify; без второго фактора код возвращается сразу. Код короткоживущий и привязан к конкретному клиенту. Его защита при передаче обеспечивается механизмом PKCE: клиент заранее передаёт выведенное из секрета значение code_challenge (маршрут GET /auth/authorize), а при обмене кода на токены подтверждает сам секрет (code_verifier), поэтому перехваченный код без секрета бесполезен.

authProof — доказательство знания мастер-пароля. Данное значение вычисляется из пароля на клиенте, и сервер по нему убеждается, что пароль известен, не получая сам пароль. Конкретный способ вычисления и проверки доказательства определяется криптографическим проектом. Поле encryptedUserKey сохраняется только в зашифрованной форме. Для входа по passkeys сервер заранее выдаёт устройству одноразовый запрос, который устройство подписывает своим закрытым ключом.

Пример успешного ответа /auth/token (условные значения):

```json
{
  "access_token": "<signed-jwt>",
  "refresh_token": "<opaque-token>",
  "token_type": "Bearer",
  "expires_in": 900
}
```

#### 2.5.2. Vault Service — управление хранилищем

| Метод и путь | Входные данные | Успешный ответ | Ошибки |
|---|---|---|---|
| GET /items | cursor (необязательно), токен | 200: items, nextCursor | 401, 429 |
| GET /items/{id} | UUID записи | 200: объект записи | 401, 404, 429 |
| POST /items | id, encryptedData, nonce, tag, mac | 201: объект записи | 400, 401, 403, 409, 429 |
| PUT /items/{id} | encryptedData, nonce, tag, mac, version | 200: обновлённая запись | 400, 401, 403, 404, 409, 429 |
| DELETE /items/{id} | UUID, If-Match (версия) | 204: без тела | 401, 403, 404, 409, 429 |

Пример запроса POST /api/v1/items:

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "encryptedData": "<base64-ciphertext>",
  "nonce": "<base64-nonce>",
  "tag": "<base64-gcm-tag>",
  "mac": "<base64-hmac>"
}
```

Пример ответа (201 Created):

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "encryptedData": "<base64-ciphertext>",
  "nonce": "<base64-nonce>",
  "tag": "<base64-gcm-tag>",
  "mac": "<base64-hmac>",
  "version": 1,
  "updatedAt": "2026-12-05T09:00:00Z"
}
```

encryptedData содержит зашифрованное содержимое записи: название, адрес сайта, логин и пароль. nonce — уникальное для данного ключа начальное значение AES-GCM; tag — тег аутентификации GCM, по которому получатель убеждается, что шифротекст не искажён; mac — дополнительная контрольная сумма HMAC-SHA-256 с отдельным ключом. Сами ключи шифрования в запрос не включаются: они известны только клиенту. version — номер версии записи, который сервер увеличивает при каждом изменении; updatedAt — дата и время изменения в UTC. Значения Base64 в примерах — условные заполнители, а не готовые криптограммы.

#### 2.5.3. Sync Service — синхронизация

| Метод и путь | Входные данные | Успешный ответ | Ошибки |
|---|---|---|---|
| GET /sync | cursor (необязательно), токен | 200: items, deletedIds, nextCursor | 400, 401, 429 |
| POST /sync/changes | changes — массив локальных изменений с идентификаторами и базовыми версиями | 200: results — результат каждого изменения | 400, 401, 429 |

Пример ответа на запрос GET /api/v1/sync?cursor=rev-120:

```json
{
  "items": [],
  "deletedIds": ["550e8400-e29b-41d4-a716-446655440000"],
  "nextCursor": "rev-121"
}
```

Получив такое тело, клиент удаляет локальную копию указанной записи и сохраняет новый курсор; при первом обращении без курсора возвращается полный доступный снимок данных. Каждое отправляемое изменение несёт operationId (идентификатор операции), operation (create, update или delete), id и baseVersion — версию записи, на которой основано изменение; при создании или изменении дополнительно передаются encryptedData, nonce, tag и mac. baseVersion позволяет обнаружить конфликт: если запись на сервере уже изменилась, чужие правки не будут молча перезаписаны. Идентификатор операции нужен для защиты от повтора: если запрос отправится второй раз, например после обрыва связи, сервер узнает уже обработанную операцию и не применит её дважды.

Ответ по каждой операции содержит operationId, status (applied, conflict или rejected) и актуальную версию записи при наличии доступа. При конфликте клиент получает актуальную версию и предлагает пользователю разрешить расхождение; расшифрование и разрешение конфликта выполняются только на клиенте.

#### 2.5.4. Send Service — безопасный обмен

| Метод и путь | Входные данные | Успешный ответ | Ошибки |
|---|---|---|---|
| POST /sends | encryptedData, nonce, tag, mac, expiresAt, maxAccessCount, passwordVerifier | 201: id, accessToken | 400, 401, 429 |
| DELETE /sends/{id} | идентификатор Send | 204: без тела | 401, 403, 404, 429 |
| POST /sends/{token}/access | token в пути; passwordProof, если задан пароль | 200: encryptedData, nonce, tag, mac | 400, 403, 410, 429 |

Создание и удаление Send доступны только владельцу по его токену доступа, а открытие — получателю ссылки, которому не требуется даже аккаунт в приложении. accessToken — случайный идентификатор доступа из ссылки; сервер хранит только его хеш и по базе данных не может восстановить саму ссылку. passwordProof — доказательство знания дополнительного пароля, вычисляемое на клиенте получателя: сам пароль по сети не передаётся. Код 410 Gone означает, что ссылка истекла, отозвана отправителем или её лимит открытий исчерпан; неверный дополнительный пароль даёт ошибку 403.

#### 2.5.5. Общие правила обработки ошибок

| HTTP-код | Значение |
|---|---|
| 400 Bad Request | Некорректные данные или параметры запроса |
| 401 Unauthorized | Отсутствие действительной аутентификации |
| 403 Forbidden | Недостаточно прав на операцию |
| 404 Not Found | Объект не найден либо его существование скрыто от пользователя |
| 409 Conflict | Конфликт версии или дублирование идентификатора |
| 429 Too Many Requests | Превышение лимита запросов; в ответе возвращается Retry-After |
| 500 Internal Server Error | Внутренняя ошибка без раскрытия технических подробностей |

Пример ошибки защищённого API (409):

```json
{
  "code": "VERSION_CONFLICT",
  "message": "Версия записи изменилась",
  "requestId": "req-001"
}
```

Для эндпоинта /auth/token ошибки возвращаются в стандартном формате OAuth с полем error. Внутренние ошибки сервера (500) возможны на любом маршруте и не раскрывают технических деталей, чтобы не помогать злоумышленнику.

---

## 3. Основные запросы и схема взаимодействия сервисов

### 3.1. Основные запросы

| Сценарий | Основные запросы | Сервисы |
|---|---|---|
| Вход пользователя | POST /auth/prelogin, GET /auth/authorize, POST /auth/login, POST /auth/mfa/verify (при MFA), POST /auth/token | API Gateway, Identity Service |
| Работа с хранилищем | GET /items, POST /items, PUT /items/{id}, DELETE /items/{id} | API Gateway, Vault Service, Organization Service (для общих записей) |
| Синхронизация | POST /sync/changes, GET /sync?cursor=... | API Gateway, Sync Service, Vault Service |
| Безопасный обмен | POST /sends, POST /sends/{token}/access | API Gateway, Send Service |

Все маршруты имеют префикс /api/v1. Обмен клиента с сервером выполняется по HTTPS (TLS 1.3), а обращения к базе данных — только со стороны серверных сервисов: клиент с базой напрямую не работает.

### 3.2. Sequence-диаграммы и описание взаимодействия

#### 3.2.1. Вход и аутентификация

![Sequence-диаграмма входа и аутентификации](images/фото3.png)

*Рисунок 3 — Вход и аутентификация пользователя.*

1. Пользователь вводит e-mail и мастер-пароль. Клиент получает параметры деривации ключа (KDF) через Identity Service и локально формирует доказательство аутентификации authProof; мастер-пароль на сервер не передаётся.
2. Клиент начинает авторизацию с PKCE и отправляет POST /auth/login. Identity Service проверяет доказательство по данным пользователей и определяет, требуется ли второй фактор.
3. Если второй фактор включён, клиент отправляет подтверждение через POST /auth/mfa/verify; сервис проверяет способ проверки по таблице auth_methods. После успешной проверки выдаётся одноразовый код авторизации; если второй фактор не требуется, код выдаётся сразу после проверки входа.
4. Клиент обменивает код на токены через POST /auth/token. Identity Service регистрирует сеанс в базе данных, клиент получает токены и локально разблокирует ключи расшифрования. При ошибке подтверждения вход отклоняется.

#### 3.2.2. Создание записи хранилища

![Sequence-диаграмма создания записи хранилища](images/фото4.png)

*Рисунок 4 — Создание записи хранилища.*

1. Пользователь создаёт запись. Клиент шифрует её содержимое до отправки и передаёт только encryptedData, nonce, tag и mac через POST /items.
2. API Gateway проверяет токен и направляет запрос в Vault Service. Для корпоративной записи Organization Service дополнительно проверяет членство и права пользователя по базе данных.
3. При успешной проверке Vault Service сохраняет шифротекст в таблице vault_items и фиксирует изменение в журнале sync_changes, чтобы другие устройства могли его получить.
4. Сервер возвращает 201 Created, идентификатор записи и номер версии 1. При отсутствии прав сохранение не выполняется — возвращается 403 Forbidden.

#### 3.2.3. Синхронизация устройств

![Sequence-диаграмма синхронизации устройств](images/фото5.png)

*Рисунок 5 — Синхронизация устройств.*

1. Клиент собирает локальные изменения в очередь и отправляет их через POST /sync/changes: для каждого изменения передаются operationId, тип операции и baseVersion — версия записи, на которой основано изменение.
2. Sync Service обращается к Vault Service: проверяются права и версии записей. Результат каждой операции записывается в sync_operations, а успешно применённые изменения — также в журнал sync_changes.
3. Сервер возвращает статус каждой операции: applied, conflict или rejected. При конфликте чужая новая версия не перезаписывается; разрешение расхождения выполняется на клиенте, где записи можно расшифровать и сравнить.
4. Через GET /sync?cursor=... клиент получает накопившиеся изменения, идентификаторы удалённых записей и новый курсор. Локальный кеш обновляется, данные расшифровываются на устройстве.

#### 3.2.4. Безопасный обмен Bitwarden Send

![Sequence-диаграмма создания и открытия Send](images/фото6.png)

*Рисунок 6 — Создание и открытие Send.*

1. Отправитель создаёт объект Send и задаёт ограничения. Клиент шифрует содержимое и создаёт ключ расшифрования, который помещается во фрагмент ссылки после символа # и на сервер не передаётся: серверу доступен только текст ссылки до этого символа.
2. Через POST /sends Send Service сохраняет шифротекст, хеш идентификатора доступа, срок действия и лимит открытий в таблице sends. Клиент получает идентификатор доступа и собирает ссылку для получателя.
3. Получатель открывает ссылку. Его клиент вызывает POST /sends/{token}/access и, если отправитель задал дополнительный пароль, передаёт доказательство знания пароля — сам пароль не пересылается.
4. Send Service проверяет идентификатор, срок действия, пароль и лимит открытий, затем атомарно увеличивает access_count и возвращает шифротекст. Получатель расшифровывает данные локально ключом из фрагмента ссылки. При нарушении любого ограничения доступ отклоняется.

---

## 4. Mind-map 

![Функциональная Mind-map приложения Bitwarden](images/фото7.png)

*Рисунок 7 — Функциональная mind-map приложения Bitwarden*

Метки у функций показывают, в каких клиентских интерфейсах они предусмотрены: W — веб-версия, D — десктопное приложение, M — мобильное приложение, X — браузерное расширение.

### 4.1. Основные блоки

| Блок | Назначение |
|---|---|
| **1. Хранилище и данные** | Управление записями разных типов: логинами, банковскими картами, защищёнными заметками. Включает размещение записей по папкам и коллекциям, поиск, а также импорт и экспорт данных. |
| **2. Безопасность и доступ** | Вход в аккаунт и подтверждение личности вторым фактором. Шифрование содержимого выполняется только на клиенте, поэтому этот блок определяет защиту всех данных приложения. |
| **3. Инструменты** | Генерация паролей и парольных фраз, автозаполнение учётных данных на сайтах и в приложениях. |
| **4. Обмен и синхронизация** | Согласование изменений между устройствами пользователя и защищённая передача данных другим людям через Bitwarden Send. |
| **5. Организации и управление** | Совместная работа с записями внутри организации: коллекции, группы и роли, политики безопасности, единый вход, восстановление доступа и журнал событий. |

### 4.2. Пояснения к узлам карты

| Узел | Пояснение |
|---|---|
| Записи | Хранение нескольких типов данных: логинов, банковских карт, защищённых заметок. Создание, изменение и удаление выполняет клиент, сервер получает только шифротекст. |
| Организации | Размещение записей по личным папкам и общим коллекциям, поиск и фильтрация по содержимому расшифрованной локально записи. |
| Перенос данных | Импорт из файлов CSV и JSON и из других менеджеров паролей; экспорт хранилища для резервной копии или перехода на другое приложение. |
| Аутентификация | Вход по мастер-паролю, дополнительная проверка вторым фактором (TOTP, аппаратные ключи) и вход по passkeys. |
| Защита данных | Шифрование выполняется на клиенте: содержимое защищено AES-256-GCM, ключи выводятся из мастер-пароля алгоритмом PBKDF2 или Argon2id. |
| Генератор | Создание случайных паролей и парольных фраз с настраиваемой длиной и составом символов. Работает локально, без обращения к серверу. |
| Автозаполнение | Подстановка логинов и паролей на сайтах и в мобильных приложениях с распознаванием полей ввода. Полноценно доступно в расширении и мобильных клиентах. |
| Синхронизация | Обмен изменениями между устройствами, работа офлайн с последующей досылкой изменений и разрешение конфликтов версий. |
| Bitwarden Send | Передача текста или файла по защищённой ссылке с ограничением срока действия, числа открытий и, при желании отправителя, дополнительным паролем. |
| Совместная работа | Общие записи и коллекции с правами доступа для участников организации. |
| Администрирование | Управление участниками, группами и ролями, политики безопасности, единый вход (SAML, OIDC), корпоративное восстановление доступа и журнал событий. |


