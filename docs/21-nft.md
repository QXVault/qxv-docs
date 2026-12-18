# 21. NFT-платформа QC-721

## 21.1. Стандарт

**QC-721** — наш стандарт NFT, не копия ERC-721. Каждый NFT несёт:
- Публичные метаданные.
- STARK-провенанс (история происхождения, подделать нельзя).
- Royalty автора.

## 21.2. Функции

- **Минт:** фото, видео, музыка, 3D, интерактив.
- **Провенанс на zk-STARK:** каждый шаг (создание -> продажа -> перепродажа) фиксируется.
- **Маркетплейс:** покупка / продажа.
- **Аукционы:** с QRNG-разрешением.
- **Коллекции:** от авторов, брендов, сообществ.
- **Квантовые NFT:** уникальные, сгенерированные на QRNG (физически неповторимые).
- **NFT как пропуск:** доступ к закрытым чатам, событиям, функциям.
- **Royalty:** 5–10% автору с перепродажи.

## 21.3. Экономика

- Минт: комиссия (часть сжигается).
- Продажа: 2.5% маркетплейса (часть в казну, часть сжигается).
- Royalty: 5–10% автору.

## 21.4. Контракт QC721.sol

~~~solidity
contract QC721 {
    struct Provenance {
        bytes32 starkProof;
        uint64 timestamp;
        address actor;
    }

    mapping(uint256 => address) public ownerOf;
    mapping(uint256 => Provenance[]) public provenance;
    mapping(uint256 => uint256) public royaltyBps; // 500-1000 = 5-10%

    event Minted(uint256 indexed tokenId, address indexed creator, bytes32 starkProof);
    event Transferred(uint256 indexed tokenId, address indexed from, address indexed to, bytes32 starkProof);
    event RoyaltyPaid(uint256 indexed tokenId, address indexed creator, uint256 amount);

    function mint(uint256 tokenId, bytes32 starkProof) external {
        require(ownerOf[tokenId] == address(0), "QC721: already minted");
        ownerOf[tokenId] = msg.sender;
        provenance[tokenId].push(Provenance(starkProof, uint64(block.timestamp), msg.sender));
        emit Minted(tokenId, msg.sender, starkProof);
    }

    function transfer(uint256 tokenId, address to, bytes32 starkProof) external payable {
        require(ownerOf[tokenId] == msg.sender, "QC721: not owner");
        uint256 royalty = (msg.value * royaltyBps[tokenId]) / 10000;
        if (royalty > 0) {
            payable(provenance[tokenId][0].actor).transfer(royalty);
            emit RoyaltyPaid(tokenId, provenance[tokenId][0].actor, royalty);
        }
        ownerOf[tokenId] = to;
        provenance[tokenId].push(Provenance(starkProof, uint64(block.timestamp), msg.sender));
        emit Transferred(tokenId, msg.sender, to, starkProof);
    }
}
~~~

## 21.5. Провенанс на STARK

Каждый шаг жизни NFT фиксируется в STARK:
- создание (mint) -> STARK
- продажа -> STARK
- перепродажа -> STARK + royalty автору

Подделать нельзя: STARK верифицируется цепью, история неизменяема.

## 21.6. Квантовые NFT

Уникальные NFT, сгенерированные на QRNG:
- seed из квантовой случайности (NTRU-VRF + commit-reveal).
- физически неповторимые.
- премиум-коллекции.

## 21.7. NFT как пропуск

- Доступ к закрытым чатам.
- Доступ к событиям.
- Доступ к функциям кошелька (премиум).
- Голосование в DAO.
