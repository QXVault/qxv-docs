# 6. P2P-сеть

## Стек libp2p

| Компонент | Что |
|-----------|-----|
| Transport | TCP + QUIC + WebSocket |
| Encryption | Noise XX + ML-KEM |
| Multiplexing | Yamux |
| Discovery | Kademlia DHT + mDNS + bootstrap |
| NAT | UPnP + dcutr + relay |

## Три уровня обнаружения

1. **Bootstrap** — 4-6 нод в разных геозонах, uptime 99.9%.
2. **Kademlia DHT** — k=20, 20-50 пиров за 30-60 сек.
3. **mDNS** — `_qxv-node._tcp.local` для локальной сети.

## NAT traversal

- UPnP / NAT-PMP — автопроброс порта 30333.
- Hole punching (dcutr) — для не-симметричного NAT.
- Relay — CGNAT, строгий файрвол. Задержка ~50-100 мс, relay получает 20% PoT.

## Reachability

| Статус | UI | PoT |
|--------|-----|-----|
| Public | Нода доступна | 0.004 QXV/сутки |
| Relayed | Через relay (~100 мс) | 0.004 QXV (relay 20%) |
| Private | Не доступна | 0 |

## Sybil-защита

Регистрация ноды: PQC-ключ + register_node on-chain + стейк 1000 QXV.

## Как телефон находит ПК

1. **Локально:** mDNS + QR-пейринг (qxv://pair?peer=...&token=one-time, токен 5 мин).
2. **Удалённо:** сохранённый адрес -> hole punching / relay.
3. **ПК выключен:** публичный RPC (/dns4/rpc1.qxv.network/tcp/443/wss/...), опция Tor.
4. **Нет сети:** оффлайн-очередь, отправится при появлении связи.

smoldot верифицирует GRANDPA — доверие к ноде не требуется.

## Алгоритм подключения телефона

1. mDNS (local) -> trusted node?
2. Trusted nodes (from QR) -> ping -> connect
3. Relay for own node -> ping -> connect
4. Public RPC -> ping -> connect
5. Offline queue

## Приватность

| Тип ноды | Видит IP | Видит адреса | Доверие |
|----------|----------|--------------|---------|
| Своя ПК локально | Нет | Да | Полное |
| Своя ПК relay | IP relay | Да | Полное |
| Публичный RPC | Да | Да | Криптографическое |
| RPC + Tor | Нет | Да | Криптографическое + анонимность |
