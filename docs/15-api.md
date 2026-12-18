# 15. API-спецификации

## 15.1. RPC qxv-core

| Метод | Параметры | Возврат |
|-------|-----------|---------|
| qxv_getCommitment | commitment: H256 | { hash, reveal_epoch, used, created_at } |
| qxv_getName | name: String | { owner, phone_hash, addresses, merkle_leaf } |
| qxv_getUptime | node_id: H256 | { uptime_seconds, missed_challenges } |
| qxv_getPolicy | policy_hash: H256 | { owner, agent_id, min_threshold } |
| qxv_getEpochSeed | epoch: u64 | seed: H256 |
| qxv_getConcentration | — | { percent, top_validator } |
| qxv_getPeers | — | [{ peer_id, addr, direction, latency_ms }] |
| qxv_getReachability | — | { status, external_ip, relay } |
| qxv_submitTx | tx: Transaction | { tx_hash, block_number } |

## 15.2. qxv-policy-service

| Метод | Тело | Возврат |
|-------|------|---------|
| POST /verify | { policy_hash, tx_payload, policy_json } | { policy_ok, signature } |
| GET /health | — | { status: "ok", quorum_size: 5 } |
| POST /rotate | { new_services } | { tx_hash } |

## 15.3. qxv-qrng-oracle

| Метод | Параметры | Возврат |
|-------|-----------|---------|
| GET /entropy | ?bits=256 | { entropy, source } |
| POST /verify-vrf | { proof, r_i, epoch, validator_id } | { valid } |

## 15.4. qxv-chat WebSocket

| Событие | Направление | Payload |
|---------|-------------|---------|
| message | client -> server | { chat_id, type, content, encrypted } |
| message | server -> client | { chat_id, sender, type, content, timestamp } |
| money_sent | client -> server | { chat_id, to, amount, token, biometric_attestation } |
| money_confirmed | server -> client | { tx_hash, amount, timestamp } |

## 15.5. SDK (TypeScript)

~~~typescript
export class QxvClient {
    constructor(rpcUrl: string) {}
    async sendTransaction(tx: Transaction): Promise<TxResult> { /* ... */ }
    async confirmWithBiometric(tx: Transaction): Promise<BiometricAttestation> { /* ... */ }
}
~~~

## 15.6. SDK (Python)

~~~python
class QxvClient:
    def __init__(self, rpc_url: str): ...
    async def send_transaction(self, tx: Transaction) -> TxResult: ...
    async def confirm_with_biometric(self, tx: Transaction) -> BiometricAttestation: ...
~~~

## 15.7. SDK (Rust)

~~~rust
pub struct QxvClient { /* ... */ }

impl QxvClient {
    pub async fn send_transaction(&self, tx: Transaction) -> Result<TxResult, Error>;
    pub async fn confirm_with_biometric(&self, tx: Transaction) -> Result<BiometricAttestation, Error>;
}
~~~
