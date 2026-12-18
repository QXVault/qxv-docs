# 28. Тестирование

## 28.1. Unit-тесты (Rust)

Запуск:

~~~powershell
cargo test --workspace
~~~

Покрытие: каждая паллета, каждая схема, каждый контракт — минимум 80% по cargo-llvm-cov.

Что тестируется:
- pallet-pqc-verify: Classic, Pqc, Hybrid (обе подписи обязательны).
- pallet-qrng-consensus: commit -> reveal -> finalize; слэшинг нераскрывших.
- pallet-policy: policy_hash + кворум; PolicyQuorumFailed.
- pallet-name-registry: регистрация, обновление, Merkle root.
- pallet-commitments: used_commitments, reveal_epoch; повторное раскрытие -> reject.
- pallet-uptime-challenge: issue -> respond -> reward; 3 пропуска -> штраф.
- pallet-consensus-hardening: reorg <= 6; concentration > 45% -> warning.
- pallet-fiat-bridge: register_partner, record_fiat_tx, update_limits.
- zkvm-схемы: T1-T6 для commit-future, тесты для pqc/qrng/policy/attack-detection.
- Контракты QC20, QC721, wQXV, Clin, NameRegistry, PolicyRegistry, Commitments.

## 28.2. Integration-тесты

Запуск:

~~~powershell
cargo test --test integration
~~~

Сценарии:
- tx_flow.rs: подпись -> STARK -> блок -> финализация.
- pqc_flow.rs: Classic / PQC / Hybrid; downgrade-атака отвергается.
- qrng_flow.rs: commit -> reveal -> seed; нечестный валидатор исключается.
- policy_flow.rs: policy_hash + кворум; без кворума -> reject.
- commit_future_flow.rs: binding + Merkle + epoch; double-reveal -> reject.
- fiat_flow.rs: NFC webhook -> approved; off-ramp -> escrow -> complete/refund.

Каждый integration-тест поднимает локальную сеть из 3 нод + все сервисы через docker-compose.local.yml.

## 28.3. Attack-simulation

Запуск:

~~~powershell
cargo test --test attack-simulation
~~~

Сценарии:
- double_reveal.rs: попытка повторного раскрытия commitment -> reject.
- reorg.rs: попытка реорганизации > 6 блоков -> reject (I6).
- selfish_mining.rs: симуляция эгоистичного майнинга -> детекция (I7).
- bribery.rs: симуляция подкупа -> слэшинг + dilution (I8).
- long_range.rs: симуляция long-range атаки -> reject (weak subjectivity).
- fiat_fraud.rs: симуляция fraud в NFC -> ML-скоринг блокирует.

## 28.4. Fuzz-тесты

Запуск:

~~~powershell
cargo fuzz run fuzz_tx
cargo fuzz run fuzz_policy
cargo fuzz run fuzz_nfc
~~~

Цель: 24 часа без крэшей и без нарушения инвариантов.

Фаззим:
- Транзакции (все 19 полей, случайные комбинации).
- Политики (JSON/YAML, случайные правила).
- NFC-webhook (подмена полей, replay, подмена подписи).

## 28.5. Бенчмарки

Запуск:

~~~powershell
cargo bench
~~~

Метрики:
- TPS (без PQC / с PQC / с рекурсией).
- Размер STARK (без рекурсии / с рекурсией).
- Время верификации STARK.
- Время генерации STARK (GPU / CPU).
- Время PQC-подписи и верификации.

Ожидаемые результаты:
- TPS (без PQC): ~666.
- TPS (с PQC): ~95.
- TPS (с рекурсией + агрегацией): ~1000+.
- Размер STARK с рекурсией: ~250 КБ (постоянный).
- Верификация STARK: < 50 мс.

## 28.6. CI-интеграция (.github/workflows/ci.yml)

~~~yaml
name: CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions-rust-lang/setup-rust-toolchain@v1
      - run: cargo test --workspace
      - run: cargo clippy --workspace -- -D warnings
      - run: cargo fmt --all -- --check
      - run: cargo llvm-cov --workspace --fail-under-lines 80
~~~

## 28.7. Что проверяется на каждом PR

| Проверка | Инструмент | Блокирует merge |
|----------|-----------|-----------------|
| Unit-тесты | cargo test | Да |
| Clippy | cargo clippy | Да |
| Форматирование | cargo fmt --check | Да |
| Покрытие (>= 80%) | cargo llvm-cov | Да |
| I3, I4, I7 (формалка) | Z3 + TLA+ | Да |
| Integration (tx_flow) | cargo test --test integration | Да |
| Attack-simulation | cargo test --test attack-simulation | Да (при изменении core/zkvm) |
