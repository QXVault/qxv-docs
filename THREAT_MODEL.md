# QXV — Threat Model

Этот документ явно разделяет: **что в модели угроз**, **что вне модели**, и **что пока не покрыто формально** (включая ИИ-агентов).

## 1. Модель угроз (in scope)

### 1.1. Криптографические атаки (классические)
- Подделка подписей (Ed25519 / ML-DSA) — покрыто PQC-подписью (ML-DSA production, Falcon draft/гибрид).
- Replay-атаки — `nonce` + `usedSignatures` в QC20.
- Double-reveal commitment — `Commitments.sol` (single reveal + `reveal_epoch`) + `zkvm-commit-future` (I2, модель Coq, прогон не завершён).
- Манипуляция случайностью — NTRU-VRF + commit-reveal (I3 — модель, не доказано).

### 1.2. Квантовый противник (Shor/Grover)
- ECDSA — **не используется** для новых транзакций (PQC с первого дня).
- zk-STARK — квантово-устойчив (хеш-допущения).
- Оценка: ML-DSA (FIPS 204), Falcon (FIPS 206, draft) — допущение A3.
- **Не покрыто:** NTRU-VRF (наша конструкция, не NIST) — внешний криптоанализ не проводился.

### 1.3. Атаки на консенсус
- 51% / эгоистичный майнинг — GRANDPA финальность + мониторинг концентрации (>45%) + чекпоинты (reorg ≤ 6) + I6/I7 (модели TLA+/Z3).
- Подкуп валидаторов — слэшинг + dilution (I8 — `unsat` в Z3).
- Long-range — weak subjectivity checkpoint.
- **Не покрыто формально:** финальность при сетевых разделах (partitions), liveness-гарантии при <2/3 честных.

### 1.4. Атаки на смарт-контракты
- Reentrancy — CEI pattern в QC721, проверено AttackSim (ReentrancyAttacker).
- Whitelist escape — QC20.escrowTransfer только для whitelisted.
- Threshold bypass в policy-кворе — dedup по pubkey в policy-service.
- Double-complete/refund в escrow — status checks + AttackSim.
- **Не покрыто формально:** экономические атаки на AMM (sandwich, manipulation) — commit-reveal защищает orderbook, но не AMM-формулу. AMM — Stage 0 mock, полноценный аудит нужен позже.

### 1.5. Атаки на фиатный шлюз
- Подмена webhook — HMAC-SHA256 (спецификация `specs/fiat/partner-webhook.json`, **реализация не полная** — Stage 0 stub).
- Idempotency — по `transaction_id` / `session_id`.
- Fraud (украденная карта) — ML-скоринг (спецификация, **не реализовано**).
- **Регуляторный риск:** фиатный шлюз работает через партнёрские сети (MoonPay/Transak/Wirex/Solaris/Marqeta/Railsr). Своя лицензия не предполагается на Stage 0. Открытый код ≠ лицензия. ФЗ-282 (РФ) — отдельный трек.

## 2. Вне модели угроз (out of scope)

- **Утечка ключа с устройства пользователя** — вне блокчейна. Митигации: L2 (биометрия/TPM/Secure Enclave) + L3 (экран) + квантовый сейф (2FA + QRNG) + социальное восстановление. Но формально это **не свойство протокола**.
- **Компрометация партнёрской сети** (MoonPay/Transak/etc) — митигация: мультисиг + резервы + Chainalysis KYT.
- **Компрометация SHA-3** (допущение A2) — вне модели.
- **Квантовый компьютер, взламывающий ML-DSA** (допущение A3) — вне модели.
- **Регуляторные запреты** в конкретных юрисдикциях — митигация: выбор юрисдикций (ОАЭ/Швейцария/Казахстан), отдельный РФ-трек.
- **Цензура/блокировки** на уровне сети/провайдера — вне модели.

## 3. ИИ-агенты: новая поверхность атаки (пробел!)

**Инварианты I1–I8 НЕ покрывают поведение ИИ-агентов.** Они про контракты, консенсус и криптографию. Двухслойная политика (on-chain `policy_hash` + off-chain `policy_ok` с кворумом) снижает риск, но **не является формальным доказательством** безопасности агента.

Известные векторы (не покрыты формально):

| Вектор | Что | Митигация сейчас | Статус |
|--------|-----|------------------|--------|
| Prompt-injection | Вредоносный ввод в контекст агента | Policy-verifier ловит выход за лимиты | 🟡 частично |
| Policy poisoning | Подмена `policy_json` off-chain | `H(policy) == policy_hash` в STARK | 🟡 зависит от policy-service |
| Agent compromise | Взлом агента → попытка слива | Лимиты + L2/L3 + qxv-policy-service dedup | 🟡 частично |
| Key extraction | Кража ключа агента | Secure Enclave / HSM | ⚪ вне протокола |
| Collusion | Сговор нескольких агентов | — | 🔴 не покрыто |

**Что нужно (Stage 1+):**
- Формальные инварианты **I9+** про поведение ИИ-агентов (policy enforcement, лимиты, контрагенты).
- Threat-modeling для prompt-injection / policy poisoning.
- Отдельный аудит агентского слоя.

## 4. Известные ограничения Stage 0

- **`qxv-core` и `qxv-zkvm` в разработке** — ядро сети и zkVM-контуры не готовы. Контракты и сервисы — обвязка вокруг ядра, которое ещё не собрано.
- **`qxv-wallet` в разработке** — пользовательского пути (создать ключ → подписать → отправить) в открытом виде нет.
- **`qxv-fiat-gateway` — Stage 0 stub:** HMAC-проверка партнёров, ML-fraud, rate-oracle не реализованы.
- **`qxv-qrng-oracle` `/entropy` — placeholder** (os.urandom). Qiskit Aer — reference model, не источник энтропии.
- **`qxv-policy-service`:** in-memory store, нет PostgreSQL, нет `/rotate`, нет HSM для ключей сервисов.
- **`qxv-explorer`:** mock-данные, RPC не подключён.
- **`qxv-formal`:** Z3 — I4, I7, I8 proven (unsat); Apalache — I1 bounded OK (length=3); Coq — I2 skeleton; TLA+ — I3, I5, I6 models pending.
- **Внешний аудит не проводился.**
- **Bug bounty не финансируется** на Stage 0.

## 5. Приоритеты закрытия (Stage 1+)

1. **`qxv-core` + `qxv-zkvm`** — без них «квантовая броня» — план, а не факт.
2. **Внешний аудит** (Trail of Bits / Cure53 / аналог) — хотя бы `qxv-contracts` + `qxv-formal`.
3. **Формальные инварианты I9+** для ИИ-агентов.
4. **Полный прогон I1, I2, I3, I5, I6** в TLA+/Coq.
5. **Property-based тесты** для контрактов (Foundry fuzz) — расширить за пределы unit-тестов.
6. **`qxv-wallet`** — пользовательский путь.
7. **Bug bounty** — с запуском testnet.

## Ссылки

- [SECURITY.md](SECURITY.md) — политика раскрытия
- [assumptions.md](https://github.com/QXVault/qxv-formal/blob/main/assumptions.md) — A1–A5
- [docs/07-invariants.md](docs/07-invariants.md) — I1–I8
- [docs/31-risks.md](docs/31-risks.md) — реестр рисков

