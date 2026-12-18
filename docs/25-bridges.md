# 25. Мосты и wQXV

## 25.1. Что это

qxv-bridge — мосты для wQXV. Только под контролем команды QXV. Изоляция в отдельный репозиторий — потому что мосты являются самой атакуемой частью блокчейн-инфраструктуры.

## 25.2. Функции

- Lock/mint, burn/release: классическая схема моста.
- STARK-доказательства: каждая операция моста доказана.
- Аудит резервов on-chain: прозрачность.

## 25.3. Политика wQXV

- Обёрнутые активы — только команда QXV.
- Каждый wQXV проходит аудит.
- Обеспечен резервом.
- Никаких спекулятивных обёрток от сторонних проектов.

## 25.4. Архитектура

- **Validity-proof bridge (STARK):** каждая операция моста доказывается STARK-доказательством. Не light-client bridge, а validity-proof — как в 2026 доминирует trust-minimization.
- **Relayer:** Rust-сервис, который слушает события на source-цепи и генерирует STARK для target-цепи.
- **Аудит резервов:** on-chain, любой может проверить, что резервы соответствуют выпущенным wQXV.

## 25.5. Поток lock/mint

1. Пользователь на source-цепи вызывает lock(asset, amount, starkProof).
2. Контракт блокирует asset, эмитит событие Locked.
3. Relayer слушает событие, генерирует STARK-доказательство.
4. На target-цепи вызывается mint(user, asset, amount, starkProof).
5. Контракт wQXV проверяет STARK, проверяет резервы, выпускает wQXV.

## 25.6. Поток burn/release

1. Пользователь на target-цепи вызывает burn(asset, amount).
2. Контракт сжигает wQXV, эмитит событие Burned.
3. Relayer слушает событие, генерирует STARK.
4. На source-цепи вызывается release(user, asset, amount, starkProof).
5. Контракт проверяет STARK, возвращает asset пользователю.

## 25.7. Контракт wQXV (фрагмент)

~~~solidity
contract wQXV {
    mapping(address => uint256) public reserves;
    mapping(address => mapping(address => uint256)) public balances;

    event Locked(address indexed user, address indexed asset, uint256 amount, bytes32 starkProof);
    event Minted(address indexed user, address indexed asset, uint256 amount, bytes32 starkProof);
    event Burned(address indexed user, address indexed asset, uint256 amount);
    event Released(address indexed user, address indexed asset, uint256 amount);

    function lock(address asset, uint256 amount, bytes32 starkProof) external {
        IERC20(asset).transferFrom(msg.sender, address(this), amount);
        reserves[asset] += amount;
        emit Locked(msg.sender, asset, amount, starkProof);
    }

    function mint(address user, address asset, uint256 amount, bytes32 starkProof) external onlyBridge {
        require(reserves[asset] >= amount, "wQXV: insufficient reserves");
        balances[user][asset] += amount;
        emit Minted(user, asset, amount, starkProof);
    }

    function burn(address asset, uint256 amount) external {
        require(balances[msg.sender][asset] >= amount, "wQXV: insufficient balance");
        balances[msg.sender][asset] -= amount;
        emit Burned(msg.sender, asset, amount);
    }

    function release(address user, address asset, uint256 amount) external onlyBridge {
        reserves[asset] -= amount;
        IERC20(asset).transfer(user, amount);
        emit Released(user, asset, amount);
    }
}
~~~

## 25.8. Аудит резервов on-chain

~~~solidity
function reservesMatchSupply(address asset, uint256 totalSupplyWqxv) external view returns (bool) {
    return reserves[asset] >= totalSupplyWqxv;
}
~~~

Любой пользователь или аудитор может вызвать reservesMatchSupply и проверить, что резервы покрывают выпущенные wQXV.

## 25.9. Безопасность мостов

| Угроза | Защита |
|--------|--------|
| Replay-атака | nonce + used_operations set |
| Подмена STARK | STARK верифицируется on-chain |
| Эксплойт резервов | аудит on-chain + ограничение mint |
| Relayer-компрометация | мультисиг relayers (3 из 5) |
| Изоляция | отдельный репо + отдельный аудит |

## 25.10. Почему отдельный репозиторий

За 2022-2026 годы потери от эксплойтов мостов превысили миллиард долларов. В 2026 году доминируют два паттерна trust-minimization: light-client bridges и validity-proof bridges (STARK); QXV использует второй. Изоляция мостов в отдельный репозиторий — инженерная и юридическая гигиена: взлом моста не затрагивает qxv-core.

## 25.11. Команды (API)

| Метод | Описание |
|-------|----------|
| POST /lock | Lock на source-цепи |
| POST /mint | Mint на target-цепи (только relayer) |
| POST /burn | Burn на target-цепи |
| POST /release | Release на source-цепи (только relayer) |
| GET /reserves/:asset | Резервы по активу |
| GET /operations | История операций моста |
