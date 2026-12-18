# 20. Мессенджер QXV Chat

## 20.1. Функции

| Функция | Описание |
|---------|----------|
| Текст | Обычные сообщения |
| Фото / видео | Медиа с превью |
| Кружочки | Видеосообщения |
| Голосовые | С автоматической расшифровкой |
| Монеты в чате | Кнопка «Отправить» -> выбор монеты -> сумма -> отправка |
| Группы | До 10 000 участников бесплатно |
| Каналы | Для проектов, сообществ |
| Реакции | Набор эмодзи |
| Исчезающие | Автоудаление по таймеру |
| E2E | ML-KEM (обмен ключами) + ML-DSA (подписи) |

## 20.2. Техническая архитектура

- **Backend:** Rust + WebSocket-серверы (tokio-tungstenite).
- **Хранение медиа:** IPFS + шифрование.
- **E2E-шифрование:** ML-KEM для обмена ключами + ML-DSA для подписи.
- **Плагин:** Flutter plugin qxv_chat + npm @qxv/chat.

## 20.3. WebSocket API

| Событие | Направление | Payload |
|---------|-------------|---------|
| message | client -> server | { chat_id, type, content, encrypted } |
| message | server -> client | { chat_id, sender, type, content, timestamp } |
| money_sent | client -> server | { chat_id, to, amount, token, biometric_attestation } |
| money_confirmed | server -> client | { tx_hash, amount, timestamp } |

## 20.4. Модерация и санкционные фильтры

- On-chain репутация + off-chain ML-фильтр для спама.
- Санкционный скрининг: интеграция с Chainalysis / TRM Labs для проверки адресов до отправки монет в чате. При флаге — транзакция блокируется, пользователь уведомляется.
- Жалобы -> арбитраж по QRNG-выбору.

## 20.5. Метаданные и регуляторные запросы

- E2E-шифрование: сервер не хранит контент, только маршрутную информацию.
- Минимизация метаданных — принцип дизайна.
- РФ-требования: проект указания ЦБ (сентябрь 2026) предлагает обязать криптосервисы хранить данные клиентов и переписку с круглосуточным удалённым доступом силовому ведомству. Если QXV будет обслуживать РФ-резидентов через лицензированного оператора — это требование станет применимым. Решение: РФ-ветка — отдельный трек с отдельной инфраструктурой хранения.

## 20.6. L3-подтверждение

Каждая отправка монет в чате требует экрана подтверждения (крупный текст + кнопка «Подтвердить»), даже если инициирована голосом. Голос — ввод, не авторизация.

## 20.7. Схема БД (только метаданные)

~~~sql
CREATE TABLE chats (
    id BIGSERIAL PRIMARY KEY,
    chat_type TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE chat_members (
    chat_id BIGINT REFERENCES chats(id),
    user_name TEXT NOT NULL,
    role TEXT NOT NULL DEFAULT 'member',
    joined_at TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (chat_id, user_name)
);

CREATE TABLE messages_meta (
    id BIGSERIAL PRIMARY KEY,
    chat_id BIGINT REFERENCES chats(id),
    sender_name TEXT NOT NULL,
    message_type TEXT NOT NULL,
    content_hash BYTEA NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
~~~

**Ключевое:** в messages_meta хранится content_hash (хеш зашифрованного контента), не сам контент. Сервер не может прочитать сообщения.

## 20.8. Монетизация

- Текст/медиа: бесплатно.
- Монеты в чате: стандартная комиссия сети.
- Группы 10k+: премиум в QXV.
- Боты: 100 QXV (50% сжигается).
- Стимулы: активные P2P-трейдеры и авторы каналов получают QXV из пула «P2P и мессенджер» (3% эмиссии).
