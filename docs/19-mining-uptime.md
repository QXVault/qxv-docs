# 19. Майнинг и Proof-of-Uptime (PoT)

## 19.1. Иерархия сети

- **ПК (QXV Vault Desktop):** полноценная нода — полная цепь, консенсус, RPC, майнинг, PoT-челленджи.
- **Мобильный (QXV Vault Mobile):** ретранслятор — smoldot light client, подключение к ПК-нодам или публичным RPC, подпись транзакций, биометрический gate.

## 19.2. Встроенный майнинг в ПК-кошелёк

- GPU-майнинг (OpenCL/CUDA) — автоопределение NVIDIA/AMD/Intel, fallback на CPU.
- Дашборд в реальном времени: хешрейт, температура, энергопотребление, доходность в QXV.
- Solo-майнинг с возможностью подключения к пулу.
- Авто-режимы: «тихий» (ограничение ресурсов), «сбалансированный», «максимальный».

### GPU-майнинг (OpenCL)

~~~rust
pub struct GpuMiner {
    context: opencl3::context::Context,
    queue: CommandQueue,
    kernel: Kernel,
}

impl GpuMiner {
    pub fn mine(&mut self, challenge: &[u8; 32], target: &[u8; 32]) -> Result<u64> {
        // 1. Загрузка challenge в GPU
        // 2. Запуск kernel: BLAKE3(challenge || nonce) < target
        // 3. Возврат найденного nonce
    }
}
~~~

### Kernel (BLAKE3, memory-hard)

~~~c
__kernel void blake3_pow(
    __global const uchar* challenge,
    __global const uchar* target,
    __global ulong* result_nonce,
    ulong start_nonce
) {
    ulong nonce = start_nonce + get_global_id(0);
    uchar input[40];
    for (int i = 0; i < 32; i++) input[i] = challenge[i];
    for (int i = 0; i < 8; i++) input[32 + i] = (nonce >> (8 * i)) & 0xFF;
    uchar hash[32];
    blake3(input, 40, hash);
    if (compare_le(hash, target)) *result_nonce = nonce;
}
~~~

**Ключевое:** memory-hard PoW (BLAKE3-based) — ASIC-устойчив, открытый reference design.

## 19.3. Proof-of-Uptime (PoT)

**Принцип:** просто «держать кошелёк открытым» — не стимул. Нужна проверяемая доступность.

| Параметр | Значение |
|----------|----------|
| Механизм | Случайные челленджи от сети -> нода отвечает подписанным uptime-proof |
| Периодичность | Каждые 6 часов (4 челленджа в сутки) |
| Вознаграждение | 0.001 QXV за каждый успешный челлендж = ~0.004 QXV/сутки |
| Штраф | Пропуск 3 челленджей подряд -> временное исключение из наград на 24 часа |
| Источник | Из пула «Валидаторы и стейкинг» (25%) |
| Минимальные требования | Uptime >= 95%, версия ноды не старше 2 мажорных релизов |

### Реализация PoT-цикла

~~~rust
pub async fn run_uptime_loop(node: Arc<Node>) {
    loop {
        // 1. Подписка на челленджи через RPC
        let challenges = node.rpc().get_pending_challenges().await?;
        for challenge in challenges {
            // 2. Подпись nonce
            let signature = node.sign(&challenge.nonce);
            // 3. Ответ
            node.rpc().respond_challenge(challenge.challenge_id, signature).await?;
        }
        tokio::time::sleep(Duration::from_secs(60)).await;
    }
}
~~~

### Паллет uptime-challenge

~~~rust
pub type Challenges<T: Config> = StorageMap<_, Blake2_128Concat, H256, UptimeChallenge>;
pub type NodeUptime<T: Config> = StorageMap<_, Blake2_128Concat, H256, u64>;
pub type MissedChallenges<T: Config> = StorageMap<_, Blake2_128Concat, H256, u8>;

pub fn issue_challenge(origin, node_id: H256) -> DispatchResult;
pub fn respond_challenge(origin, challenge_id: H256, signature: Vec<u8>) -> DispatchResult;
pub fn reward_uptime(origin, node_id: H256) -> DispatchResult;
~~~

**Логика:** каждые 6 часов — выбор случайной ноды (QRNG) -> челлендж -> ответ в течение часа -> 0.001 QXV. Пропуск 3 подряд -> исключение на 24 часа.

## 19.4. Экономика PoT

| Параметр | Значение |
|----------|----------|
| Награда за челлендж | 0.001 QXV |
| Челленджей в сутки | 4 |
| Награда в сутки на ноду | 0.004 QXV |
| 100 000 нод x 0.004 | 400 QXV/сутки |
| Годовая эмиссия PoT | ~0.146 млн QXV |
| Доля от эмиссии стейкинга | ~0.6% |

**Вывод:** стимул достаточен для удержания нод, но не раздувает эмиссию.

## 19.5. Проверка reachability

| Статус | UI | PoT |
|--------|-----|-----|
| Public | Нода доступна из интернета | 0.004 QXV/сутки |
| Relayed | Через relay (~100 мс) | 0.004 QXV (relay получает 20%) |
| Private | Не доступна | 0 QXV/сутки |

**Если Private:** кошелёк предлагает:
1. Включить UPnP (автоматически).
2. Подключиться через relay (бесплатно до 1 ГБ/мес, далее — премиум).
3. Открыть порт 30333 вручную (инструкция для роутера).

## 19.6. Sybil-защита

Регистрация ноды требует:
1. PQC-ключ.
2. register_node on-chain (extrinsic).
3. Стейк минимум 1000 QXV (возвращается при выходе).

10 000 фейковых нод = 10 млн QXV в стейке — дорого.
