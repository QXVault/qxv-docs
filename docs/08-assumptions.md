# 8. Криптографические допущения A1-A5

| # | Допущение | Формулировка | Статус |
|---|-----------|-------------|--------|
| A1 | VRF Security | NTRU-VRF: uniqueness + pseudorandomness (SIS на NTRU) + provability | NTRU-VRF, July 2026. Наша конструкция на Falcon-512, не NIST |
| A2 | Hash Resistance | Collision-resistant + preimage-resistant, 128-bit classical, 128-bit quantum | SHA-3 / Keccak |
| A3 | PQC Unforgeability | ML-DSA (FIPS 204) — final. Falcon (FIPS 206) — draft, final late 2026 / early 2027 | Production: ML-DSA; Falcon — тест/гибрид |
| A4 | STARK Soundness | error <= 2^-128, quantum-safe | — |
| A5 | Commitment Binding | C = H(...) — computationally binding | Следует из A2 |

## Dependency map

- I2 -> A2, A5
- I3 -> A1, A2, A4
- I4 -> A2, A3
- I6-I8 -> A2, A4

**Критическое правило:** Mainnet не запускается с Falcon как единственной подписью до финализации FIPS 206.
