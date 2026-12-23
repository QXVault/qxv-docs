# 7. Формальные инварианты I1-I8

| # | Инвариант | Формулировка | Инструмент | Тип |
|---|-----------|-------------|------------|-----|
| I1 | Сохранение баланса | Sum(входов) = Sum(выходов) + burn | TLA+ / Apalache | Тяжёлый |
| I2 | Нераскрытие + одноразовость | Cardinality({r: Reveal(C,r,e) AND Accepted}) <= 1 AND preimage(k) not in OnChainData(b) AND (e > reveal_epoch(C) -> rejected) | Coq / Lean | Тяжёлый |
| I3 | Непредсказуемость seed | P(predict seed) <= 2^-256 при NTRU-VRF | TLA+ + Z3 | Быстрый |
| I4 | Необходимость policy | tx_agent valid -> policy_ok AND Merkle_path valid | Z3 (SMT) | Быстрый |
| I5 | Финализация | finalized by GRANDPA -> STARK verified AND 2/3+ подписей | TLA+ / Apalache | Тяжёлый |
| I6 | Устойчивость к реорганизации | depth(reorg) <= max_reorg_depth AND finalized -> never reorged | TLA+ / Apalache | Тяжёлый |
| I7 | Обнаружение концентрации | concentration > 45% -> warning_emitted | Z3 + property-based | Быстрый |
| I8 | Невыгодность подкупа | bribe_reward < slashed_stake + reputation_loss | Z3 + game-theoretic | Средний |

## CI-интеграция

| Проверка | Когда | Блокирует merge |
|----------|-------|-----------------|
| I3, I4, I7 | Каждый PR (<=10 сек) | Да |
| I1, I2, I5, I6, I8 | Изменения zkVM / core / policy | Да |
| Полный прогон | Nightly | Нет (отчёт) |

## Статус (2026-12-23)

| # | Статус | Что |
|---|--------|-----|
| I1 | 🟢 bounded OK | Apalache 0.62.4, `--length=3` → `NoError`. Bounded check, не unbounded |
| I2 | 🟡 skeleton | Coq — скелет, не `Qed` |
| I3 | 🟡 model | TLA+ — модель написана, прогон не выполнен |
| I4 | 🟢 proven | Z3 — `unsat` |
| I5 | 🟡 model | TLA+ — модель написана, прогон не выполнен |
| I6 | 🟡 model | TLA+ — модель написана, прогон не выполнен |
| I7 | 🟢 proven | Z3 — `unsat` |
| I8 | 🟢 proven | Z3 — `unsat` |

Легенда: 🟢 proven/bounded · 🟡 модель/скелет · 🔴 отсутствует
