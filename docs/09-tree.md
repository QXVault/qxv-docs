# 9. Полное дерево проекта

~~~text
qxv/
├── Cargo.toml · rust-toolchain.toml · README.md · LICENSE
├── .github/workflows/{ci,formal,audit,release}.yml
├── docker/{Dockerfile.node, policy-service, qrng-oracle, chat-backend, fiat-gateway, docker-compose.local.yml}
├── scripts/{setup-dev, run-local-node, run-local-network, deploy-testnet, generate-qrng, simulate-attacks, benchmark}.sh
├── docs/ (этот репозиторий)
├── specs/
│   ├── transaction.json · qc20.json · qc721.json · name-registry.json
│   ├── biometric-attestation.json · uptime-challenge.json
│   └── fiat/{nfc-authorization.json, onramp-session.json, offramp-request.json, partner-webhook.json}
├── crates/
│   ├── qxv-core/ (Substrate-нода)
│   │   ├── src/{main,chain_spec,service,rpc,mdns,relay}.rs
│   │   ├── src/runtime/{lib,configs,weights}.rs
│   │   └── src/pallets/{pqc-verify, qrng-consensus, policy, name-registry, commitments, uptime-challenge, consensus-hardening, fiat-bridge}/
│   ├── qxv-zkvm/ (RISC Zero)
│   │   ├── methods/{build.rs, src/lib.rs}
│   │   ├── host/src/{lib.rs, bin/{prove-tx,verify-tx}.rs}
│   │   └── methods/guest/src/bin/{pqc,qrng,policy,commit_future,attack_detection,recursion}.rs
│   ├── qxv-contracts/ (QC-Solidity)
│   │   ├── src/{QC20,QC721,wQXV,Clin,NameRegistry,PolicyRegistry,Commitments}.sol
│   │   └── test/*.t.sol
│   ├── qxv-sdk-rs/ · qxv-policy-service/ · qxv-qrng-oracle/
│   ├── qxv-dex/ · qxv-exchange/ · qxv-p2p/ · qxv-bridge/ · qxv-chat/
│   ├── qxv-fiat-gateway/
│   │   ├── src/{main,config}.rs
│   │   ├── src/nfc/{mod,webhook,converter,limits,idempotency}.rs
│   │   ├── src/onramp/{mod,moonpay,transak,ramp,session}.rs
│   │   ├── src/offramp/{mod,partner,kyc,payout}.rs
│   │   ├── src/partners/{wirex,marqeta,solaris,common}.rs
│   │   ├── src/cards/{mod,issue,tokenize,freeze}.rs
│   │   ├── src/kyc/{mod,sumsub,onfido}.rs
│   │   ├── src/risk/{mod,fraud,limits}.rs
│   │   ├── src/rates/{mod,oracle}.rs
│   │   └── src/db.rs
│   │   └── migrations/001-006_*.sql
│   └── qxv-formal/ (TLA+, Coq, Z3)
├── apps/
│   ├── wallet-desktop/ (Tauri + React)
│   │   ├── src-tauri/src/{main,node,rpc,mdns,relay,qr,mining,uptime,biometric}.rs
│   │   ├── src-tauri/src/fiat/{mod,nfc,cards,onramp}.rs
│   │   └── src/pages/{Wallet,Mining,Uptime,Chat,Swap,P2P,NFT,Fiat,Settings}.tsx
│   ├── wallet-mobile/ (Flutter + smoldot)
│   │   ├── lib/core/{light_client,rpc,mdns,qr_pair,trusted_nodes,connection,tx_queue}.dart
│   │   ├── lib/fiat/{nfc_payment,card_widget,onramp_webview,limits}.dart
│   │   ├── lib/chat/ · lib/biometric/
│   │   └── pubspec.yaml
│   ├── chat-ui/ (Flutter plugin) · explorer/ (Next.js)
├── sdk/
│   ├── typescript/src/{client,tx,biometric,types}.ts + fiat/{nfc,onramp,offramp}.ts
│   ├── python/ · rust/
├── tests/
│   ├── integration/{tx,pqc,qrng,policy,commit_future,fiat}_flow.rs
│   ├── attack-simulation/{double_reveal,reorg,selfish_mining,bribery,long_range,fiat_fraud}.rs
│   └── fuzz/{fuzz_tx,fuzz_policy,fuzz_nfc}.rs
├── infra/{terraform,helm}/
└── assets/{logo,diagrams,screenshots}/
~~~
