# 23. CEX — централизованная биржа

## 23.1. Что это

qxv-exchange — централизованная биржа для фиата и KYC. Отдельный репозиторий и отдельная команда (fintech + compliance), поскольку CEX — это лицензии, KYC, регуляторка и отдельный бизнес.

## 23.2. Функции

| Функция | Описание |
|---------|----------|
| Фиатные пары | QXV/RUB, QXV/USD, QXV/EUR, QXV/KZT, QXV/AED |
| KYC/AML | Через партнёра (Sumsub / Onfido) |
| Кастодиальный кошелёк | Для тех, кто не хочет держать ключи |
| Партнёрская ликвидность | MoonPay / Transak для карт |
| Спот-торговля | Пары с другими монетами |

## 23.3. Стратегия

- Партнёрская модель на старте (MoonPay / Transak).
- Своя лицензия — позже, когда объёмы оправдают.
- Юрисдикции: ОАЭ, Швейцария, Казахстан.
- РФ-рынок — опциональный, отдельный workstream (ФЗ-282, реестр ЦБ, партнёрство с лицензированным оператором).

## 23.4. Архитектура

- **Backend:** Rust (axum), PostgreSQL.
- **Frontend:** React.
- **KYC/AML:** Sumsub / Onfido (webhook).
- **Кастодиальный кошелёк:** мультисиг + аудит.
- **Партнёрская ликвидность:** MoonPay / Transak.
- **Фиатные расчёты:** через партнёрские сети (банковские рельсы партнёра).

## 23.5. Поток депозита

1. Пользователь регистрируется -> email + пароль.
2. Проходит KYC (Sumsub): документ + селфи -> L2.
3. Покупает QXV через MoonPay / Transak (on-ramp) -> зачисление на кастодиальный счёт.
4. Торгует на спот-паре (QXV/USD и т.д.).

## 23.6. Поток вывода

1. Пользователь запрашивает вывод фиата.
2. Проверка KYC L3 (документ + селфи + адрес).
3. Проверка лимитов.
4. Списание QXV в escrow.
5. Запрос к партнёру-офрампу.
6. Партнёр выплачивает фиат на карту/счёт.
7. Webhook payout.completed -> финализация escrow.

## 23.7. Схема БД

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

CREATE TABLE deposits (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id),
    asset TEXT NOT NULL,
    amount NUMERIC(38, 18) NOT NULL,
    provider TEXT NOT NULL,
    provider_ref TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'pending',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE withdrawals (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id),
    asset TEXT NOT NULL,
    amount NUMERIC(38, 18) NOT NULL,
    fee NUMERIC(38, 18) NOT NULL,
    destination_type TEXT NOT NULL,
    destination_token TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'pending',
    created_at TIMESTAMPTZ DEFAULT NOW()
);
~~~

## 23.8. Команды (API)

| Метод | Описание |
|-------|----------|
| POST /auth/register | Регистрация |
| POST /auth/login | Вход |
| POST /kyc/start | Начать KYC |
| GET /kyc/status | Статус KYC |
| POST /deposits/onramp | Создать on-ramp сессию |
| POST /withdrawals/offramp | Создать off-ramp запрос |
| POST /orders | Создать ордер |
| DELETE /orders/:id | Отменить ордер |
| GET /orderbook/:pair | Стакан |
| GET /trades/:pair | История сделок |

## 23.9. Комплаенс

- KYC/AML: Sumsub / Onfido.
- On-chain AML: Chainalysis KYT.
- Travel Rule (FATF): запись факта on-chain, без PII.
- Санкционный скрининг: Chainalysis sanctions screening.
- Резерв 5% на chargeback (90 дней).
- Отчётность: по требованиям юрисдикции (ОАЭ, Швейцария, Казахстан).

## 23.10. Риски

| Риск | Митигация |
|------|-----------|
| Лицензии | Партнёрская модель на старте |
| KYC-затраты | Партнёр (Sumsub) |
| Chargeback | Резерв 5% |
| Манипуляция курсом | Chainlink / Pyth + fallback |
| Insider | Мультисиг + аудит-лог |
| РФ-регуляторка | Отдельный workstream |
