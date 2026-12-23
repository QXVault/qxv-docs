# QXV Roadmap

## Stage 0: Core Infrastructure ✅ (декабрь 2026)

### Выполнено
- [x] Крипто-ядро (qxv-pqc, qxv-keystore)
- [x] Кошелёк (qxv-wallet, Tauri 2)
- [x] CLI (qxv-cli)
- [x] BIP39 мнемоника (qxv-bip39)
- [x] Контракты (qxv-contracts, 236 тестов)
- [x] Формальная верификация (qxv-formal, Z3/Apalache/Coq/TLA+)
- [x] Pallet-спецификация (pallet-pqc-verify)
- [x] Документация (STATUS, PROJECT_SUMMARY, THREAT_MODEL)
- [x] LICENSE (Apache-2.0)

### Метрики
- Тестов: 274
- Репозиториев: 19
- Коммитов: ~200

## Stage 1: Substrate Node ⏳ (январь-февраль 2027)

### Задачи
- [ ] Настроить Codespaces (бесплатно, 30 ч/мес)
- [ ] Собрать qxv-node (BABE+GRANDPA, ML-DSA/Falcon)
- [ ] Интегрировать 8 pallets:
  - [x] pallet-pqc-verify (готов)
  - [ ] pallet-qrng-consensus
  - [ ] pallet-policy
  - [ ] pallet-name-registry
  - [ ] pallet-commitments
  - [ ] pallet-uptime-challenge
  - [ ] pallet-consensus-hardening
  - [ ] pallet-fiat-bridge
- [ ] Запустить тестнет (3-5 валидаторов)
- [ ] Написать integration tests

### Критерии готовности
- Node компилируется в облаке (16 GB RAM)
- 8 pallets интегрированы в runtime
- Тестнет работает 7 дней без сбоев
- Integration tests: 50+ тестов

## Stage 2: Multi-Chain ⏳ (март-апрель 2027)

### Задачи
- [ ] qxv-bridge (wrapped assets: wBTC, wETH, wSOL, wTON, wADA, wDOT)
- [ ] STARK proof-of-reserves
- [ ] Мультисиг 3/5 на bridge
- [ ] qxv-explorer (block explorer)
- [ ] qxv-dex (decentralized exchange)
- [ ] Поддержка 30+ сетей в кошельке

### Критерии готовности
- Bridge контракт развёрнут
- 6 wrapped assets ликвидны
- Explorer показывает блоки/транзакции
- DEX: 10+ торговых пар

## Stage 3: Ecosystem ⏳ (май-июнь 2027)

### Задачи
- [ ] qxv-chat (messenger)
- [ ] qxv-nft (NFT marketplace)
- [ ] qxv-fiat-gateway (fiat on/off ramp)
- [ ] qxv-policy-service (compliance)
- [ ] qxv-qrng-oracle (квантовая энтропия)
- [ ] Мобильные приложения (iOS/Android через Tauri 2)

### Критерии готовности
- Chat: 1000 пользователей в тестнете
- NFT: 100+ коллекций
- Fiat: 3 партнёра (EU, US, Asia)
- Mobile: APK + IPA собраны

## Stage 4: Mainnet ⏳ (июль-август 2027)

### Задачи
- [ ] Аудит (Trail of Bits / OpenZeppelin)
- [ ] Bug bounty ($50k pool)
- [ ] Mainnet launch
- [ ] Маркетинг (Twitter, Telegram, Reddit)
- [ ] Листинг на CEX (Binance, Coinbase)

### Критерии готовности
- Аудит: 0 critical, 0 high
- Bug bounty: 3 месяца без критических багов
- Mainnet: 1000 валидаторов
- Листинг: 3+ CEX

## Долгосрочные цели (2028+)

- **100+ сетей** в кошельке
- **1M пользователей**
- **$1B TVL** (total value locked)
- **Обогнать Bitcoin** по капитализации (амбициозно)

## Риски

| Риск | Вероятность | Митигация |
|---|---|---|
| Баг в крипто-ядре | Низкая | Формальная верификация + аудит |
| Компрометация bridge | Низкая | Мультисиг 3/5 + STARK proofs |
| Регуляторные ограничения | Средняя | Compliance (policy-service) |
| Конкуренция (Bitcoin, Ethereum) | Высокая | Уникальные фичи (квантовая защита, мультимонетность) |

## Обновления

- **2026-12-24**: Stage 0 завершён, обновлена документация
- **2026-12-23**: BIP39 мнемоника добавлена
- **2026-12-22**: Pallet-спецификация написана
