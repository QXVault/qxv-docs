# 30. Дорожная карта (52 недели)

## 30.1. Обзор

| Фаза | Название | Срок |
|------|----------|------|
| 0 | Фундамент | 1-2 мес |
| 1 | Квантовая броня | 2-3 мес |
| 2 | Квантовая честность | 2 мес |
| 3 | Агрегация | 2 мес |
| 4 | Автономия | 2 мес |
| 4.5 | Атака-устойчивость | 2 мес |
| 5 | Формальная верификация | 2 мес |
| 6 | Testnet | 2 мес |
| 7 | Контракты | 2 мес |
| 8 | Финансовый слой | 3 мес |
| 9 | NFT | 2 мес |
| 10 | Кошелёк + Chat | 4 мес |
| 11 | Фиатный слой | 4 мес |
| 12 | Mainnet | 2 мес |

Итого: 52 недели (12 месяцев).

## 30.2. План по неделям

### Месяц 1-2: Фундамент

| Неделя | Задачи |
|--------|--------|
| 1 | setup-dev.sh, workspace, Cargo.toml |
| 2 | qxv-core: скелет, chain_spec, service.rs |
| 3 | pallet-pqc-verify: storage, extrinsics, тесты |
| 4 | pallet-commitments: storage, extrinsics, тесты |
| 5 | zkvm-pqc: схема, host, тесты |
| 6 | zkvm-commit-future: схема, host, Coq-лемма |
| 7 | qxv-formal: assumptions.md, I2 (Coq), CI |
| 8 | Интеграция: tx -> STARK -> блок |

### Месяц 3-4: Квантовая честность + агрегация

| Неделя | Задачи |
|--------|--------|
| 9 | pallet-qrng-consensus: commit/reveal/finalize |
| 10 | zkvm-qrng: схема, NTRU-VRF |
| 11 | qxv-qrng-oracle: Python, Qiskit Aer |
| 12 | zkvm-recursion |
| 13 | Бенчмарки: TPS, размер STARK |
| 14 | I3 (TLA+ + Z3), CI |
| 15 | Интеграция: 3 ноды, commit-reveal, seed |
| 16 | Оптимизация |

### Месяц 5-6: Автономия + атака-устойчивость

| Неделя | Задачи |
|--------|--------|
| 17 | pallet-policy: storage, extrinsics |
| 18 | zkvm-policy: схема, кворум |
| 19 | qxv-policy-service: axum, БД, кворум |
| 20 | I4 (Z3), CI |
| 21 | pallet-consensus-hardening: чекпоинты |
| 22 | zkvm-attack-detection |
| 23 | I6, I7, I8 (TLA+/Z3), CI |
| 24 | Attack-simulation: все 5 сценариев |

### Месяц 7-8: Формалка + testnet

| Неделя | Задачи |
|--------|--------|
| 25 | I1, I5 (TLA+), CI |
| 26 | Полный прогон I1-I8, отчёт |
| 27 | Testnet deploy (15 нод), мониторинг |
| 28 | Внешний аудит (смарт-контракты, zkVM) |
| 29 | Bug bounty (30 дней) |
| 30 | Фиксы по аудиту |
| 31 | Повторный аудит |
| 32 | Testnet стабилен |

### Месяц 9-10: Контракты + финансы

| Неделя | Задачи |
|--------|--------|
| 33 | QC20.sol, QC721.sol, wQXV.sol, Clin.sol |
| 34 | NameRegistry.sol, PolicyRegistry.sol, Commitments.sol |
| 35 | Foundry-тесты, slither |
| 36 | qxv-dex: orderbook, matching, AMM |
| 37 | qxv-p2p: escrow, reputation, arbitration |
| 38 | qxv-bridge: lock/mint, burn/release, STARK |
| 39 | Интеграция: DEX + P2P + bridge |
| 40 | Аудит контрактов |

### Месяц 11-12: NFT + кошелёк + фиат + mainnet

| Неделя | Задачи |
|--------|--------|
| 41 | qxv-nft: маркетплейс, аукционы |
| 42 | qxv-wallet (ПК): Tauri, node, RPC, mdns, relay, qr |
| 43 | Майнинг: GPU OpenCL/CUDA, dashboard |
| 44 | PoT: uptime.rs |
| 45 | Биометрия: TPM/Secure Enclave/StrongBox |
| 46 | qxv-wallet (мобайл): Flutter, smoldot, tx_queue |
| 47 | qxv-chat: WebSocket, E2E, монеты |
| 48 | Фиат: on-ramp (MoonPay/Transak) |
| 49 | Фиат: off-ramp + escrow |
| 50 | Фиат: NFC-карта (Wirex) |
| 51 | Фиат: fraud-модель + лимиты |
| 52 | Mainnet deploy, IDO, листинг |

## 30.3. Критерии успеха по этапам

| Этап | Критерий |
|------|----------|
| 0 | Документы готовы к аудиту, CI настроен |
| 1 | Цепь принимает PQC-tx без раздувания |
| 2 | Seed вычисляется внутри STARK |
| 3 | 1000 tx -> 1 STARK ~250 КБ, верификация < 50 мс |
| 4 | Агенты в безопасном коридоре |
| 4.5 | 51%, selfish mining, bribery — закрыты |
| 5 | Все 8 инвариантов доказаны |
| 6 | 15-20 валидаторов, аудит пройден |
| 7 | QC-20/721/wQXV, аудит пройден |
| 8 | Ликвидность, свапы, мосты работают |
| 9 | Провенанс на STARK верифицируется |
| 10 | @name, 30 сетей, мессенджер, майнинг |
| 11 | On-ramp, off-ramp, NFC работают |
| 12 | Mainnet запущен |

## 30.4. Стратегия запуска репозиториев

| Фаза | Мес | Репозитории |
|------|-----|-------------|
| 1 | 1-3 | qxv-docs, qxv-formal, qxv-zkvm |
| 2 | 3-6 | qxv-core, qxv-contracts, qxv-sdk |
| 3 | 6-9 | qxv-qrng-oracle, qxv-wallet (MVP ПК-нода) |
| 4 | 9-12 | qxv-dex, qxv-p2p, qxv-nft, qxv-policy-service |
| 4.5 | 12-14 | zkvm-attack-detection, I6-I8 |
| 5 | 14-16 | qxv-chat, qxv-bridge |
| 6 | 16-18 | qxv-exchange, qxv-explorer, qxv-infra |
| 7 | 18+ | qxv-fiat-gateway, mainnet |

## 30.5. Falcon-зависимые компоненты

Mainnet не запускается с Falcon как единственной подписью до финализации FIPS 206 (конец 2026 — начало 2027).

Если финализация задержится — Mainnet запускается с ML-DSA (production), Falcon — в тестовом/гибридном режиме.

---

## 📊 Статус реализации (2026-12-21)

Stage 0 (Foundation) закрыт для всех модулей, доступных на ноутбуке:

- ✅ **Contracts** — 9 контрактов, 225 тестов, AttackSim, DeployScript, CI (Foundry)
- ✅ **SDK** — TS (client + fiat), 14 тестов, CI
- ✅ **Rust services** — policy-service (7), fiat-gateway (14), chat (13), exchange (18), p2p (17), dex (21), bridge (16), CI 🟢
- ✅ **Python service** — qrng-oracle (7), CI 🟢
- ✅ **Formal** — assumptions A1–A5, TLA+ (I1/I5/I6), Coq (I2), Z3 (I4/I7/I8 — unsat), CI 🟢
- ✅ **Frontend** — explorer Stage 0 (7 pages + RPC mock + Vitest 7), nft Stage 0 (marketplace mock), CI 🟢
- ✅ **Infra** — Terraform (Hetzner 15 nodes), Helm charts (9), CI 🟢
- ✅ **Docs** — 35 sections + 10 specs + CONFIGURATION.md + STATUS.md

Осталось (требует ПК / Stage 1+):
- ⏳ qxv-core (Substrate: BABE+GRANDPA, 8 паллет) — сборка 20+ мин, 16+ GB RAM
- ⏳ qxv-zkvm (RISC Zero: 6 схем) — GPU желателен
- ⏳ qxv-wallet (Tauri desktop + Flutter mobile) — Rust/Flutter SDK
- ⏳ explorer Stage 2 — реальный RPC (нужен запущенный qxv-core)
- ⏳ Mainnet — deploy, audit, bug bounty
