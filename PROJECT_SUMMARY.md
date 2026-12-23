# QXV Project Summary

## Что такое QXV

**Quantum X Vault (QXV)** — квантово-защищённая криптовалютная экосистема с мультимонетным кошельком на 30+ сетей.

### Ключевые фичи

- **Квантовая защита**: ML-DSA-65 (FIPS 204) + Ed25519 (hybrid signatures)
- **Мультимонетность**: BTC, ETH, SOL, TON, ADA, DOT + 25+ сетей
- **Идентичность**: @name система (вместо адресов)
- **Наследство**: капсулы времени, наследование кошельков
- **Майнинг**: Proof-of-Time в приложении
- **DEX/CEX/P2P**: децентрализованный обмен
- **NFT**: маркетплейс
- **Мессенджер**: встроенный чат
- **Фиат**: партнёры + NFC-оплата

### Архитектура
┌─────────────────────────────────────────┐
│ qxv-wallet (Tauri 2, HTML/JS/Rust) │
│ - Мнемоника (24 слова) │
│ - Ключ (64 hex) │
│ - Мультичейн (30+ сетей) │
└─────────────────────────────────────────┘
↓
┌─────────────────────────────────────────┐
│ qxv-core (Rust) │
│ - qxv-pqc (ML-DSA-65, Ed25519) │
│ - qxv-keystore (Argon2id + XChaCha20) │
│ - qxv-bip39 (mnemonic encoding) │
│ - qxv-cli (command-line) │
└─────────────────────────────────────────┘
↓
┌─────────────────────────────────────────┐
│ qxv-node (Substrate) │
│ - BABE+GRANDPA consensus │
│ - ML-DSA/Falcon signatures │
│ - 7 pallets (pqc-verify, qrng, etc.) │
└─────────────────────────────────────────┘
↓
┌─────────────────────────────────────────┐
│ qxv-bridge (wrapped assets) │
│ - wBTC, wETH, wSOL, wTON, etc. │
│ - STARK proof-of-reserves │
│ - Мультисиг 3/5 │
└─────────────────────────────────────────┘

## Статус

**Stage 0**: Core Infrastructure ✅ (декабрь 2026)
**Stage 1**: Substrate Node ⏳ (январь-февраль 2027)
**Stage 2**: Multi-Chain ⏳ (март-апрель 2027)
**Stage 3**: Ecosystem ⏳ (май-июнь 2027)

## Команда

- **Разработчик**: get-crypto (1 человек + ИИ-ассистент)
- **Организация**: QXVault (GitHub)
- **Репозиториев**: 19

## Лицензия

Apache-2.0 (с декабря 2026)

## Ссылки

- GitHub: https://github.com/QXVault
- Документация: https://github.com/QXVault/qxv-docs
- STATUS: https://github.com/QXVault/qxv-docs/blob/main/STATUS.md
