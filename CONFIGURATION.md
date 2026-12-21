# QXV — Configuration & Mainnet Addresses

Все адреса, ключи и секреты — **только через env-переменные**. Никогда в коде.

## Mainnet deploy — env-переменные

Передаются в `qxv-contracts/script/Deploy.s.sol:DeployScript`:

| Env | Что | Кто владеет | Формат |
|-----|-----|-------------|--------|
| `ADMIN` | admin всех 6 admin-контрактов | Multisig (Safe 3/5) или HSM | `0x...` |
| `BRIDGE` | управление wQXV (mint/release) | Multisig (Safe 3/5) или HSM | `0x...` |
| `FEE_TREASURY` | комиссии: P2P 0.5%, NFC 0.3%, on/off-ramp 0.5% | Multisig или отдельный счёт | `0x...` |
| `INITIAL_SUPPLY` | начальная эмиссия (1 трлн) | — | u128 |

## Адреса контрактов (заполняются после деплоя)

После `forge script Deploy.s.sol --broadcast` записываются в `qxv-docs/ADDRESSES.md` (создаётся после деплоя):

| Контракт | Адрес |
|----------|-------|
| `QC20` | `TBD` |
| `QC721` | `TBD` |
| `wQXV` | `TBD` |
| `NameRegistry` | `TBD` |
| `Commitments` | `TBD` |
| `PolicyRegistry` | `TBD` |
| `P2PEscrow` | `TBD` |
| `OfframpEscrow` | `TBD` |

## Env-переменные сервисов

### qxv-core
- `BIND_ADDR` — default `0.0.0.0:9944`
- `PQC_PRECOMPILE_ADDR` — `0x0A`
- `ESCROW_WHITELIST` — список адресов эскроу

### qxv-policy-service
- `BIND_ADDR` — default `0.0.0.0:8080`
- `POLICY_REGISTRY_ADDRESS` — адрес `PolicyRegistry.sol`
- `QUORUM_SIZE` — default `5`
- `MIN_THRESHOLD` — default `3`

### qxv-fiat-gateway
- `BIND_ADDR` — default `0.0.0.0:8083`
- `PARTNER_SECRETS` — HMAC-секреты партнёров (Vault)
- `CHAINLINK_QXV_USD` — адрес оракула
- `OFFRAMP_ESCROW_ADDRESS` — адрес `OfframpEscrow.sol`
- `FEE_TREASURY` — куда идут комиссии

### qxv-chat
- `BIND_ADDR` — default `0.0.0.0:8082`
- `CHAINALYSIS_API_KEY` — скрининг
- `ML_KEM_PRIVATE_KEY` — E2E (Stage 2)

### qxv-exchange
- `BIND_ADDR` — default `0.0.0.0:8084`
- `SUMSUB_APP_TOKEN`, `SUMSUB_SECRET_KEY` — KYC
- `MOONPAY_API_KEY`, `TRANSAK_API_KEY` — фиат
- `POSTGRES_URL` — БД (Stage 2)

### qxv-p2p
- `BIND_ADDR` — default `0.0.0.0:8085`
- `P2P_ESCROW_ADDRESS` — адрес `P2PEscrow.sol`
- `QRNG_ORACLE_URL` — `http://localhost:8081` (Stage 2)
- `ARBITER_POOL` — пул арбитров (Stage 2)

### qxv-dex
- `BIND_ADDR` — default `0.0.0.0:8086`
- `QC20_ADDRESS` — адрес `QC20.sol`
- `QRNG_ORACLE_URL` — маршрутизация (Stage 2)

### qxv-bridge
- `BIND_ADDR` — default `0.0.0.0:8087`
- `WQXV_ADDRESS` — адрес `wQXV.sol`
- `RELAYERS` — мультисиг relayer-ов (3 из 5)
- `STARK_VERIFIER` — zkVM verifier (Stage 2)

### qxv-qrng-oracle
- `BIND_ADDR` — default `0.0.0.0:8081`
- `QISKIT_ENABLED` — `true/false`
- `HW_QRNG_URL` — адаптер к аппаратному QRNG (Stage 3)

## Ключи и секреты — правила

1. **Никогда в коде.** Ни в `src/`, ни в тестах, ни в README.
2. **Только в Vault** (prod) или **GitHub Secrets** (CI).
3. **Pre-commit hook** в `qxv-contracts` блокирует `PRIVATE KEY`, `mnemonic`, `seed phrase`.
4. **`.gitignore`** во всех репо: `*.pem`, `*.key`, `*.keystore`, `.env*`, `wallet.json`, `credentials.json`.
5. **Ротация:** каждые 90 дней для API-ключей партнёров; при инциденте — немедленно.
6. **Multisig для критичных:** `ADMIN`, `BRIDGE`, `FEE_TREASURY` — Safe 3/5 (или HSM). Не один EOA.

## Карта / счёт — где хранятся?

- **On-ramp:** карту вводит пользователь **на стороне партнёра** (MoonPay/Transak/Ramp). QXV не видит PAN.
- **Off-ramp:** `destination_token` (токен карты/счёта) приходит в запросе, передаётся партнёру. В БД (PostgreSQL, Stage 2) — только токен.
- **Основатель:** `FEE_TREASURY` (крипто-комиссии) — env при деплое. Партнёрский merchant-аккаунт (фиат) — в личном кабинете партнёра, не в коде.

## Регуляторка — РФ

- `ФЗ-282` (01.09.2026): обращение — только через операторов из реестра ЦБ.
- РФ-рынок — **отдельный трек** (см. `docs/31-risks.md`). До лицензии ЦБ — не обслуживаем резидентов РФ в фиатных операциях.
- Основные юрисдикции: ОАЭ, Швейцария, Казахстан.

## Ссылки

- Master document: [qxv-docs/docs/architecture.md](architecture.md)
- Risks (ФЗ-282): [qxv-docs/docs/31-risks.md](31-risks.md)
- Fiat: [qxv-docs/docs/26-fiat.md](26-fiat.md)
- Formal: [qxv-formal](https://github.com/QXVault/qxv-formal)

---

## Инфраструктура (Terraform + Helm)

### Terraform (Hetzner Cloud)

`qxv-infra/terraform` — 15 нод (`cpx41`: 4 vCPU, 16 GB RAM, 500 GB SSD), locations `fsn1` / `nbg1` / `hel1`. Firewall: 22 (SSH), 30333 (P2P), 9944 (RPC), 8080–8087 (сервисы), 9090 (metrics).

**Зеркало для РФ:** HashiCorp registry заблокирован с российских IP. Используем `terraform.rc` с зеркалом `https://terraform-mirror.yandexcloud.net/` (путь: `%APPDATA%\terraform.rc` на Windows / `~/.terraformrc` на Unix).

### Helm charts (9)

| Chart | Type | Port | Реплики |
|-------|------|------|---------|
| `qxv-node` | StatefulSet, PVC 500Gi | 30333, 9944 | 15 |
| `qxv-policy-service` | Deployment | 8080 | 2 |
| `qxv-qrng-oracle` | Deployment | 8081 | 2 |
| `qxv-chat` | Deployment | 8082 | 2 |
| `qxv-fiat-gateway` | Deployment | 8083 | 2 |
| `qxv-exchange` | Deployment | 8084 | 2 |
| `qxv-p2p` | Deployment | 8085 | 2 |
| `qxv-dex` | Deployment | 8086 | 2 |
| `qxv-bridge` | Deployment | 8087 | 2 |

**Install:** `helm install <release> qxv-infra/helm/<chart> -f values.yaml`

**CI:** `terraform fmt -check`, `terraform validate`, `helm lint` для всех чартов — в `.github/workflows/ci.yml` репозитория `qxv-infra`.

### Переменные для деплоя (env)

- `HCLOUD_TOKEN` — Hetzner API token (Vault)
- `SSH_PUBLIC_KEY` — SSH-ключ деплоера
- `ADMIN`, `BRIDGE`, `FEE_TREASURY`, `INITIAL_SUPPLY` — для `DeployScript` (см. выше)
