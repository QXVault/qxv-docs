# 22. DEX — децентрализованная биржа

## 22.1. Что это

qxv-dex — децентрализованная биржа, объединяющая ордербук и AMM-пулы.

## 22.2. Функции

| Функция | Описание |
|---------|----------|
| Ордербук | Лимитные + маркет-ордера, on-chain settlement |
| AMM-пулы | Формула, устойчивая к MEV (QRNG в маршрутизации) |
| Свапы | Между любыми парами, включая wQXV |
| Фарминг | LP-токены, награды в QXV |
| MEV-защита | PQC-подписи + commit-reveal для ордеров |

## 22.3. Техническая архитектура

- **Off-chain матчинг:** Rust (быстрый, без газа).
- **On-chain settlement:** qxv-contracts (PQC-подписи).
- **MEV-защита:** commit-reveal для ордеров.

## 22.4. Поток ордера

1. Пользователь создаёт ордер -> подписывает PQC -> отправляет в matching engine.
2. Matching engine сопоставляет ордера в памяти (BTreeMap).
3. При совпадении -> settlement-транзакция on-chain (PQC-подпись).
4. MEV-защита: ордер проходит commit (H(order) + nonce) -> reveal (order) -> settlement.

## 22.5. AMM-пулы

- Формула: x * y = k (constant product), с комиссией 0.3%.
- QRNG в маршрутизации: порядок исполнения свапов нельзя предсказать.
- LP-токены: награды в QXV из пула «Валидаторы и стейкинг».

## 22.6. MEV-защита

- PQC-подписи: нельзя подделать порядок ордеров.
- Commit-reveal: ордер скрыт до reveal -> нельзя front-run.
- QRNG: выбор маршрута и порядка исполнения непредсказуем.

## 22.7. Схема БД (matching engine)

~~~sql
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    user_name TEXT NOT NULL,
    pair TEXT NOT NULL,
    side TEXT NOT NULL,
    price NUMERIC(38, 18) NOT NULL,
    amount NUMERIC(38, 18) NOT NULL,
    filled NUMERIC(38, 18) DEFAULT 0,
    status TEXT NOT NULL DEFAULT 'open',
    nonce BYTEA NOT NULL,
    pqc_sig BYTEA NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE trades (
    id BIGSERIAL PRIMARY KEY,
    buy_order_id BIGINT REFERENCES orders(id),
    sell_order_id BIGINT REFERENCES orders(id),
    price NUMERIC(38, 18) NOT NULL,
    amount NUMERIC(38, 18) NOT NULL,
    settlement_tx_hash BYTEA,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE amm_pools (
    id BIGSERIAL PRIMARY KEY,
    token_a TEXT NOT NULL,
    token_b TEXT NOT NULL,
    reserve_a NUMERIC(38, 18) NOT NULL,
    reserve_b NUMERIC(38, 18) NOT NULL,
    fee_bps INT NOT NULL DEFAULT 30,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
~~~

## 22.8. Команды (API)

| Метод | Описание |
|-------|----------|
| POST /orders | Создать ордер (commit) |
| POST /orders/reveal | Раскрыть ордер |
| DELETE /orders/:id | Отменить ордер |
| GET /orderbook/:pair | Стакан |
| GET /trades/:pair | История сделок |
| POST /pools | Создать AMM-пул |
| POST /pools/:id/swap | Свап через пул |

## 22.9. Тесты

- Matching: лимитный + маркет-ордер -> сделка.
- MEV: front-run невозможен (commit-reveal).
- AMM: x * y = k инвариант.
- Settlement: PQC-подпись валидна.
