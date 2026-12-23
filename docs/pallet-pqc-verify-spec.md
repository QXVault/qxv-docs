# Pallet PQC Verify — Спецификация

## Назначение

Substrate-паллет для верификации ML-DSA-65 (FIPS 204) подписей в транзакциях QXV.
Интегрирует крейт qxv-pqc в runtime.

## API

### Extrinsics

verify_transaction(origin, verifying_key: Vec<u8>, to: AccountId, amount: u128, nonce: u64, deadline: u64, signature: Vec<u8>) -> DispatchResult

verifying_key: 1952 bytes (ML-DSA-65 encoded public key)
signature: 3309 bytes (ML-DSA-65 signature)

Логика:
1. Проверка размеров verifying_key (1952) и signature (3309)
2. from_hash = blake2_256(verifying_key)
3. Построение TxPayload с domain separation (QXV-TX-v1)
4. Вызов qxv_pqc::verify(&verifying_key, &payload.signing_bytes(), &signature)
5. Emit event TransactionVerified или VerificationFailed

### Events

TransactionVerified { from, to, amount } — подпись валидна
VerificationFailed { reason: Vec<u8> } — подпись невалидна или неверные размеры

### Errors

InvalidSignature — подпись не прошла верификацию
InvalidVerifyingKey — неверный размер public key
InvalidPayload — неверный формат payload

## Интеграция в runtime

runtime/src/lib.rs:
impl pallet_pqc_verify::Config for Runtime { type RuntimeEvent = RuntimeEvent; }

construct_runtime!(pub enum Runtime { System: frame_system, PqcVerify: pallet_pqc_verify })

## Weight

verify_transaction: 100_000 units (ML-DSA-65 verification ~10ms on modern CPU)

## Dependencies

qxv-pqc (local crate)
frame-support, frame-system, sp-runtime, sp-io, sp-core (Substrate)

## Статус

Готов к интеграции. Код написан, требует Substrate runtime для компиляции.

## Следующие шаги

1. Собрать Substrate-ноду в облаке (dev-box 16 GB RAM)
2. Добавить pallet в runtime/Cargo.toml
3. Интегрировать в construct_runtime!
4. Написать integration tests с реальными ML-DSA ключами
5. Запустить тестнет с 3-5 валидаторами
