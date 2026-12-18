# 14. Формат транзакции и порядок верификации

## 14.1. 19 полей транзакции

| # | Поле | Тип | Обязательность | Назначение |
|---|------|-----|----------------|------------|
| 1 | version | u8 | Да | Версия формата (2) |
| 2 | from / to | @name \| address | Да | Отправитель / получатель |
| 3 | amount | u128 | Да | Сумма в attoQXV |
| 4 | token | TokenRef | Да | QXV / wQXV / QC20 |
| 5 | nonce | u64 | Да | Защита от replay |
| 6 | timestamp | u64 | Да | Unix-время |
| 7 | sig_scheme | enum | Да | Classic / PQC / Hybrid |
| 8 | pqc_sig / classic_sig | bytes | По схеме | Hybrid: обе обязательны |
| 9 | commitment | bytes32 | Для commit-to-future | H(pubkey \|\| policy_hash \|\| expiry \|\| nonce) |
| 10 | merkle_path | MerklePath | При commitment != 0 | Путь к @name-корню |
| 11 | reveal_epoch | u64 | При commitment != 0 | Эпоха раскрытия |
| 12 | policy_hash | bytes32 | Для tx ИИ-агента | H(policy) |
| 13 | policy_quorum_signatures | bytes[] | При policy_hash != 0 | Подписи кворума |
| 14 | policy_min_threshold | u8 | При policy_hash != 0 | Например, 3 |
| 15 | agent_id | bytes32 | Опц. | ID агента |
| 16 | memo | bytes | Опц. | Приватная заметка |
| 17 | stark_proof | bytes | Да | STARK всей tx |
| 18 | biometric_attestation | bytes | Опц. | HMAC-SHA256 от Secure Enclave/TPM (для tx выше порога) |

## 14.2. Порядок верификации (критичен)

~~~rust
pub fn verify_transaction(tx: &Transaction, state: &State) -> Result<(), TxError> {
    // 1. Version
    ensure!(tx.version == 2, TxError::UnsupportedVersion);

    // 2. Nonce
    let last_nonce = state.nonces.get(&tx.from).unwrap_or(0);
    ensure!(tx.nonce > last_nonce, TxError::Replay);

    // 3. Commitment not used (КРИТИЧНО: до подписи!)
    if let Some(c) = tx.commitment {
        ensure!(!state.used_commitments.contains_key(&c), TxError::CommitmentAlreadyUsed);
        ensure!(state.current_epoch <= tx.reveal_epoch.unwrap(), TxError::RevealExpired);
    }

    // 4. Merkle path
    if let Some(path) = &tx.merkle_path {
        ensure!(verify_merkle_path(&tx.from, path, state.name_merkle_root), TxError::InvalidMerklePath);
    }

    // 5. PQC/Classic/Hybrid подпись
    verify_signature(tx, state)?;

    // 6. Biometric attestation (если требуется)
    if requires_biometric(tx) {
        ensure!(verify_biometric_attestation(tx.biometric_attestation.as_ref().unwrap(), tx), TxError::InvalidBiometric);
    }

    // 7. Policy hash
    if let Some(ph) = tx.policy_hash {
        ensure!(state.policies.contains_key(&ph), TxError::PolicyNotFound);
    }

    // 8. Quorum
    if tx.policy_min_threshold.is_some() {
        ensure!(count_valid_quorum_sigs(&tx.policy_quorum_signatures, state) >= tx.policy_min_threshold.unwrap(), TxError::InsufficientQuorum);
    }

    // 9. Limits
    if let Some(ph) = tx.policy_hash {
        let policy = state.policies.get(&ph).unwrap();
        ensure!(tx.amount <= policy.max_amount_per_tx, TxError::PolicyLimitExceeded);
    }

    // 10. Balance
    ensure!(state.balances.get(&tx.from).unwrap_or(0) >= tx.amount, TxError::InsufficientBalance);

    // 11. STARK
    ensure!(verify_stark(&tx.stark_proof, tx), TxError::InvalidSTARK);

    Ok(())
}
~~~

**Шаги 3-4 выполняются ДО проверки подписи.** Это закрывает double-reveal с валидной подписью. Нарушение порядка — уязвимость.

## 14.3. Biometric attestation

~~~rust
pub struct BiometricAttestation {
    pub device_id: H256,
    pub nonce: H256,
    pub timestamp: u64,
    pub hmac: [u8; 32], // HMAC-SHA256(device_key, nonce || tx_hash || timestamp)
}
~~~

**Проверка:**
1. device_id зарегистрирован у пользователя.
2. timestamp в пределах 5 минут от tx.timestamp.
3. nonce не использован (хранится в used_nonces).
4. hmac валиден под device_key.

**Где хранится device_key:** Secure Enclave (iOS) / StrongBox (Android) / TPM 2.0 (Windows). Наружу выходит только hmac.

## 14.4. Приватность

- policy — off-chain.
- policy_hash — on-chain.
- preimage — никогда не публикуется.
- STARK не раздувается: публичные входы схемы zkvm-policy — 4 поля фиксированного размера.
