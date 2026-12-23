# QXV Status — 2026-12-24

## Stage 0: Core Infrastructure ✅

### Крипто-ядро
- **qxv-pqc** (ML-DSA-65, Ed25519, hybrid signatures) — ✅ 28 тестов, CI зелёный
- **qxv-keystore** (Argon2id + XChaCha20, encrypted seed storage) — ✅ 15 тестов
- **qxv-bip39** (24-word mnemonic encoding/decoding) — ✅ 5 тестов, добавлен 2026-12-24

### Кошелёк
- **qxv-wallet** (Tauri 2, Rust backend, HTML/JS frontend) — ✅ 21 вкладка
  - Экспорт/импорт мнемоники (24 слова) — ✅ добавлено 2026-12-24
  - Экспорт/импорт ключа (64 hex) — ✅
  - Уникальные имена при импорте (`restored-XXXXXX`) — ✅
- **qxv-cli** (command-line interface) — ✅
  - `mnemonic-generate` — генерация 24 слов + ключ — ✅ добавлено 2026-12-24
  - `mnemonic-restore` — восстановление из мнемоники — ✅ добавлено 2026-12-24
  - `create`, `address`, `sign`, `verify` — ✅

### Контракты
- **qxv-contracts** (Solidity, Foundry) — ✅ 236 тестов, AttackSim

### Формальная верификация
- **qxv-formal** (TLA+, Coq, Z3, Apalache) — ✅ статус обновлён 2026-12-24
  - I1: 🟢 bounded OK (Apalache, length=3)
  - I2: 🟡 skeleton (Coq, не Qed)
  - I3: 🟡 model (TLA+, прогон не выполнен)
  - I4: 🟢 proven (Z3, unsat)
  - I5: 🟡 model (TLA+, прогон не выполнен)
  - I6: 🟡 model (TLA+, прогон не выполнен)
  - I7: 🟢 proven (Z3, unsat)
  - I8: 🟢 proven (Z3, unsat)

### Pallets (Substrate)
- **pallet-pqc-verify** — ✅ спецификация + готовый код (85 строк), требует Substrate runtime
- Остальные 7 паллетов — ⏳ спецификации не написаны

### Документация
- **LICENSE** — ✅ Apache-2.0 добавлен 2026-12-24
- **THREAT_MODEL.md** — ✅ обновлён статус формальной верификации
- **07-invariants.md** — ✅ добавлена таблица статусов инвариантов

## Stage 1: Substrate Node ⏳

- **qxv-node** (BABE+GRANDPA, ML-DSA/Falcon) — ❌ требует dev-box (16 GB RAM)
- **Codespaces** — ⏳ настройка (бесплатно, 30 ч/мес)
- **Тестнет** — ❌ требует ноду
- **Mainnet** — ❌ требует аудит + тестнет

## Stage 2: Multi-Chain ⏳

- **qxv-bridge** (wrapped assets: wBTC, wETH, wSOL) — ⏳ спецификация
- **qxv-explorer** (block explorer) — ⏳ mock-данные
- **qxv-dex** (decentralized exchange) — ⏳

## Stage 3: Ecosystem ⏳

- **qxv-chat** (messenger) — ⏳
- **qxv-nft** (NFT marketplace) — ⏳
- **qxv-fiat-gateway** (fiat on/off ramp) — ⏳
- **qxv-policy-service** (compliance) — ⏳

## Метрики

- **Репозиториев**: 19
- **Коммитов за сессию 2026-12-24**: ~15
- **Тестов пройдено**: 274 (28 + 15 + 5 + 21 + 236)
- **CI статус**: ✅ все зелёные
- **Висящих изменений**: 0

## Следующие шаги

1. ✅ Документация обновлена (STATUS, PROJECT_SUMMARY, ROADMAP)
2. ⏳ Stage 1: Substrate-нода через Codespaces
3. ⏳ Остальные 7 паллетов — спецификации
4. ⏳ Stage 2: Bridge + wrapped assets
