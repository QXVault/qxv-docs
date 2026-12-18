# 10. Ключевые структуры данных (Rust)

## Transaction (19 полей)

~~~rust
pub struct Transaction {
    pub version: u8,                    // = 2
    pub from: Identity,                 // @name или address
    pub to: Identity,
    pub amount: u128,                   // attoQXV
    pub token: TokenRef,
    pub nonce: u64,
    pub timestamp: u64,
    pub sig_scheme: SigScheme,
    pub pqc_sig: Option<Vec<u8>>,       // ML-DSA / Falcon
    pub classic_sig: Option<Vec<u8>>,   // Ed25519 (Hybrid)
    pub commitment: Option<H256>,       // commit-to-future
    pub merkle_path: Option<Vec<H256>>,
    pub reveal_epoch: Option<u64>,
    pub policy_hash: Option<H256>,
    pub policy_quorum_signatures: Vec<Vec<u8>>,
    pub policy_min_threshold: Option<u8>,
    pub agent_id: Option<H256>,
    pub memo: Option<Vec<u8>>,          // зашифровано
    pub stark_proof: Vec<u8>,
    pub biometric_attestation: Option<Vec<u8>>, // HMAC-SHA256
}

pub enum Identity { Name(Vec<u8>), Address(H256) }
pub enum TokenRef { Qxv, Wqxv(H256), Qc20(H256) }
pub enum SigScheme { Classic, Pqc, Hybrid }
~~~

## Commitment

~~~rust
pub struct Commitment {
    pub hash: H256,          // C = H(pubkey || policy_hash || expiry || nonce)
    pub reveal_epoch: u64,
    pub used: bool,
    pub created_at: u64,
}
~~~

## Policy

~~~rust
pub struct Policy {
    pub policy_hash: H256,
    pub owner: Identity,
    pub agent_id: H256,
    pub min_threshold: u8,
    pub created_at: u64,
    pub expires_at: Option<u64>,
}

pub struct PolicyJson {
    pub max_amount_per_tx: u128,
    pub max_amount_per_day: u128,
    pub allowed_counterparties: Vec<String>,
    pub allowed_tokens: Vec<String>,
    pub time_window: Option<TimeWindow>,
    pub require_biometric: bool,
    pub custom_rules: Vec<CustomRule>,
}
~~~

## Uptime Challenge (PoT)

~~~rust
pub struct UptimeChallenge {
    pub challenge_id: H256,
    pub node_id: H256,
    pub nonce: H256,
    pub issued_at: u64,
    pub deadline: u64,        // issued_at + 1 час
    pub responded: bool,
}

pub struct UptimeResponse {
    pub challenge_id: H256,
    pub signature: Vec<u8>,
    pub uptime_seconds: u64,
}
~~~

## Name Record

~~~rust
pub struct NameRecord {
    pub name: Vec<u8>,                       // "alex"
    pub owner: H256,
    pub phone_hash: H256,
    pub addresses: BTreeMap<ChainId, H256>,
    pub merkle_leaf: H256,
    pub registered_at: u64,
    pub expires_at: Option<u64>,
}
~~~

## Biometric Attestation

~~~rust
pub struct BiometricAttestation {
    pub device_id: H256,
    pub nonce: H256,
    pub timestamp: u64,
    pub hmac: [u8; 32], // HMAC-SHA256(device_key, nonce || tx_hash || timestamp)
}
~~~
