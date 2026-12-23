# QXV — Status & Memory

## ✅ Done (Stage 0–1)

### Contracts (qxv-contracts) — 236 tests (225 unit + 11 fuzz × 256 runs)
- [x] QC20, QC721, wQXV, Clin, NameRegistry, Commitments, PolicyRegistry, P2PEscrow, OfframpEscrow
- [x] DeployScript (deployCode, full wiring)
- [x] AttackSim (22 attack simulations)
- [x] Fuzz.t.sol (11 property-based tests × 256 runs = ~2800 fuzz runs; found QC721 receive() footgun)
- [x] Security: .gitignore, pre-commit hook (blocks secrets)
- [x] README + CI (Foundry)

### SDK (qxv-sdk) — 14 tests, CI 🟢
- [x] TS types (Transaction 19 fields), QxvClient, crypto/biometric interfaces
- [x] fiat module (NfcPayment, Onramp, Offramp)

### Rust services — CI 🟢 all
- [x] qxv-policy-service (7 tests) — Ed25519 3/5 quorum + dedup
- [x] qxv-fiat-gateway (14 tests) — NFC webhook, onramp, offramp
- [x] qxv-chat (13 tests) — messages, money-in-chat, WebSocket
- [x] qxv-exchange (18 tests) — users, kyc, balances, deposits, withdrawals, orders, orderbook
- [x] qxv-p2p (17 tests) — offers, trades, release/refund/dispute/resolve, reputation
- [x] qxv-dex (21 tests) — orderbook commit-reveal, AMM pools, swaps
- [x] qxv-bridge (16 tests) — lock/mint/burn/release, reserves invariant, idempotency

### Python service — CI 🟢
- [x] qxv-qrng-oracle (7 tests) — FastAPI: /health, /entropy (placeholder), /verify-vrf (501)

### Frontend — CI 🟢 (Node gate)
- [x] qxv-explorer Stage 0 — Next.js 16.5.3, landing page, 0 vulns, README, secure deps (overrides: postcss 8.5.28, sharp 0.35.5)
- [x] qxv-nft Stage 0 — Next.js 16.5.3, marketplace mock, 0 vulns, README, secure deps

### Formal — CI 🟢
- [x] assumptions.md (A1–A5)
- [x] TLA+: I1 (bounded OK — Apalache 0.62.4, length=3, NoError); I5, I6 (models written, run pending)
- [x] Coq: I2 (skeleton)
- [x] Z3: I4, I7, I8 — proven (unsat)

### Docs
- [x] 35 разделов (Части I–VI)
- [x] 10 JSON specs
- [x] CONFIGURATION.md (mainnet addresses, env vars per service, key hygiene, card handling)
- [x] README с навигацией, overview.md
- [x] PROJECT_SUMMARY.md — единый обзор (что работает, тесты, столпы, что дальше)
- [x] .github/profile/README.md — обновлённая визитка организации (Stage 0 stats, 5 столпов, навигация, честный статус)
- [x] SECURITY.md — политика раскрытия (внешний аудит НЕ проводился, 90 дней, bug bounty не финансируется)
- [x] THREAT_MODEL.md — in/out of scope, ИИ-агенты (пробел!), Stage 0 ограничения
- [x] assumptions.md — A1 усилен: NTRU-VRF = наша конструкция, не NIST, аудит не проводился

## ⏳ Next

- [ ] qxv-wallet (Tauri/Flutter) — в разработке
- [x] qxv-explorer Stage 0 complete — all pages (/, /blocks, /formal, /tx/[hash], /name/[name], /nft/[id]) mock; Stage 2 remaining: RPC, /blocks/[number], Vitest
- [ ] qxv-wallet (Tauri/Flutter) — в разработке
- [ ] qxv-core + qxv-zkvm (Rust/Substrate/RISC Zero) — в разработке
- [x] qxv-infra Stage 0 — Terraform Hetzner (15 nodes, firewall) + Helm charts for all 9 services (node + 8 stateless), CI (terraform validate + helm lint)
- [ ] Mainnet: deploy, addresses, audit, bug bounty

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

## 🧭 How to resume

> «Продолжаем QXV. Читай qxv-docs/STATUS.md. Дальше — qxv-nft»

Паттерн Rust-сервисов (проверен 7 раз):
1. cargo init --name qxv-<name> --vcs none
2. Cargo.toml: axum 0.8, tokio, serde, serde_json, hex, sha3
3. src/lib.rs: app() + handlers + Arc<Mutex<State>> (#[derive(Clone, Default)])
4. src/main.rs: TcpListener::bind
5. tests/api.rs: tower::ServiceExt::oneshot + http_body_util::BodyExt
6. cargo test → fmt → clippy → commit → push
7. README + .github/workflows/ci.yml (fmt/clippy/test)
8. Check CI in browser

Паттерн Next.js (explorer, будет nft):
- package.json с overrides для postcss/sharp (0 vulns)
- npm install via npmmirror.com; audit via npmjs.org
- src/app/page.tsx, layout.tsx
- npm run build → commit → push

## 📊 Snapshot
- Contracts: 236 tests (225 unit + 11 fuzz × 256 runs)
- Services (7 Rust + 1 Python + 1 TS): 7+14+13+18+17+21+16 = 106 service tests + 14 SDK
- Formal: I4/I7/I8 proven (Z3, unsat); I1 bounded OK (Apalache length=3)
- Total: ~370 tests; formal — I4/I7/I8 proven (Z3) + I1 bounded (Apalache)
- CI: 19 repos










