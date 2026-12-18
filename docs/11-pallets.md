# 11. Паллеты qxv-core

## 11.1. pallet-pqc-verify

**Назначение:** проверка PQC/Classic/Hybrid подписей.

~~~rust
#[pallet::storage]
pub type PublicKeys<T: Config> = StorageMap<_, Blake2_128Concat, H256, Vec<u8>>;

#[pallet::storage]
pub type Nonces<T: Config> = StorageMap<_, Blake2_128Concat, Identity, u64>;

#[pallet::call]
impl<T: Config> Pallet<T> {
    pub fn register_pubkey(origin, pubkey: Vec<u8>) -> DispatchResult;
    pub fn verify_signature(
        origin, tx_hash: H256, sig_scheme: SigScheme,
        pqc_sig: Option<Vec<u8>>, classic_sig: Option<Vec<u8>>,
    ) -> DispatchResult;
}
~~~
**Логика:** Classic (Ed25519) -> Pqc (ML-DSA/Falcon) -> Hybrid (обе). Hybrid с невалидной PQC отвергается (защита от downgrade).

## 11.2. pallet-qrng-consensus

**Назначение:** NTRU-VRF + commit-reveal -> seed.

~~~rust
pub type Commitments<T: Config> = StorageMap<_, Blake2_128Concat, H256, H256>;
pub type Reveals<T: Config> = StorageMap<_, Blake2_128Concat, H256, Vec<u8>>;
pub type CurrentEpoch<T: Config> = StorageValue<_, u64, ValueQuery>;
pub type EpochSeed<T: Config> = StorageMap<_, Blake2_128Concat, u64, H256>;

pub fn commit(origin, commitment: H256, vrf_proof: Vec<u8>) -> DispatchResult;
pub fn reveal(origin, r_i: Vec<u8>) -> DispatchResult;
pub fn finalize_epoch(origin, epoch: u64, stark_proof: Vec<u8>) -> DispatchResult;
~~~
**Логика:** commit -> reveal (проверка H(r_i || nonce) == commitment) -> finalize (вызов zkvm-qrng). Нераскрывшие слэшатся.

## 11.3. pallet-policy

**Назначение:** policy_hash + кворум.

~~~rust
pub type Policies<T: Config> = StorageMap<_, Blake2_128Concat, H256, Policy>;
pub type PolicyServices<T: Config> = StorageMap<_, Blake2_128Concat, H256, Vec<u8>>;

pub fn register_policy(origin, policy_hash: H256, min_threshold: u8) -> DispatchResult;
pub fn verify_agent_tx(origin, policy_hash: H256, quorum_signatures: Vec<Vec<u8>>, min_threshold: u8, tx_payload_hash: H256) -> DispatchResult;
pub fn rotate_services(origin, new_services: Vec<(H256, Vec<u8>)>) -> DispatchResult;
~~~
**Логика:** H(policy) == policy_hash проверяется в STARK. Кворум проверяется в паллете и STARK. Недостаток подписей -> PolicyQuorumFailed.

## 11.4. pallet-name-registry

**Назначение:** реестр @name + Merkle.

~~~rust
pub type Names<T: Config> = StorageMap<_, Blake2_128Concat, Vec<u8>, NameRecord>;
pub type NameMerkleRoot<T: Config> = StorageValue<_, H256, ValueQuery>;
pub type PhoneToName<T: Config> = StorageMap<_, Blake2_128Concat, H256, Vec<u8>>;

pub fn register_name(origin, name: Vec<u8>, phone_hash: H256, addresses: BTreeMap<ChainId, H256>) -> DispatchResult;
pub fn update_addresses(origin, name: Vec<u8>, addresses: BTreeMap<ChainId, H256>) -> DispatchResult;
pub fn verify_phone(origin, name: Vec<u8>, sms_code: Vec<u8>) -> DispatchResult;
~~~

## 11.5. pallet-commitments

**Назначение:** used_commitments + reveal_epoch.

~~~rust
pub type Commitments<T: Config> = StorageMap<_, Blake2_128Concat, H256, Commitment>;
pub type UsedCommitments<T: Config> = StorageMap<_, Blake2_128Concat, H256, bool>;

pub fn publish_commitment(origin, commitment: H256, reveal_epoch: u64) -> DispatchResult;
pub fn mark_used(origin, commitment: H256) -> DispatchResult;
~~~
**Логика:** Проверка used == false и current_epoch <= reveal_epoch ДО верификации подписи (критично!).

## 11.6. pallet-uptime-challenge

**Назначение:** PoT.

~~~rust
pub type Challenges<T: Config> = StorageMap<_, Blake2_128Concat, H256, UptimeChallenge>;
pub type NodeUptime<T: Config> = StorageMap<_, Blake2_128Concat, H256, u64>;
pub type MissedChallenges<T: Config> = StorageMap<_, Blake2_128Concat, H256, u8>;

pub fn issue_challenge(origin, node_id: H256) -> DispatchResult;
pub fn respond_challenge(origin, challenge_id: H256, signature: Vec<u8>) -> DispatchResult;
pub fn reward_uptime(origin, node_id: H256) -> DispatchResult;
~~~

## 11.7. pallet-consensus-hardening

**Назначение:** чекпоинты и мониторинг.

~~~rust
pub type Checkpoints<T: Config> = StorageMap<_, Blake2_128Concat, u64, H256>;
pub type MaxReorgDepth<T: Config> = StorageValue<_, u64, ValueQuery>; // = 6
pub type HashPowerConcentration<T: Config> = StorageValue<_, u8, ValueQuery>;
~~~
**Логика:** depth(reorg) <= 6, при концентрации > 45% эмитится событие ConcentrationWarning.

## 11.8. pallet-fiat-bridge

**Назначение:** on-chain запись фиатных операций.

~~~rust
pub type FiatTxRecords<T: Config> = StorageMap<_, Blake2_128Concat, H256, FiatTxRecord>;
pub type PartnerRegistry<T: Config> = StorageMap<_, Blake2_128Concat, H256, PartnerInfo>;
pub type UserLimits<T: Config> = StorageMap<_, Blake2_128Concat, Identity, Limits>;

pub fn register_partner(origin, partner_id: H256, pubkey: Vec<u8>, webhook_hash: H256) -> DispatchResult;
pub fn record_fiat_tx(origin, fiat_tx_id: H256, record: FiatTxRecord, partner_sig: Vec<u8>) -> DispatchResult;
pub fn update_limits(origin, user: Identity, tier: u8) -> DispatchResult;
~~~
