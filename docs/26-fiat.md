# 26. Фиатный слой: NFC, покупка, вывод

## 26.1. Обзор: три продукта, партнёрская модель

| Продукт | Что | Партнёр |
|---------|-----|---------|
| NFC-оплата (QXV Pay) | Телефон/карта -> терминал -> списание QXV -> фиат продавцу | BIN-спонсор + эмитент + эквайринг |
| On-ramp (покупка) | Фиат с карты -> QXV | MoonPay / Transak / Ramp |
| Off-ramp (вывод) | QXV -> фиат на карту/счёт | Партнёр-офрампа + банк |

**Ключевой принцип:** все фиатные операции идут через партнёрские сети. QXV не получает лицензию эмитента, MSB или EMI на старте. QXV — технологический слой (gateway, конвертация, риск-скоринг, UX), партнёр — лицензированный слой (KYC/AML, карты, банковские рельсы).

## 26.2. Партнёрская сеть

### BIN-спонсоры и эмитенты (NFC)

| Партнёр | Что даёт | Юрисдикция | Комиссия |
|---------|----------|-----------|----------|
| Wirex | Готовая крипто-карта (white-label) | Global | 1-2% оборота |
| Solaris | EMI-лицензия (Германия), Visa/Mastercard | EU | 0.15-0.25 EUR/tx |
| Marqeta | BIN-спонсор, API эмиссии, токенизация | US, EU, UK | 0.10-0.30 USD/tx |
| Railsr | BIN-спонсор, карты, токенизация | UK, EU | 0.10-0.20 GBP/tx |

Рекомендация: старт с Wirex (быстро, крипто-нативно) -> миграция на Solaris (своя BIN-программа) на этапе роста.

### On-ramp партнёры

| Партнёр | Покрытие | Комиссия |
|---------|----------|----------|
| MoonPay | 160+ стран | 1-4.5% |
| Transak | 150+ стран | 0.5-5% |
| Ramp Network | EU, US | 1-3% |
| Banxa | 100+ стран | 1-3% |

### Off-ramp партнёры

| Партнёр | Вывод на | Покрытие | Комиссия |
|---------|----------|----------|----------|
| MoonPay | Карта, банк | 50+ стран | 1.5-4% |
| Transak | Карта, банк | 60+ стран | 1-3% |
| Ramp | Банк (SEPA) | EU | 1-2% |
| Wirex | Карта | Global | 1-2% |

### KYC/AML и курсовые оракулы

| Партнёр | Что |
|---------|-----|
| Sumsub | KYC L1-L3, liveness, документы |
| Onfido | KYC, биометрия |
| Chainalysis KYT | AML-скрининг on-chain адресов |
| Chainlink / Pyth | Курсовые оракулы QXV/фиат |

## 26.3. NFC-оплата (QXV Pay)

### Архитектура

Пользователь -> NFC (EMV-токен) -> POS-терминал -> банковская сеть -> BIN-спонсор -> webhook (HMAC) -> QXV Fiat Gateway -> проверки (idempotency, KYC, limits, rate, fraud, balance) -> списание QXV -> record_fiat_tx on-chain -> ответ -> зачисление фиата продавцу.

### Лимиты и KYC

| Уровень KYC | Что нужно | Лимит на tx | Дневной | Месячный |
|-------------|-----------|-------------|---------|----------|
| L0 | Email | — | — | — |
| L1 | Телефон | 50 USD | 100 USD | 500 USD |
| L2 | Документ + селфи | 500 USD | 5 000 USD | 50 000 USD |
| L3 | + адрес | 5 000 USD | 25 000 USD | 250 000 USD |

Для NFC-оплаты минимум L2.

### Fraud-защита

- ML-модель (XGBoost/LightGBM): score > 0.7 -> decline, 0.4-0.7 -> 3D Secure, < 0.4 -> approve.
- Правила: сумма > 500 USD -> 3DS; новый merchant + >200 USD -> 3DS; геолокация не совпадает -> 3DS; 3 declined подряд -> блокировка 30 мин.

### Webhook (Rust)

~~~rust
pub async fn handle_nfc_authorization(
    State(state): State<AppState>,
    Json(req): Json<NfcAuthorizationRequest>,
) -> Result<Json<NfcAuthorizationResponse>, Error> {
    verify_partner_signature(&req, &state.partner_key)?;

    if let Some(existing) = state.db.get_nfc_tx(&req.transaction_id).await? {
        return Ok(Json(NfcAuthorizationResponse::from_existing(existing)));
    }

    let user = state.db.find_by_card_token(&req.card_token).await?;
    let kyc = state.db.get_kyc(&user.name).await?;
    if kyc.level < 2 { return Ok(Json(NfcAuthorizationResponse::declined("KYC_REQUIRED"))); }

    if !state.limits.check(&user, req.amount_fiat).await?.ok {
        return Ok(Json(NfcAuthorizationResponse::declined("LIMIT_EXCEEDED")));
    }

    let rate = state.rates.qxv_to_fiat(&req.currency).await?;
    let qxv_amount = req.amount_fiat / rate;

    let score = state.risk.score(&user, &req).await?;
    if score > 0.7 { return Ok(Json(NfcAuthorizationResponse::declined("FRAUD_SUSPECTED"))); }
    if score > 0.4 { return Ok(Json(NfcAuthorizationResponse::challenge_3ds())); }

    if state.wallet.balance(&user).await? < qxv_amount {
        return Ok(Json(NfcAuthorizationResponse::declined("INSUFFICIENT_FUNDS")));
    }

    let tx_hash = state.wallet.spend_qxv(&user, qxv_amount).await?;
    state.chain.record_fiat_tx(&FiatTxRecord { /* ... */ }).await?;

    Ok(Json(NfcAuthorizationResponse::approved(tx_hash)))
}
~~~

### HCE / Apple Pay

- Android: HCE (Host Card Emulation) через HostApduService.
- iOS: только партнёрская токенизация Apple Pay (Wirex/Solaris SDK).
- Google Pay: партнёрская токенизация.

## 26.4. On-ramp (покупка)

Поток: пользователь выбирает «Купить QXV» -> Gateway создаёт сессию у партнёра -> WebView -> 3DS -> партнёр конвертирует фиат -> QXV -> webhook session.completed -> Gateway зачисляет QXV на @name.

Комиссия QXV: +0.5% сверху партнёра.

~~~rust
pub async fn handle_onramp_webhook(
    State(state): State<AppState>,
    Json(req): Json<OnrampWebhook>,
) -> Result<Json<()>, Error> {
    verify_partner_signature(&req, &state.partner_key(&req.partner))?;
    let session = state.db.get_onramp_session(&req.session_id).await?
        .ok_or(Error::SessionNotFound)?;
    if session.status == "completed" { return Ok(Json(())); }
    if req.status == "completed" {
        let tx_hash = state.wallet.credit_qxv(&session.user_name, req.qxv_amount).await?;
        state.db.update_onramp_session(&req.session_id, "completed", Some(tx_hash), Some(req.qxv_amount)).await?;
    } else if req.status == "failed" {
        state.db.update_onramp_session(&req.session_id, "failed", None, None).await?;
    }
    Ok(Json(()))
}
~~~

## 26.5. Off-ramp (вывод)

Поток: KYC L3 -> лимиты -> курс -> комиссия -> L2+L3 подтверждение -> списание QXV в escrow -> запрос к партнёру -> выплата -> webhook -> финализация/возврат escrow.

### Escrow-контракт

~~~solidity
contract OfframpEscrow {
    enum EscrowStatus { Pending, Completed, Refunded }
    struct Escrow {
        address user;
        uint256 qxvAmount;
        bytes32 requestId;
        uint64 createdAt;
        EscrowStatus status;
    }
    mapping(bytes32 => Escrow) public escrows;
    address public gateway;

    function create(bytes32 requestId, address user, uint256 qxvAmount) external onlyGateway {
        escrows[requestId] = Escrow(user, qxvAmount, requestId, uint64(block.timestamp), EscrowStatus.Pending);
    }
    function complete(bytes32 requestId, address partner) external onlyGateway {
        Escrow storage e = escrows[requestId];
        require(e.status == EscrowStatus.Pending, "not pending");
        e.status = EscrowStatus.Completed;
        QC20(qxv).transfer(partner, e.qxvAmount);
    }
    function refund(bytes32 requestId) external onlyGateway {
        Escrow storage e = escrows[requestId];
        require(e.status == EscrowStatus.Pending, "not pending");
        e.status = EscrowStatus.Refunded;
        QC20(qxv).transfer(e.user, e.qxvAmount);
    }
}
~~~

## 26.6. Безопасность фиатного слоя

| Угроза | Защита |
|--------|--------|
| Подмена webhook | HMAC-SHA256 + timestamp (5 мин) |
| Replay webhook | Idempotency по transaction_id / session_id / request_id |
| Fraud (украденная карта) | ML-скоринг + 3D Secure + лимиты |
| Отмывание (AML) | Chainalysis KYT + Sumsub |
| Манипуляция курсом | Chainlink/Pyth + приостановка при недоступности > 30 сек |
| Escrow-атака | onlyGateway + аудит + мультисиг |
| Кража устройства | L2 (биометрия) + L3 (экран) + лимиты |
| Insider | Мультисиг на escrow + аудит-лог |
| Санкции | Chainalysis sanctions screening |
| Chargeback | Резерв 5% от оборота на 90 дней |

## 26.7. Регуляторка

| Юрисдикция | Что нужно | Партнёр |
|------------|-----------|---------|
| ОАЭ | VARA (или партнёр) | Wirex / Solaris |
| Швейцария | FINMA (или партнёр) | Solaris |
| Казахстан | AFSA (или партнёр) | Wirex |
| EU | MiCA + EMI (партнёр) | Solaris / Railsr |
| UK | FCA (партнёр) | Railsr |
| US | MSB (партнёр) | Marqeta |
| РФ | ФЗ-282 (не обслуживаем до лицензии ЦБ) | — |

## 26.8. Экономика и дорожная карта

Комиссия QXV: NFC 0.3%, on-ramp 0.5%, off-ramp 0.5%.

Фазы:
- A: on-ramp (MoonPay/Transak) — 4-6 недель.
- B: off-ramp (MoonPay) — 6-8 недель.
- C: NFC-карта (Wirex white-label) — 8-12 недель.
- D: своя BIN-программа (Solaris) — 16-20 недель.
- E: Android HCE + Apple Pay — 12-16 недель.
