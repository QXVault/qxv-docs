# QXV — MEMORY (для нового чата)

> Этот файл — «внешний мозг» ИИ-ассистента. Скинь его в новый чат словами:
> «Продолжаем QXV. Прочитай MEMORY.md. Дальше — [что делаем]».

## 1. Что такое QXV

**QXV — Quantum X Vault** — квантовая ИИ-криптовалюта: своя сеть, контракты, биржи (DEX/CEX/P2P), кошелёк, мессенджер, NFT, фиат (NFC/карты/on-off-ramp), формальная верификация.
Слоган: «Доказано математикой. Защищено физикой. Проверено формально».
GitHub org: `QXVault` · owner: `get-crypto` · 19 репозиториев.

## 2. Дерево проекта (C:\Users\<user>\QXVault\)

~~~
QXVault/
├── .github/            # профиль организации (profile/README.md)
├── qxv-core/           # Substrate-нода (В РАЗРАБОТКЕ)
├── qxv-zkvm/           # RISC Zero-схемы (В РАЗРАБОТКЕ)
├── qxv-contracts/      # 9 контрактов + 225 тестов + AttackSim + Deploy + Foundry CI
├── qxv-sdk/            # TS SDK (client + fiat) + 14 тестов + Node CI
├── qxv-qrng-oracle/    # FastAPI + 7 тестов + Python CI
├── qxv-policy-service/ # Rust axum + 7 тестов + Rust CI
├── qxv-fiat-gateway/   # Rust axum + 14 тестов + Rust CI
├── qxv-chat/           # Rust axum + WS + 13 тестов + Rust CI
├── qxv-exchange/       # Rust axum CEX + 18 тестов + Rust CI
├── qxv-p2p/            # Rust axum + 17 тестов + Rust CI
├── qxv-dex/            # Rust axum (orderbook+AMM+MEV) + 21 тест + Rust CI
├── qxv-bridge/         # Rust axum (lock/mint/burn/release) + 16 тестов + Rust CI
├── qxv-wallet/         # Tauri/Flutter (В РАЗРАБОТКЕ)
├── qxv-nft/            # Next.js 16.5.3 marketplace mock + CI
├── qxv-explorer/       # Next.js 16.5.3 + 7 страниц + RPC mock + Vitest 7 + CI
├── qxv-infra/          # Terraform (Hetzner 15 нод) + 9 Helm + CI
├── qxv-docs/           # 35 разделов + 10 specs + STATUS + PROJECT_SUMMARY + CONFIGURATION + MEMORY
└── qxv-formal/         # TLA+ (I1/I5/I6) + Coq (I2) + Z3 (I4/I7/I8 proven) + CI
~~~

## 3. Что сделано (Stage 0, декабрь 2026)

**~360 тестов, 3 доказанных инварианта Z3 (unsat), все CI зелёные, 0 vulns npm.**

### Контракты (qxv-contracts, 225 тестов, Foundry CI)
- QC20 (PQC + escrowWhitelist), QC721 (STARK provenance, royalty, CEI reentrancy-safe)
- wQXV (lock/mint/burn/release, reserves), Clin (mandatory audit hash)
- NameRegistry (@name+phone+Merkle), Commitments (I2: single reveal+reveal_epoch)
- PolicyRegistry (I4: policy_hash+threshold+5 services), P2PEscrow (39 тестов), OfframpEscrow (27)
- DeployScript (deployCode cheatcode — под EIP-170), AttackSim (22 атаки)
- Security: .gitignore + pre-commit hook (блокирует PRIVATE KEY/mnemonic/seed phrase)

### Rust-сервисы (все с CI 🟢)
policy-service (Ed25519 3/5 + dedup), fiat-gateway (NFC/onramp/offramp), chat (messages+money+WS), exchange (users/kyc/orders/orderbook), p2p (offers/trades/dispute), dex (commit-reveal/AMM), bridge (lock/mint/burn/release)

### Python: qxv-qrng-oracle (FastAPI, /entropy placeholder, /verify-vrf 501)

### SDK: qxv-sdk (TS, QxvClient, crypto/biometric interfaces, fiat: NfcPayment/Onramp/Offramp)

### Frontend: explorer (7 страниц: /, /blocks, /blocks/[number], /formal, /tx/[hash], /name/[name], /nft/[id] + src/lib/rpc.ts mock + Vitest 7), nft (marketplace mock)

### Formal: assumptions.md (A1–A5), TLA+ I1/I5/I6, Coq I2, Z3 I4/I7/I8 — unsat

### Infra: Terraform Hetzner (15 нод cpx41, firewall, mirror yandexcloud для РФ) + 9 Helm-чартов (node — StatefulSet+PVC, 8 stateless — Deployment)

## 4. Ключевые решения (не потерять!)

- **Qiskit Aer** — reference model ONLY, НЕ источник энтропии. MVP: NTRU-VRF + commit-reveal.
- **Falcon (FIPS 206)** — draft; ML-DSA (FIPS 204) — production. Mainnet gate на FIPS 206.
- **Commit-to-future**: C = H(pubkey || policy_hash || expiry || nonce). Single reveal ДО проверки подписи.
- **@мама** — метка в адресной книге, НЕ глобальный реестр.
- **Голос = ввод, не авторизация**. L2 (биометрия/TPM/Secure Enclave) + L3 (экран) всегда.
- **Dedup в policy-service**: each pubkey ≤ 1 valid sig (закрывает threshold bypass).
- **deployCode** в DeployScript (под EIP-170 24 КБ).
- **CEI pattern** в QC721.transfer (state before external calls).
- **IERC20** вынесен в src/interfaces/IERC20.sol (устранил дубликат).
- **QC20.escrowTransfer** — только для whitelisted (escrow/bridge), без PQC sig.
- **Partner networks**: MoonPay, Transak, Ramp, Wirex, Solaris, Marqeta, Railsr, Sumsub, Chainalysis, Chainlink/Pyth.
- **RU**: ФЗ-282 (01.09.2026), не обслуживаем резидентов РФ в фиате до лицензии ЦБ; РФ — отдельный трек.
- **Global git user** — `kikini-bot` (НЕ ТРОГАТЬ). Локально в каждом QXV-репо: `get-crypto` / `240684834+get-crypto@users.noreply.github.com`.
- **Pre-commit hook** в qxv-contracts — блокирует PRIVATE KEY/mnemonic/seed phrase (README переформулировали: `private-key markers`, `seed-word`).
- **npm**: `registry.npmmirror.com` (быстро в РФ, НО не поддерживает audit API) → для audit `registry.npmjs.org`.
- **Next.js 16.5.3** + overrides `postcss 8.5.28`, `sharp 0.35.5` — 0 vulns. Next 15.1.0 уязвим (CVE-2025-66478).
- **create-next-app** падает с ECONNRESET → создавать package.json/tsconfig/next.config вручную.
- **Terraform mirror** для РФ: `%APPDATA%\terraform.rc` с url `https://terraform-mirror.yandexcloud.net/`.
- **Helm через choco**: `choco install kubernetes-helm -y`.
- **Z3 через choco**: `choco install z3 -y`.
- **Terraform через choco** НЕ работает (404) → ручная установка zip + `C:\terraform\terraform.exe` + PATH.

## 5. Правила работы в терминале (PowerShell + Git + npm)

- **One-shot скрипты** через `@' ... '@ | Out-File -FilePath "..." -Encoding utf8` (литеральный here-string, без интерполяции `$`). Закрывающий `'@` ОБЯЗАН быть в начале строки (без пробелов).
- **Пути с `[hash]`/`[name]`/`[id]`** — PowerShell считает `[...]` wildcard. Использовать `Set-Content -LiteralPath "..."` и `New-Item -ItemType Directory -Force -Path "src\app\tx" | Out-Null; New-Item -ItemType Directory -Force -Path "src\app\tx\[hash]" | Out-Null`.
- **НЕ использовать `` `r`n `` в `-replace`** — PowerShell подставит буквально. Вместо этого — перезаписать файл целиком через here-string.
- **НЕ использовать `-replace` с конкатенацией через `+`** — PowerShell ругается «only with two elements». Использовать `.Replace("old", "new")` или перезаписать файл.
- **git commit** — только `-m "одна строка"`, без многострочных here-string (не работает в PowerShell).
- **npm install** с зеркалом: `npm install --fetch-retries=5 --prefer-offline` (после `npm config set registry https://registry.npmmirror.com`).
- **npm audit** — переключить на official: `npm config set registry https://registry.npmjs.org` → `npm audit --audit-level=high` → вернуть зеркало.
- **Rust**: `cargo init --name <name> --vcs none` (не перезаписывает .git). Потом `Cargo.toml` через `@' ... '@ | Out-File`.
- **Rust-сервис паттерн**: `src/lib.rs` (app() + handlers + Arc<Mutex<State>>, `#[derive(Clone, Default)]`) + `src/main.rs` (TcpListener) + `tests/api.rs` (tower::ServiceExt::oneshot + http_body_util::BodyExt).
- **CI для Rust**: `.github/workflows/ci.yml` с `cargo fmt --check` + `cargo clippy --all-targets -- -D warnings` + `cargo test --all-targets`. **Форматировать `cargo fmt --all` ЛОКАЛЬНО перед push** — иначе первый CI-ран упадёт на fmt.
- **CI с gate** (для пустых репо): проверка `if [ -f Cargo.toml ]` → skip. Аналогично `package.json` для Node.
- **Git push** первый раз: `git push -u origin main`.
- **npm test / npm run build** — проверять локально перед push.
- **Bash-скрипты (для pre-commit hook)** — писать через `[System.IO.File]::WriteAllText($path, $content, [System.Text.Encoding]::ASCII)` с `-replace "`r`n", "`n"` — LF-концы обязательны (не CRLF).

## 6. Замеченные ошибки (грабли)

1. **PowerShell `-replace` с `` `r`n ``** — подставляет буквально. Решение: перезаписать файл here-string.
2. **PowerShell `-replace` с `+`** — ошибка. Решение: `.Replace()`.
3. **Path с `[hash]` в Out-File** — wildcard error. Решение: `-LiteralPath`.
4. **Rust: `&str + String`** — error E0369. Решение: `format!("0x{}", "aa".repeat(32))`.
5. **Rust: AppState не Clone** — axum требует. Решение: `#[derive(Clone, Default)]`.
6. **Rust: dead_code warning** → CI с `-D warnings` падает. Решение: `#[allow(dead_code)]` на struct.
7. **Rust clippy: needless_borrows** (`.uri(&format!(...))`) — убрать `&`.
8. **npm EOVERRIDE** — пакет в dependencies и overrides с разными версиями. Решение: только в overrides.
9. **npm ECONNRESET** — сеть РФ. Решение: зеркало npmmirror + retries.
10. **npm EPERM на node_modules** — Windows держит. Решение: `taskkill /F /IM node.exe` + `Remove-Item -Recurse -Force node_modules`.
11. **npm audit через npmmirror** — NOT_IMPLEMENTED. Решение: переключить на npmjs.org.
12. **create-next-app ECONNRESET** — не скачивает шаблон. Решение: package.json/tsconfig вручную.
13. **Next.js 15.1.0 — CVE-2025-66478** → 16.5.3.
14. **Terraform choco 404** → ручная установка zip → `C:\terraform\terraform.exe` + `[Environment]::SetEnvironmentVariable("Path", ..., "Machine")` → перезапуск терминала.
15. **terraform.rc mirror для РФ** (HashiCorp registry blocked): `%APPDATA%\terraform.rc`.
16. **Pre-commit hook false-positive** на README с `PRIVATE KEY` → переформулировать (`private-key markers`, `seed-word`).
17. **Pre-commit hook grep option error** `-----BEGIN` → паттерн начинается с дефисов, `grep -E --` или поставить паттерн не в начале. Решение: `PATTERN='BEGIN [A-Z ]*PRIVATE KEY|PRIVATE KEY|mnemonic|seed phrase'` без начальных дефисов (в начале строки — тоже ок, но с `-E` и `--`).
18. **Pre-commit hook subshell** — `exit 1` внутри pipe не останавливает. Решение: `while ... done <<EOF $STAGED EOF` (без pipe).
19. **Terraform lock для linux** — с РФ IP недоступен registry → не паниковать, CI на GitHub сам поставит.
20. **Node 20 deprecation warning** в GitHub Actions — игнорировать (предупреждение, не ошибка).
21. **Next.js `ƒ` в Route list** — dynamic (server-rendered on demand), это правильно для `[hash]/[name]/[id]`. `○` — static.
22. **Chat рендер ```** внутри here-string ломался — использовать `~~~` в MD (в этом файле — так и сделано).

## 7. Как продолжить

### Начать новую сессию
> «Продолжаем QXV. Читай qxv-docs/MEMORY.md. Дальше — [qxv-core / qxv-wallet / explorer Stage 2 / Helm для оставшихся / audit / что-то ещё]».

### Паттерн Rust-сервиса (проверен 8 раз)
1. `cargo init --name qxv-<name> --vcs none`
2. `Cargo.toml`: axum 0.8, tokio, serde, serde_json, hex, sha3 (+ dev: tower, http-body-util)
3. `src/lib.rs`: `pub fn app() -> Router`, хендлеры, `AppState` (Arc<Mutex<...>>, `#[derive(Clone, Default)]`)
4. `src/main.rs`: TcpListener::bind, `BIND_ADDR` env
5. `tests/api.rs`: tower::ServiceExt::oneshot
6. `cargo test` → `cargo fmt --all` → `cargo clippy --all-targets -- -D warnings` → commit → push
7. README + `.github/workflows/ci.yml` (fmt/clippy/test)
8. Проверить CI в браузере

### Паттерн Next.js (explorer, nft)
1. package.json вручную (next 16.5.3, react 19.0.4, overrides postcss/sharp)
2. `npm config set registry https://registry.npmmirror.com` → `npm install --fetch-retries=5 --prefer-offline`
3. `npm run build` (должно быть `✓ Compiled successfully`)
4. `npm config set registry https://registry.npmjs.org` → `npm audit --audit-level=high` → вернуть зеркало
5. commit → push
6. CI: node-ci (npm ci → build → test → audit --omit=dev --audit-level=high)

### Что можно доделать сейчас
- Helm-чарты для всех 9 сервисов (уже готовы 9 — node + 8 stateless)
- explorer Stage 2 — реальный RPC (нужен запущенный qxv-core → ЖДЁТ ПК)
- Дополнительные тесты / Vitest для nft
- Аудит / проверки / CI-улучшения

### Что в разработке
- `qxv-core` — Substrate (BABE+GRANDPA, 8 паллет: pqc-verify, qrng-consensus, policy, name-registry, commitments, uptime-challenge, consensus-hardening, fiat-bridge)
- `qxv-zkvm` — RISC Zero (6 схем: zkvm-pqc, zkvm-qrng, zkvm-policy, zkvm-commit-future, zkvm-attack-detection, zkvm-recursion)
- `qxv-wallet` — Tauri desktop + Flutter mobile (smoldot light client)
- Mainnet deploy, audit, bug bounty

## 8. Контакты и доступы
- GitHub org: https://github.com/QXVault (19 репо)
- Владелец: `get-crypto` (email `240684834+get-crypto@users.noreply.github.com`)
- Локальный путь: `C:\Users\<user>\QXVault\` (19 папок + `_scripts` если есть)
- Global git user `kikini-bot` — НЕ трогать (для других проектов)

