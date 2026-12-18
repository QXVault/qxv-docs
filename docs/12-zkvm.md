# 12. Схемы zkVM

## 12.1. zkvm-pqc

**Публичные входы:** tx_hash, pubkey_hash, sig_scheme.
**Witness:** pubkey, pqc_sig, classic_sig.

~~~rust
pub fn main(public: PqcPublicInputs, witness: PqcWitness) -> bool {
    require!(sha3_256(&witness.pubkey) == public.pubkey_hash);
    match public.sig_scheme {
        SigScheme::Classic => require!(ed25519_verify(&witness.pubkey, &public.tx_hash, witness.classic_sig.unwrap())),
        SigScheme::Pqc => require!(ml_dsa_verify(&witness.pubkey, &public.tx_hash, witness.pqc_sig.unwrap())),
        SigScheme::Hybrid => {
            require!(ed25519_verify(&witness.pubkey, &public.tx_hash, witness.classic_sig.unwrap()));
            require!(ml_dsa_verify(&witness.pubkey, &public.tx_hash, witness.pqc_sig.unwrap()));
        }
    }
    true
}
~~~

**Тесты:** Classic valid, Pqc valid, Hybrid both valid, Hybrid с невалидной PQC -> false, pubkey_hash mismatch -> false.

## 12.2. zkvm-qrng

**Публичные входы:** commitments_root, reveals_root, current_epoch, validator_set_root.
**Witness:** reveals, commitments.

~~~rust
pub fn main(public: QrngPublicInputs, witness: QrngWitness) -> H256 {
    require!(merkle_root(witness.commitments) == public.commitments_root);
    require!(merkle_root(witness.reveals) == public.reveals_root);
    let mut honest_reveals = vec![];
    for (validator_id, r_i, vrf_proof) in witness.reveals {
        let commitment = witness.commitments.iter().find(|(id, _)| id == validator_id).unwrap().1;
        require!(sha3_256(&[r_i, nonce_i].concat()) == commitment);
        require!(ntru_vrf_verify(vrf_proof, r_i, public.current_epoch, validator_id));
        honest_reveals.push(r_i);
    }
    xor_all(honest_reveals)
}
~~~

**Тесты:** 3 честных -> seed = XOR; 1 нечестный -> исключается; 2 нечестных -> reject; неверный commitment -> reject.

## 12.3. zkvm-policy

**Публичные входы:** policy_hash, min_threshold, tx_payload_hash, quorum_aggregate, policy_registry_root.
**Witness:** policy_json, quorum_signatures, policy_registry.

~~~rust
pub fn main(public: PolicyPublicInputs, witness: PolicyWitness) -> bool {
    require!(sha3_256(&witness.policy_json) == public.policy_hash);
    let policy: PolicyJson = serde_json::from_slice(&witness.policy_json).unwrap();
    let policy_ok_hash = sha3_256(b"policy_ok");
    let mut valid_count = 0;
    for sig in witness.quorum_signatures {
        for (service_id, pubkey) in &witness.policy_registry {
            if ed25519_verify(pubkey, &policy_ok_hash, &sig) { valid_count += 1; break; }
        }
    }
    require!(valid_count >= public.min_threshold);
    require!(tx_payload_hash_matches_limits(&public.tx_payload_hash, &policy));
    true
}
~~~

**Тесты:** policy_hash matches + 3/5 подписей + лимиты -> true; 2/5 -> false; mismatch -> false; превышение лимита -> false.

## 12.4. zkvm-commit-future

**Публичные входы:** commitment, name_root, reveal_epoch, current_epoch, tx_hash.
**Witness:** pubkey, policy_hash, expiry, nonce, merkle_siblings, merkle_index.

~~~rust
pub fn main(public: CommitFuturePublicInputs, witness: CommitFutureWitness) -> bool {
    let c = sha3_256(&[
        &witness.pubkey,
        &witness.policy_hash.as_bytes(),
        &witness.expiry.to_le_bytes(),
        &witness.nonce.to_le_bytes()
    ].concat());
    require!(c == public.commitment);

    let leaf = sha3_256(&witness.pubkey);
    let root = compute_merkle_root(leaf, &witness.merkle_siblings, witness.merkle_index);
    require!(root == public.name_root);

    require!(public.current_epoch <= public.reveal_epoch);
    require!(public.current_epoch <= witness.expiry);
    true
}
~~~

**Coq-лемма commit_future_sound:** единственность preimage для commitment (следует из binding A5 + monotonic used_commitments).

**Тестовые векторы:**
- T1: валидный commitment, корректный Merkle path, epoch <= reveal_epoch -> true.
- T2: H(preimage) != C -> false (binding fail).
- T3: merkle_path к другому корню -> false.
- T4: current_epoch > reveal_epoch -> false.
- T5: повторное раскрытие C -> reject на уровне цепи (до STARK).
- T6: expiry < current_epoch -> false.

## 12.5. zkvm-attack-detection

**Публичные входы:** recent_blocks, current_concentration, reorg_depth, max_reorg_depth.

~~~rust
pub fn main(public: AttackDetectionPublicInputs) -> AttackSignal {
    if public.reorg_depth > public.max_reorg_depth {
        return AttackSignal::ReorgTooDeep;
    }
    if public.current_concentration > 45 {
        return AttackSignal::ConcentrationWarning;
    }
    AttackSignal::Healthy
}
~~~

## 12.6. zkvm-recursion

~~~rust
pub fn main(
    prev_stark: Vec<u8>,
    prev_public: BlockPublicInputs,
    current_tx_starks: Vec<Vec<u8>>
) -> H256 {
    require!(verify_stark(prev_stark, prev_public));
    for stark in current_tx_starks {
        require!(verify_stark(stark, ...));
    }
    compute_state_root(prev_public, current_tx_starks)
}
~~~

**Результат:** один STARK на блок, постоянный размер ~250 КБ, верификация < 50 мс.
