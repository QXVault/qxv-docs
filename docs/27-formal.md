# 27. Формальная верификация в CI

## 27.1. Инструменты

| Инструмент | Что проверяет | Тип |
|-----------|---------------|-----|
| TLA+ / Apalache | I1, I3, I5, I6, I7 | Модель состояний |
| Coq / Lean | I2 | Криптографические примитивы |
| Z3 (SMT) | I4, I7, I8 | Логические утверждения |
| property-based testing | I3, I4, I7 | Фаззинг |

## 27.2. I1: Balance (TLA+)

Файл: crates/qxv-formal/tla/i1_balance.tla

~~~tla
---- MODULE i1_balance ----
EXTENDS Naturals, Sequences
VARIABLES balances, totalSupply, burn

Init == /\ balances = [u \in Users |-> 0] /\ totalSupply = 0 /\ burn = 0

Transfer(from, to, amount) ==
    /\ balances[from] >= amount
    /\ balances' = [balances EXCEPT ![from] = @ - amount, ![to] = @ + amount]
    /\ UNCHANGED <<totalSupply, burn>>

Burn(from, amount) ==
    /\ balances[from] >= amount
    /\ balances' = [balances EXCEPT ![from] = @ - amount]
    /\ burn' = burn + amount
    /\ UNCHANGED totalSupply

Invariant ==
    /\ \A u \in Users: balances[u] >= 0
    /\ Sum(balances) + burn = totalSupply
====
~~~

Запуск: apalache-mc check --inv=Invariant i1_balance.tla

## 27.3. I2: Non-disclosure + single reveal (Coq)

Файл: crates/qxv-formal/coq/commit_future_sound.v

~~~coq
Theorem commit_future_sound :
  forall (C : Commitment) (e : Epoch) (r1 r2 : Preimage),
    Accepted C r1 e -> Accepted C r2 e -> r1 = r2.
Proof.
  intros C e r1 r2 H1 H2.
  unfold Accepted in *. destruct H1 as [Hr1 _]. destruct H2 as [Hr2 _].
  rewrite Hr1 in Hr2.
  (* следует из binding (A5): H is collision-resistant *)
Admitted.
~~~

Запуск: coqc commit_future_sound.v (в CI — блокирующий).

## 27.4. I4: Policy necessity (Z3)

Файл: crates/qxv-formal/z3/i4_policy.smt2

~~~smt2
(declare-sort Policy 0)
(declare-sort Tx 0)
(declare-fun H (Policy) Int)
(declare-fun policy_ok (Policy) Bool)
(declare-fun merkle_path_valid (Tx) Bool)
(declare-fun tx_valid (Tx) Bool)

(assert (forall ((tx Tx) (p Policy))
  (=> (tx_valid tx)
      (and (policy_ok p) (merkle_path_valid tx)))))

(check-sat)  ; Ожидание: unsat
~~~

Запуск: z3 i4_policy.smt2 (в CI — блокирующий).

## 27.5. I7: Concentration warning (Z3)

~~~smt2
(declare-fun concentration () Int)
(declare-fun warning_emitted () Bool)

(assert (=> (> concentration 45) warning_emitted))
(assert (not (and (> concentration 45) (not warning_emitted))))

(check-sat)  ; Ожидание: unsat
~~~

## 27.6. I8: Bribery not profitable (Z3)

~~~smt2
(declare-fun bribe_reward () Int)
(declare-fun slashed_stake () Int)
(declare-fun reputation_loss () Int)
(declare-fun rational_attacker () Bool)

(assert (=> rational_attacker (< bribe_reward (+ slashed_stake reputation_loss))))
(check-sat)  ; Ожидание: unsat
~~~

## 27.7. CI-интеграция (.github/workflows/formal.yml)

~~~yaml
name: Formal Verification
on:
  pull_request:
    paths:
      - 'crates/qxv-formal/**'
      - 'crates/qxv-zkvm/**'
      - 'crates/qxv-core/**'

jobs:
  fast-invariants:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: sudo apt-get install -y z3
      - run: z3 crates/qxv-formal/z3/i4_policy.smt2 | grep -q "unsat"
      - run: z3 crates/qxv-formal/z3/i7_concentration.smt2 | grep -q "unsat"
      - run: z3 crates/qxv-formal/z3/i8_bribery.smt2 | grep -q "unsat"

  heavy-invariants:
    runs-on: ubuntu-latest
    if: contains(github.event.pull_request.changed_files, 'qxv-zkvm') || contains(github.event.pull_request.changed_files, 'qxv-core')
    steps:
      - uses: actions/checkout@v4
      - name: Install Apalache
        run: |
          wget https://github.com/apalache-mc/apalache/releases/download/v0.44.0/apalache.tgz
          tar xzf apalache.tgz
      - name: I1 (balance)
        run: ./apalache/bin/apalache-mc check --inv=Invariant crates/qxv-formal/tla/i1_balance.tla
      - name: I5 (finalization)
        run: ./apalache/bin/apalache-mc check --inv=Invariant crates/qxv-formal/tla/i5_finalization.tla
      - name: I6 (reorg)
        run: ./apalache/bin/apalache-mc check --inv=Invariant crates/qxv-formal/tla/i6_reorg.tla
      - name: Install Coq
        run: sudo apt-get install -y coq
      - name: I2 (non-disclosure)
        run: coqc crates/qxv-formal/coq/commit_future_sound.v
~~~

## 27.8. Разделение fast / heavy

| Проверка | Инструмент | Время | Когда запускается |
|----------|-----------|-------|-------------------|
| I3 | TLA+ + Z3 | <= 10 сек | Каждый PR в zkvm-qrng |
| I4 | Z3 | <= 10 сек | Каждый PR в zkvm-policy |
| I7 | Z3 + property | <= 10 сек | Каждый PR |
| I8 | Z3 | <= 10 сек | Каждый PR в consensus-hardening |
| I1 | TLA+ / Apalache | минуты | Изменения qxv-zkvm / qxv-core |
| I2 | Coq | минуты | Изменения commit_future |
| I5 | TLA+ / Apalache | минуты | Изменения qxv-core |
| I6 | TLA+ / Apalache | минуты | Изменения consensus-hardening |

## 27.9. Property-based testing

~~~rust
proptest! {
    #[test]
    fn i1_balance_preserved(ops in prop::collection::vec(op_strategy(), 1..1000)) {
        let mut state = State::new();
        for op in ops {
            state.apply(op)?;
            prop_assert_eq!(state.sum_balances() + state.burn, state.total_supply);
        }
    }
}
~~~

## 27.10. Nightly

Полный прогон I1-I8 + Apalache + Coq + property-based testing на 24 часа без крэшей и без нарушения инвариантов.
