# QXV — Status & Memory

## ✅ Done (Stage 0–1)

### Contracts (qxv-contracts) — 225 tests
- [x] QC20 (PQC signatures, escrow whitelist) — 20 tests
- [x] QC721 (STARK provenance, royalty, CEI) — 8 tests
- [x] wQXV (lock/mint/burn/release) — 12 tests
- [x] Clin (mandatory audit) — 11 tests
- [x] NameRegistry (@name, phone, Merkle) — 14 tests
- [x] Commitments (I2: single reveal, reveal_epoch) — 24 tests
- [x] PolicyRegistry (I4: policy_hash, threshold, 5 services) — 23 tests
- [x] P2PEscrow (buyer/seller/arbiter, split) — 39 tests
- [x] OfframpEscrow (complete/refund) — 27 tests
- [x] DeployScript (deployCode, full wiring) — 25 tests
- [x] AttackSim (22 attack simulations) — 22 tests
- [x] Security: .gitignore, pre-commit hook (blocks secrets + PRIVATE KEY)
- [x] README + CI

### SDK (qxv-sdk) — 14 tests, CI 🟢
- [x] TS types (Transaction 19 fields, Identity, TokenRef, SigScheme)
- [x] QxvClient (build/sign/confirmWithBiometric/send/getBalance)
- [x] crypto (PqcSigner interface)
- [x] biometric (BiometricProvider interface)
- [x] fiat module (NfcPayment, Onramp, Offramp)
- [x] README + CI

### Services (Rust + Python), CI 🟢 all
- [x] qxv-qrng-oracle (FastAPI) — 7 tests: /health, /entropy (placeholder), /verify-vrf (501)
- [x] qxv-policy-service (Rust axum) — 7 tests: /verify Ed25519 3/5 quorum + dedup fix
- [x] qxv-fiat-gateway (Rust axum) — 14 tests: /nfc/webhook, /onramp/session, /offramp
- [x] qxv-chat (Rust axum + WebSocket) — 13 tests: /messages, /money, /ws
- [x] qxv-exchange (Rust axum CEX) — 18 tests: users, kyc, balances, deposits, withdrawals, orders, orderbook
- [x] qxv-p2p (Rust axum) — 17 tests: offers, trades, release/refund/dispute/resolve, reputation
- [x] qxv-dex (Rust axum) — 21 tests: orderbook commit-reveal, AMM pools, swaps
- [x] qxv-bridge (Rust axum) — 16 tests: lock/mint/burn/release, reserves invariant, idempotency

### Formal (qxv-formal), CI 🟢
- [x] assumptions.md (A1–A5)
- [x] TLA+: I1, I5, I6 (models written)
- [x] Coq: I2 (skeleton)
- [x] Z3: I4, I7, I8 — **proven (unsat)**
- [x] README + CI (Z3 on every PR)

### Docs (qxv-docs)
- [x] 35 разделов (Части I–VI)
- [x] 10 JSON specs (transaction, qc20, qc721, name-registry, biometric, uptime, fiat/*)
- [x] README с навигацией
- [x] overview.md

## ⏳ Next (Stage 0–1 remaining)

- [x] qxv-explorer (Next.js 16.5.3) — Stage 0: landing page + secure deps (0 vulns)
- [ ] qxv-nft (Next.js) — NEXT

### Rust services (same pattern)
- [ ] qxv-dex (orderbook + AMM + MEV commit-reveal)
- [ ] qxv-bridge (validity-proof STARK, relayer)

### Frontend (Next.js)
- [ ] qxv-nft (QC-721 marketplace)
- [ ] qxv-explorer (blocks, txs, @name, NFT, live I1–I8)

### Wallet
- [ ] qxv-wallet (Tauri desktop + Flutter mobile — needs PC for Rust build)

### Core (needs PC)
- [ ] qxv-core (Substrate: BABE+GRANDPA, 8 паллет)
- [ ] qxv-zkvm (RISC Zero: 6 схем)

### Infra
- [ ] qxv-infra (Terraform + Helm + monitoring)

## 🔑 Key decisions (don't lose)

- **Qiskit Aer** — reference model ONLY, not entropy source. NTRU-VRF + commit-reveal for MVP.
- **Falcon (FIPS 206)** — draft; ML-DSA (FIPS 204) is production. Mainnet gate on FIPS 206.
- **Commit-to-future**: `C = H(pubkey || policy_hash || expiry || nonce)`. Single reveal enforced before signature check.
- **`@мама`** — label in address book, NOT global registry.
- **Voice = input, not authorization**. L2 (biometric) + L3 (screen) always.
- **Dedup in policy-service**: each pubkey contributes ≤1 valid signature (prevents threshold bypass).
- **`deployCode` cheatcode** in DeployScript — keeps under EIP-170 (24 KB).
- **CEI pattern** in QC721.transfer — reentrancy safe.
- **Partner networks** for fiat (MoonPay, Transak, Wirex, Solaris, Marqeta, Railsr, Sumsub, Chainalysis, Chainlink/Pyth).
- **RU**: ФЗ-282, не обслуживаем резидентов до лицензии ЦБ; РФ — отдельный трек.
- **Global git user** — `kikini-bot` (не трогать). **QXV repo local** — `get-crypto` / `diller31rus@gmail.com`.
- **GitHub org**: QXVault. Owner: get-crypto.
- **Pre-commit hook** в qxv-contracts — блокирует `PRIVATE KEY`, `mnemonic`, `seed phrase` (false-positive на README фиксили переформулировкой).
- **`@мама`-as-label**: система не ищет `@мама` в глобальном реестре, это метка в адресной книге.

## 🧭 How to resume

Начать новую сессию словами:
> «Продолжаем QXV. Читай qxv-docs/STATUS.md. Дальше — [qxv-dex | qxv-nft | qxv-explorer | другое]»

Паттерн для Rust-сервисов (проверен 5 раз):
1. `cargo init --name qxv-<name> --vcs none`
2. `Cargo.toml` с `axum = "0.8"`, `tokio`, `serde`, `serde_json`, `hex`, `sha3`
3. `src/lib.rs` — `app()` + хендлеры + in-memory state (`Arc<Mutex<...>>`, `#[derive(Clone, Default)]`)
4. `src/main.rs` — `TcpListener::bind`
5. `tests/api.rs` — `tower::ServiceExt::oneshot` + `http_body_util::BodyExt`
6. `cargo test` → `cargo fmt --all` → `cargo clippy --all-targets -- -D warnings` → commit → push
7. README + `.github/workflows/ci.yml` (fmt + clippy + test)
8. Проверить CI в браузере

Паттерн для TS-сервисов/фронта (qxv-sdk):
1. `package.json` + `tsconfig.json` + `vitest.config.ts`
2. `src/` + `test/` (vitest)
3. `npm run build` + `npm test`
4. README + CI workflow (npm ci + build + test + audit)

## 📊 Snapshot

- Contracts: 225 tests
- SDK: 14 tests
- Services (5): 7 + 7 + 14 + 13 + 18 + 17 = 76 tests
- Formal: 3 unsat (I4, I7, I8)
- Total: ~315 tests + 3 formal proofs
- CI: 7 repos green



