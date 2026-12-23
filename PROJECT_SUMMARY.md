# QXV — Project Summary

Quantum X Vault — квантовая ИИ-криптовалюта со своей сетью, контрактами, биржами, кошельком, мессенджером, NFT, фиатным слоем и формальной верификацией.

**Доказано математикой. Защищено физикой. Проверено формально.**

## Что уже работает (Stage 0–1, 2026-12-24)

| Модуль | Что | Тесты | CI |
| --- | --- | --- | --- |
| **qxv-pqc** | ML-DSA-65 (FIPS 204) + Ed25519 hybrid, domain-separated tx payloads | 18 | 🟢 |
| **qxv-keystore** | Argon2id (64 MiB) + XChaCha20Poly1305, AAD-bound KDF | 10 | 🟢 |
| **qxv-cli** | create / address / sign / verify — self-verifiable envelopes | 6 | 🟢 |
| **qxv-wallet** | Tauri 2, multi-account, seed export/import, 21 tabs, L3 confirm | 6 Rust + UI | 🟢 |
| **qxv-contracts** | 9 contracts + DeployScript + AttackSim + Fuzz | 236 | Foundry 🟢 |
| **qxv-sdk** | TypeScript SDK: QxvClient, crypto, biometric, fiat | 14 | 🟢 |
| **qxv-policy-service** | Ed25519 3/5 quorum + dedup (I4) | 7 | 🟢 |
| **qxv-fiat-gateway** | NFC webhook, onramp, offramp | 14 | 🟢 |
| **qxv-chat** | Messages, money-in-chat, WebSocket | 13 | 🟢 |
| **qxv-exchange** | CEX: users, kyc, balances, orders, orderbook | 18 | 🟢 |
| **qxv-p2p** | Offers, trades, release/refund/dispute/resolve, reputation | 17 | 🟢 |
| **qxv-dex** | Orderbook commit-reveal, AMM pools, swaps | 21 | 🟢 |
| **qxv-bridge** | Lock/mint/burn/release, reserves invariant | 16 | 🟢 |
| **qxv-qrng-oracle** | FastAPI: health, entropy (placeholder), verify-vrf | 7 | 🟢 |
| **qxv-formal** | A1–A5; TLA+ (I1 bounded length=3; I5/I6 models); Coq (I2 skeleton); Z3 (I4/I7/I8 proven) | 3 unsat + 1 bounded | 🟢 |
| **qxv-explorer** | Next.js 16.5.3: 7 pages + RPC mock + Vitest | 7 | 🟢 |
| **qxv-nft** | Next.js 16.5.3: marketplace mock | — | 🟢 |
| **qxv-infra** | Terraform (Hetzner 15 nodes) + 9 Helm charts | — | 🟢 |

**Итого:** 19 репозиториев, ~380 тестов, 3 proven (Z3) + 1 bounded (Apalache), 0 уязвимостей в npm-зависимостях.

## Пять столпов защиты

1. **Квантовая броня** — PQC (ML-DSA production, Falcon draft/гибрид) + zk-STARK
2. **Квантовая честность** — NTRU-VRF + commit-reveal (Qiskit Aer — reference, не энтропия)
3. **Квантовая автономия** — двухслойная политика ИИ-агентов (I4)
4. **Нераскрываемый секрет** — commit-to-future + Merkle + reveal_epoch (I2)
5. **Проверяемая защита + атака-устойчивость** — формальные инварианты I1–I8, L1–L3, GRANDPA + чекпоинты

## Что в разработке (Stage 1)

- `qxv-core` — Substrate-нода (BABE+GRANDPA, 8 паллет) — **требует dev-box (16 GB RAM)**
- `qxv-zkvm` — RISC Zero-схемы (6 схем)
- `qxv-explorer` Stage 2 — реальный RPC (нужен запущенный qxv-core)
- Mainnet — deploy, audit, bug bounty

## Честный статус блокчейна

**Крипто-ядро сильное:** ML-DSA-65 + Ed25519 гибрид, Argon2id + XChaCha20, формальная верификация (3 инварианта Z3 доказаны).

**Сети пока нет:** Substrate-нода не собрана, консенсус не запущен, валидаторов нет. Это Stage 1 — требует облачного dev-box (Hetzner cpx41: 4 vCPU, 16 GB RAM, ~€25/мес) или GitHub Codespaces (бесплатно, 30 ч/мес).

**План Stage 1 (2-3 месяца):**
1. Собрать Substrate-ноду в облаке
2. Написать pallet `pqc-verify` (интеграция qxv-pqc в Substrate)
3. Написать pallet `qrng-consensus` (NTRU-VRF + commit-reveal)
4. Запустить 3-5 валидаторов (тестнет)
5. Публичный тестнет с faucet + explorer + кошелёк подключается к RPC
6. Внешний аудит (Trail of Bits / Certik)
7. Bug bounty (30 дней)
8. Mainnet после стабилизации

## Где смотреть

- [STATUS.md](STATUS.md) — полный снимок + ключевые решения + как продолжить
- [CONFIGURATION.md](CONFIGURATION.md) — env-переменные, mainnet-адреса, инфраструктура
- [docs/01-manifest.md](docs/01-manifest.md) — манифест и философия
- [docs/07-invariants.md](docs/07-invariants.md) — I1–I8
- [docs/08-assumptions.md](docs/08-assumptions.md) — A1–A5
- [docs/30-roadmap.md](docs/30-roadmap.md) — дорожная карта

## Контакты

GitHub: https://github.com/QXVault  
Организация: QXVault · owner: `get-crypto`
