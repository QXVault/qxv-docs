# 34. Визуальное дерево проекта

~~~text
QXV (Quantum X Vault)
│
├── 🧬 ЯДРО (Layer 1)
│   ├── qxv-core
│   │   ├── BABE + GRANDPA
│   │   ├── pqc-verify
│   │   ├── qrng-consensus
│   │   ├── policy
│   │   ├── name-registry
│   │   ├── commitments
│   │   ├── uptime-challenge
│   │   ├── consensus-hardening
│   │   ├── fiat-bridge
│   │   ├── mdns
│   │   └── relay
│   └── qxv-zkvm
│       ├── zkvm-pqc
│       ├── zkvm-qrng
│       ├── zkvm-policy
│       ├── zkvm-commit-future
│       ├── zkvm-attack-detection
│       └── zkvm-recursion
│
├── 🛠️ ПРОТОКОЛ (Layer 2)
│   ├── qxv-contracts
│   │   ├── QC-20
│   │   ├── QC-721
│   │   ├── wQXV
│   │   ├── Clin
│   │   ├── NameRegistry
│   │   ├── PolicyRegistry
│   │   └── Commitments
│   ├── qxv-sdk
│   │   ├── TypeScript
│   │   ├── Python
│   │   └── Rust
│   ├── qxv-qrng-oracle
│   │   ├── Qiskit Aer (reference)
│   │   ├── NTRU-VRF
│   │   └── Hardware QRNG (later)
│   └── qxv-policy-service
│       ├── Off-chain verification
│       └── 3/5 quorum
│
├── 💰 ФИНАНСЫ (Layer 3)
│   ├── qxv-dex
│   │   ├── orderbook
│   │   ├── AMM
│   │   └── MEV protection
│   ├── qxv-exchange
│   │   ├── fiat pairs
│   │   ├── KYC/AML
│   │   ├── custody
│   │   └── partner liquidity
│   ├── qxv-p2p
│   │   ├── escrow
│   │   ├── reputation
│   │   └── QRNG arbitration
│   ├── qxv-bridge
│   │   ├── lock/mint
│   │   ├── burn/release
│   │   └── STARK validity proofs
│   └── qxv-nft
│       ├── QC-721 marketplace
│       ├── auctions
│       └── quantum NFTs
│
├── 💳 ФИАТ (Layer 3.5)
│   └── qxv-fiat-gateway
│       ├── nfc
│       │   ├── webhook
│       │   ├── converter
│       │   ├── limits
│       │   └── idempotency
│       ├── onramp
│       │   ├── moonpay
│       │   ├── transak
│       │   └── ramp
│       ├── offramp
│       │   ├── partner
│       │   ├── kyc
│       │   └── payout
│       ├── partners
│       │   ├── wirex
│       │   ├── marqeta
│       │   └── solaris
│       ├── cards
│       ├── kyc
│       ├── risk
│       └── rates
│
├── 📱 ПРИЛОЖЕНИЯ (Layer 4)
│   ├── qxv-wallet
│   │   ├── ПК (full node)
│   │   │   ├── node
│   │   │   ├── mining (GPU/CPU)
│   │   │   ├── PoT
│   │   │   ├── RPC
│   │   │   ├── mdns
│   │   │   ├── relay
│   │   │   ├── qr
│   │   │   └── biometric
│   │   ├── Мобайл (smoldot light client)
│   │   │   ├── light_client
│   │   │   ├── rpc
│   │   │   ├── mdns
│   │   │   ├── qr_pair
│   │   │   ├── trusted_nodes
│   │   │   ├── connection
│   │   │   ├── tx_queue
│   │   │   ├── biometric
│   │   │   └── fiat
│   │   └── 12 модулей
│   ├── qxv-chat
│   │   ├── WebSocket
│   │   ├── E2E (ML-KEM + ML-DSA)
│   │   ├── money-in-chat
│   │   ├── moderation
│   │   ├── sanctions
│   │   └── L3 confirmation
│   └── qxv-explorer
│       ├── transactions
│       ├── blocks
│       ├── name registry
│       ├── NFT
│       └── live I1-I8
│
└── 🏗️ ИНФРАСТРУКТУРА (Layer 0)
    ├── qxv-infra
    │   ├── terraform
    │   ├── helm
    │   ├── ci/cd
    │   └── monitoring
    ├── qxv-docs
    │   ├── architecture
    │   ├── specs
    │   └── brand
    └── qxv-formal
        ├── TLA+
        ├── Coq
        └── Z3
~~~
