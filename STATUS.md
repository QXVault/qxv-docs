# QXV — Status & Memory

## ✅ Done (Stage 0–1)

### Crypto Core (qxv-core/crates) — 34 tests, CI 🟢
- [x] qxv-pqc v0.2: ML-DSA-65 (FIPS 204) + Ed25519 hybrid from single 32-byte seed
- [x] Domain-separated tx payloads (chain_id + nonce + deadline) — replay protection
- [x] qxv-keystore v0.1: Argon2id (64 MiB) + XChaCha20Poly1305, AAD-bound KDF params
- [x] qxv-cli: create / address / sign / verify — self-verifiable tx envelopes

### Wallet (qxv-wallet) — Tauri 2, 6 Rust tests, CI 🟢
- [x] Multi-account: create / unlock / switch / lock
- [x] Seed export (64 hex) + import, password change, keystore file download
- [x] L3 confirmation modal before every signature
- [x] 21 tabs: overview, send, receive, vault, markets, trade, swap, wrap, create-token, create-nft, bunker, canary, agents, capsules, heirs, recover, nft, fiat, earn, history, settings
- [x] Token creation form (name/symbol/supply/decimals/tokenomics/vesting/cliff/burn) — moderation required
- [x] NFT creation form (collection/name/traits/supply/royalty) — QC-721
- [x] Wrapped coins info (wBTC/wETH/wQXV) — QXV-only creation via bridge + STARK proof-of-reserves
- [x] Demo market data (ticker, portfolio, candlestick, orderbook) — marked "демо"
- [x] Legacy wallet migration (wallet.qxv + address.txt → wallet.addr)

### Contracts (qxv-contracts) — 236 tests, CI 🟢
- [x] QC20, QC721, wQXV, Clin, NameRegistry, Commitments, PolicyRegistry, P2PEscrow, OfframpEscrow
- [x] DeployScript (deployCode, full wiring)
- [x] AttackSim (22 attack simulations)
- [x] Fuzz (11 property-based × 256 runs)

### Services — CI 🟢 all
- [x] qxv-policy-service (7 tests) — Ed25519 3/5 quorum + dedup
- [x] qxv-fiat-gateway (14 tests) — NFC webhook, onramp, offramp
- [x] qxv-chat (13 tests) — messages, money-in-chat, WebSocket
- [x] qxv-exchange (18 tests) — users, kyc, balances, deposits, withdrawals, orders, orderbook
- [x] qxv-p2p (17 tests) — offers, trades, release/refund/dispute/resolve, reputation
- [x] qxv-dex (21 tests) — orderbook commit-reveal, AMM pools, swaps
- [x] qxv-bridge (16 tests) — lock/mint/burn/release, reserves invariant, idempotency

### Python service — CI 🟢
- [x] qxv-qrng-oracle (7 tests) — FastAPI: /health, /entropy (placeholder), /verify-vrf (501)

### SDK — CI 🟢
- [x] qxv-sdk (14 tests) — TS types (Transaction 19 fields), QxvClient, crypto/biometric interfaces

### Frontend — CI 🟢
- [x] qxv-explorer Stage 0 — Next.js 16.5.3, 7 pages + RPC mock + Vitest 7, 0 vulns
- [x] qxv-nft Stage 0 — Next.js 16.5.3, marketplace mock, 0 vulns

### Formal — CI 🟢
- [x] assumptions.md (A1–A5)
- [x] TLA+: I1 (bounded OK length=3), I5, I6 (models)
- [x] Coq: I2 (skeleton)
- [x] Z3: I4, I7, I8 — proven (unsat)

### Infra — CI 🟢
- [x] Terraform Hetzner (15 nodes cpx41, firewall, Yandex mirror for RU)
- [x] 9 Helm charts (node StatefulSet + 8 stateless Deployments)

### Docs
- [x] 35 sections (Parts I–VI)
- [x] 10 JSON specs
- [x] CONFIGURATION.md (mainnet addresses, env vars per service, key hygiene, card handling)
- [x] PROJECT_SUMMARY.md — unified overview
- [x] .github/profile/README.md — org profile (Stage 0 stats, 5 pillars, navigation, honest status)
- [x] SECURITY.md — disclosure policy (external audit NOT conducted, 90 days, bug bounty not funded)
- [x] THREAT_MODEL.md — in/out of scope, AI agents (gap!), Stage 0 limitations

## ⏳ Next (Stage 1)

- [ ] qxv-core: Substrate node skeleton (chain_spec, service.rs) — **requires dev-box (16 GB RAM)**
- [ ] pallet-pqc-verify: integrate qxv-pqc crate into Substrate, signed extensions
- [ ] pallet-qrng-consensus: NTRU-VRF + commit-reveal
- [ ] 3-5 validators: Hetzner/Yandex Cloud, BABE+GRANDPA
- [ ] Public testnet: faucet, explorer with real RPC, wallet connects to node
- [ ] External audit (Trail of Bits / Certik) — qxv-contracts + qxv-formal
- [ ] Bug bounty (30 days)
- [ ] BIP39 mnemonic (12 words) over 32-byte seed — UX improvement

## 🔑 Key decisions (don't lose)

- Qiskit Aer — reference model ONLY, not entropy source. NTRU-VRF + commit-reveal for MVP.
- Falcon (FIPS 206) — draft; ML-DSA (FIPS 204) production. Mainnet gate on FIPS 206.
- Commit-to-future: C = H(pubkey || policy_hash || expiry || nonce). Single reveal before signature check.
- @мама — label in address book, NOT global registry.
- Voice = input, not authorization. L2 + L3 always.
- Dedup in policy-service: each pubkey ≤1 valid signature (prevents threshold bypass).
- deployCode in DeployScript — under EIP-170 (24 KB).
- CEI pattern in QC721.transfer — reentrancy safe.
- Partner networks: MoonPay, Transak, Ramp, Wirex, Solaris, Marqeta, Railsr, Sumsub, Chainalysis, Chainlink/Pyth.
- RU: ФЗ-282, не обслуживаем резидентов до лицензии ЦБ; РФ — отдельный трек.
- Global git user — kikini-bot (не трогать). QXV repos local — get-crypto / 240684834+get-crypto@users.noreply.github.com.
- Pre-commit hook in qxv-contracts — blocks PRIVATE KEY/mnemonic/seed phrase.
- npm: registry.npmmirror.com (fast in RU, no audit API). Official for audit: registry.npmjs.org.
- Explorer: next 16.5.3, overrides postcss 8.5.28, sharp 0.35.5 — 0 vulns.
- Wrapped coins (wBTC/wETH/wQXV) — created ONLY by QXV team via qxv-bridge + STARK proof-of-reserves. Users cannot create wrappers.
- User tokens — via Clin contract with mandatory audit + QXV moderation (anti-scam).

## 📊 Snapshot
- Crypto core: 34 tests (qxv-pqc 18 + qxv-keystore 10 + qxv-cli 6)
- Contracts: 236 tests
- Services (7 Rust + 1 Python + 1 TS): 106 service tests + 14 SDK
- Formal: 3 proven (Z3 unsat) + 1 bounded (Apalache)
- Wallet: 6 Rust tests + Tauri UI (21 tabs)
- Total: ~380 tests + 3 formal proofs
- CI: 19 repos, all green

## 🧭 How to resume

> «Продолжаем QXV. Читай qxv-docs/STATUS.md. Дальше — Stage 1: Substrate node + pallet-pqc-verify»

Паттерн Rust-сервисов (проверен 8 раз):
1. cargo init --name qxv-<name> --vcs none
2. Cargo.toml: axum 0.8, tokio, serde, serde_json, hex, sha3
3. src/lib.rs: app() + handlers + Arc<Mutex<State>> (#[derive(Clone, Default)])
4. src/main.rs: TcpListener::bind
5. tests/api.rs: tower::ServiceExt::oneshot + http_body_util::BodyExt
6. cargo test → fmt → clippy → commit → push
7. README + .github/workflows/ci.yml (fmt/clippy/test)
8. Check CI in browser

Паттерн Next.js (explorer, nft):
- package.json с overrides для postcss/sharp (0 vulns)
- npm install via npmmirror.com; audit via npmjs.org
- src/app/page.tsx, layout.tsx
- npm run build → commit → push
