# 16. Базы данных (PostgreSQL)

## 16.1. qxv-policy-service

~~~sql
CREATE TABLE policies (
    policy_hash BYTEA PRIMARY KEY,
    owner_name TEXT NOT NULL,
    agent_id BYTEA NOT NULL,
    min_threshold SMALLINT NOT NULL,
    policy_json JSONB NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    expires_at TIMESTAMPTZ
);

CREATE TABLE quorum_signatures (
    id BIGSERIAL PRIMARY KEY,
    policy_hash BYTEA NOT NULL REFERENCES policies(policy_hash),
    tx_payload_hash BYTEA NOT NULL,
    service_id BYTEA NOT NULL,
    signature BYTEA NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_quorum_policy ON quorum_signatures(policy_hash);
~~~

## 16.2. qxv-exchange (CEX)

~~~sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email TEXT UNIQUE NOT NULL,
    kyc_status TEXT NOT NULL DEFAULT 'pending',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE balances (
    user_id BIGINT REFERENCES users(id),
    asset TEXT NOT NULL,
    amount NUMERIC(38, 18) NOT NULL DEFAULT 0,
    PRIMARY KEY (user_id, asset)
);

CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id),
    pair TEXT NOT NULL,
    side TEXT NOT NULL,
    price NUMERIC(38, 18) NOT NULL,
    amount NUMERIC(38, 18) NOT NULL,
    status TEXT NOT NULL DEFAULT 'open',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE kyc_documents (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id),
    provider TEXT NOT NULL,
    provider_ref TEXT NOT NULL,
    status TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
~~~

## 16.3. qxv-p2p

~~~sql
CREATE TABLE p2p_offers (
    id BIGSERIAL PRIMARY KEY,
    seller_id BIGINT NOT NULL,
    asset TEXT NOT NULL,
    fiat TEXT NOT NULL,
    amount NUMERIC(38, 18) NOT NULL,
    price NUMERIC(38, 18) NOT NULL,
    min_limit NUMERIC(38, 18),
    max_limit NUMERIC(38, 18),
    status TEXT NOT NULL DEFAULT 'active',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE p2p_trades (
    id BIGSERIAL PRIMARY KEY,
    offer_id BIGINT REFERENCES p2p_offers(id),
    buyer_id BIGINT NOT NULL,
    seller_id BIGINT NOT NULL,
    amount NUMERIC(38, 18) NOT NULL,
    fiat_amount NUMERIC(38, 18) NOT NULL,
    escrow_tx_hash BYTEA,
    status TEXT NOT NULL DEFAULT 'pending',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE disputes (
    id BIGSERIAL PRIMARY KEY,
    trade_id BIGINT REFERENCES p2p_trades(id),
    arbiter_id BIGINT NOT NULL,
    resolution TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE reputation (
    user_id BIGINT PRIMARY KEY,
    completed_trades INT DEFAULT 0,
    disputed_trades INT DEFAULT 0,
    score NUMERIC(5, 2) DEFAULT 0
);
~~~

## 16.4. qxv-chat (только метаданные)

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

## 16.5. qxv-fiat-gateway — cards

~~~sql
CREATE TABLE cards (
    id BIGSERIAL PRIMARY KEY,
    user_name TEXT NOT NULL,
    card_token TEXT UNIQUE NOT NULL,
    partner TEXT NOT NULL,
    partner_card_id TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'active',
    created_at TIMESTAMPTZ DEFAULT NOW()
);
~~~

## 16.6. qxv-fiat-gateway — nfc_tx

~~~sql
CREATE TABLE nfc_tx (
    id BIGSERIAL PRIMARY KEY,
    transaction_id TEXT UNIQUE NOT NULL,
    user_name TEXT NOT NULL,
    card_id BIGINT REFERENCES cards(id),
    merchant TEXT NOT NULL,
    amount_fiat NUMERIC(38, 2) NOT NULL,
    currency TEXT NOT NULL,
    qxv_amount NUMERIC(38, 18) NOT NULL,
    rate NUMERIC(38, 18) NOT NULL,
    status TEXT NOT NULL,
    decline_reason TEXT,
    qxv_tx_hash BYTEA,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_nfc_user ON nfc_tx(user_name, created_at DESC);
~~~

## 16.7. qxv-fiat-gateway — onramp_sessions

~~~sql
CREATE TABLE onramp_sessions (
    id BIGSERIAL PRIMARY KEY,
    session_id TEXT UNIQUE NOT NULL,
    user_name TEXT NOT NULL,
    partner TEXT NOT NULL,
    amount_fiat NUMERIC(38, 2) NOT NULL,
    currency TEXT NOT NULL,
    qxv_amount NUMERIC(38, 18),
    status TEXT NOT NULL,
    partner_url TEXT NOT NULL,
    qxv_tx_hash BYTEA,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    completed_at TIMESTAMPTZ
);
~~~

## 16.8. qxv-fiat-gateway — offramp_requests

~~~sql
CREATE TABLE offramp_requests (
    id BIGSERIAL PRIMARY KEY,
    request_id TEXT UNIQUE NOT NULL,
    user_name TEXT NOT NULL,
    partner TEXT NOT NULL,
    qxv_amount NUMERIC(38, 18) NOT NULL,
    amount_fiat NUMERIC(38, 2),
    currency TEXT NOT NULL,
    destination_type TEXT NOT NULL,
    destination_token TEXT NOT NULL,
    status TEXT NOT NULL,
    fee NUMERIC(38, 18) NOT NULL,
    qxv_tx_hash BYTEA,
    payout_ref TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    completed_at TIMESTAMPTZ
);
~~~

## 16.9. qxv-fiat-gateway — kyc_status

~~~sql
CREATE TABLE kyc_status (
    user_name TEXT PRIMARY KEY,
    level SMALLINT NOT NULL DEFAULT 0,
    provider TEXT,
    provider_ref TEXT,
    document_verified BOOLEAN DEFAULT FALSE,
    selfie_verified BOOLEAN DEFAULT FALSE,
    address_verified BOOLEAN DEFAULT FALSE,
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
~~~
