> **Важно (2026-12-21):** этот чеклист описывает целевое состояние **Stage 1+** (Substrate-паллеты, RISC Zero-схемы, полноценный RPC, mainnet). На ноутбуке без ПК эти пункты не проверить. Текущее состояние Stage 0 — см. [STATUS.md](../STATUS.md).
# 35. Чеклист готовности

## Этап 0 (Фундамент)

- [ ] setup-dev.sh работает на macOS / Linux / Windows
- [ ] cargo test --workspace проходит
- [ ] assumptions.md (A1-A5) написан
- [ ] CI (ci.yml, formal.yml) настроен

## Этап 1 (Квантовая броня)

- [ ] pallet-pqc-verify принимает PQC / Classic / Hybrid
- [ ] zkvm-pqc генерирует STARK < 1 сек
- [ ] zkvm-commit-future проходит T1-T6
- [ ] Coq-лемма commit_future_sound компилируется
- [ ] Integration-тест tx_flow.rs проходит

## Этап 2 (Квантовая честность)

- [ ] pallet-qrng-consensus принимает commit / reveal
- [ ] zkvm-qrng генерирует seed из 3+ валидаторов
- [ ] qxv-qrng-oracle отвечает на /entropy
- [ ] I3 (TLA+ + Z3) проходит в CI

## Этап 3 (Агрегация)

- [ ] zkvm-recursion генерирует STARK ~250 КБ
- [ ] Верификация < 50 мс
- [ ] 1000 tx -> 1 STARK

## Этап 4 (Автономия)

- [ ] pallet-policy принимает policy_hash + кворум
- [ ] zkvm-policy проверяет H(policy) + кворум + лимиты
- [ ] qxv-policy-service отвечает на /verify
- [ ] I4 (Z3) проходит в CI

## Этап 4.5 (Атака-устойчивость)

- [ ] pallet-consensus-hardening ограничивает reorg <= 6
- [ ] zkvm-attack-detection детектит концентрацию > 45%
- [ ] I6, I7, I8 проходят в CI
- [ ] Attack-simulation: все 6 сценариев reject

## Этап 5 (Формалка)

- [ ] I1, I5 (TLA+) проходят
- [ ] Все I1-I8 в CI (nightly)
- [ ] Отчёт формальной верификации

## Этап 6 (Testnet)

- [ ] 15 нод запущены
- [ ] Grafana мониторит
- [ ] Внешний аудит пройден
- [ ] Bug bounty 30 дней без critical

## Этап 7 (Контракты)

- [ ] QC20, QC721, wQXV, Clin, NameRegistry, PolicyRegistry, Commitments
- [ ] Foundry-тесты 100%
- [ ] Slither без high-severity
- [ ] Аудит контрактов

## Этап 8 (Финансы)

- [ ] DEX: orderbook + AMM + MEV
- [ ] P2P: escrow + reputation + arbitration
- [ ] Bridge: lock/mint + burn/release + STARK
- [ ] Интеграция DEX + P2P + bridge

## Этап 9 (NFT)

- [ ] Маркетплейс + аукционы
- [ ] Провенанс на STARK верифицируется

## Этап 10 (Кошелёк + Chat)

- [ ] ПК: Tauri + встроенная нода + mdns + relay + qr
- [ ] Майнинг: GPU OpenCL/CUDA + dashboard
- [ ] PoT: uptime.rs
- [ ] Биометрия: TPM / Secure Enclave / StrongBox
- [ ] Мобайл: Flutter + smoldot light client + tx_queue
- [ ] Чат: WebSocket + E2E + монеты

## Этап 11 (Фиат)

- [ ] On-ramp через MoonPay работает
- [ ] On-ramp через Transak работает
- [ ] Off-ramp через MoonPay работает
- [ ] Escrow-контракт задеплоен и аудирован
- [ ] NFC-карта выпущена через Wirex
- [ ] Apple Pay / Google Pay токенизация работает
- [ ] Android HCE работает
- [ ] Fraud-модель обучена и валидирована
- [ ] Лимиты (L1/L2/L3) настроены
- [ ] Chainalysis KYT интегрирован
- [ ] Sumsub KYC L1-L3 работает
- [ ] Курсовой оракул (Chainlink/Pyth) работает
- [ ] Резерв 5% на chargeback создан

## Этап 12 (Mainnet)

- [ ] 50-100 нод
- [ ] IDO
- [ ] Листинг на DEX
- [ ] Мониторинг 24/7
- [ ] Инцидент-респонс план

