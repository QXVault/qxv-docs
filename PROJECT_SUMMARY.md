# QXV — Project Summary

**Quantum X Vault** — квантовая ИИ-криптовалюта со своей сетью, контрактами, биржами, кошельком, мессенджером, NFT, фиатным слоем и формальной верификацией.

> Доказано математикой. Защищено физикой. Проверено формально.

## Что уже работает (Stage 0, 2026-12-21)

| Модуль | Что | Тесты | CI |
|--------|-----|-------|-----|
| `qxv-contracts` | 9 контрактов (QC20, QC721, wQXV, Clin, NameRegistry, Commitments, PolicyRegistry, P2PEscrow, OfframpEscrow) + DeployScript + AttackSim | **225** | Foundry |
| `qxv-sdk` | TypeScript SDK: QxvClient, crypto, biometric, fiat (NFC/onramp/offramp) | **14** | 🟢 |
| `qxv-policy-service` | Ed25519 3/5 quorum + dedup (I4) | **7** | 🟢 |
| `qxv-fiat-gateway` | NFC webhook, onramp, offramp | **14** | 🟢 |
| `qxv-chat` | Messages, money-in-chat, WebSocket | **13** | 🟢 |
| `qxv-exchange` | CEX: users, kyc, balances, orders, orderbook | **18** | 🟢 |
| `qxv-p2p` | Offers, trades, release/refund/dispute/resolve, reputation | **17** | 🟢 |
| `qxv-dex` | Orderbook commit-reveal, AMM pools, swaps | **21** | 🟢 |
| `qxv-bridge` | Lock/mint/burn/release, reserves invariant | **16** | 🟢 |
| `qxv-qrng-oracle` | FastAPI: health, entropy (placeholder), verify-vrf | **7** | 🟢 |
| `qxv-formal` | A1–A5, TLA+ (I1/I5/I6), Coq (I2), Z3: **I4, I7, I8 proven (unsat)** | 3 unsat | 🟢 |
| `qxv-explorer` | Next.js 16.5.3: 7 страниц + RPC mock + Vitest | **7** | 🟢 |
| `qxv-nft` | Next.js 16.5.3: marketplace mock | — | 🟢 |
| `qxv-infra` | Terraform (Hetzner 15 нод) + 9 Helm-чартов | — | 🟢 |

**Итого:** 19 репозиториев, **~360 тестов**, 3 доказанных инварианта Z3, 0 уязвимостей в npm-зависимостях.

## Пять столпов защиты

1. **Квантовая броня** — PQC (ML-DSA production, Falcon draft/гибрид) + zk-STARK
2. **Квантовая честность** — NTRU-VRF + commit-reveal (Qiskit Aer — reference, не энтропия)
3. **Квантовая автономия** — двухслойная политика ИИ-агентов (I4)
4. **Нераскрываемый секрет** — commit-to-future + Merkle + reveal_epoch (I2)
5. **Проверяемая защита + атака-устойчивость** — формальные инварианты I1–I8, L1–L3, GRANDPA + чекпоинты

## Что дальше (в разработке)

- `qxv-core` — Substrate-нода (BABE+GRANDPA, 8 паллет)
- `qxv-zkvm` — RISC Zero-схемы (6 схем)
- `qxv-wallet` — Tauri desktop + Flutter mobile
- `qxv-explorer` Stage 2 — реальный RPC
- Mainnet — deploy, audit, bug bounty

## Где смотреть

- [STATUS.md](STATUS.md) — полный снимок + ключевые решения + как продолжить
- [CONFIGURATION.md](CONFIGURATION.md) — env-переменные, mainnet-адреса, инфраструктура
- [docs/01-manifest.md](docs/01-manifest.md) — манифест и философия
- [docs/07-invariants.md](docs/07-invariants.md) — I1–I8
- [docs/08-assumptions.md](docs/08-assumptions.md) — A1–A5
- [docs/30-roadmap.md](docs/30-roadmap.md) — дорожная карта

## Контакты

- GitHub: https://github.com/QXVault
- Организация: QXVault · owner: `get-crypto`

