# 18. Безопасность кошелька (L1-L2-L3)

## 18.1. Трёхуровневая система подтверждения

| Уровень | Что проверяется | Механизм | Когда применяется |
|---------|----------------|----------|-------------------|
| L1: Идентификация | «Кому» и «сколько» | @name + телефон + сумма | Всегда |
| L2: Физическое присутствие | «Это владелец» | Биометрия / пароль устройства (PAM / OS API) | Все tx выше порога (по умолчанию 0.01 QXV) |
| L3: Явное намерение | «Я понимаю, что делаю» | Экран подтверждения с крупным текстом + кнопка | Все голосовые; опционально для крупных сумм |

**Ключевые правила:**
- Голос никогда не является единственным подтверждением. Голос — ввод, не авторизация.
- @мама — метка в адресной книге, привязанная к конкретному @name или адресу. Система не ищет «@мама» в глобальном реестре.
- Биометрия хранится в Secure Enclave (iOS) / StrongBox (Android) / TPM 2.0 (Windows). Наружу — только HMAC-SHA256.
- Sudo-режим для критических операций — через OS-специфичный API (PAM / LocalAuthentication / Windows Hello).

## 18.2. Псевдокод confirm_transaction

~~~rust
pub async fn confirm_transaction(tx: &Transaction) -> Result<BiometricAttestation> {
    // L1: Идентификация (уже есть: from, to, amount)

    // L2: Физическое присутствие
    let biometric_ok = match platform() {
        Platform::Windows => tpm::verify_biometric().await?,
        Platform::MacOS => secure_enclave::verify_biometric().await?,
        Platform::Linux => tpm::verify_biometric().await?,
    };
    if !biometric_ok {
        return Err(Error::BiometricFailed);
    }

    // L3: Явное намерение
    if tx.is_voice_initiated() || tx.amount > THRESHOLD {
        let confirmed = ui::show_confirm_screen(&format!(
            "Отправить {} {} @{}?",
            tx.amount, tx.token, tx.to
        )).await?;
        if !confirmed {
            return Err(Error::UserCancelled);
        }
    }

    let nonce = random_nonce();
    let hmac = compute_hmac(&device_key(), &nonce, &tx.hash(), now());
    Ok(BiometricAttestation { device_id: device_id(), nonce, timestamp: now(), hmac })
}
~~~

## 18.3. Secure Enclave / TPM / StrongBox

~~~rust
// Windows/Linux TPM 2.0
pub fn verify_biometric() -> Result<bool> {
    let tpm = tss_esapi::Context::new()?;
    let pin = ui::request_pin().await?;
    let sealed = tpm.unseal(SEALED_BIOMETRIC_KEY)?;
    Ok(constant_time_eq(&sealed, &pin))
}

// macOS Secure Enclave
pub fn verify_biometric() -> Result<bool> {
    let context = LAContext::new();
    context.canEvaluatePolicy(LAPolicy::DeviceOwnerAuthenticationWithBiometrics)
}
~~~

Android StrongBox — через JNI: `KeyStore.getInstance("AndroidKeyStore")`, `setUserAuthenticationRequired(true)`.

## 18.4. Sudo-режим

~~~rust
pub async fn sudo_confirm(operation: &str) -> Result<()> {
    match platform() {
        Platform::Windows => windows_hello::verify().await?,
        Platform::MacOS => local_authentication::verify().await?,
        Platform::Linux => pam::authenticate(&current_user(), &ui::request_password().await?).await?,
    }
    Ok(())
}
~~~

**Когда применяется:** крупная сумма, смена @name, восстановление доступа, изменение лимитов.

## 18.5. Проверка biometric_attestation

~~~rust
pub fn verify_biometric_attestation(att: &BiometricAttestation, tx: &Transaction) -> bool {
    // 1. device_id зарегистрирован у пользователя
    if !state.devices.contains(&att.device_id, &tx.from) { return false; }

    // 2. timestamp в пределах 5 минут
    if (now() - att.timestamp) > 300 { return false; }

    // 3. nonce не использован
    if state.used_nonces.contains(&att.nonce) { return false; }

    // 4. hmac валиден
    let expected = compute_hmac(&device_key(&att.device_id), &att.nonce, &tx.hash(), att.timestamp);
    constant_time_eq(&expected, &att.hmac)
}
~~~
