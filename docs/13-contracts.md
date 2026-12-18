# 13. Смарт-контракты (QC-Solidity)

## 13.1. QC20.sol — стандарт токена

~~~solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

contract QC20 {
    string public name;
    string public symbol;
    uint8 public decimals = 18;
    uint256 public totalSupply;
    mapping(address => uint256) public balanceOf;
    mapping(address => mapping(address => uint256)) public allowance;
    mapping(bytes32 => bool) public usedSignatures;

    event Transfer(address indexed from, address indexed to, uint256 value, bytes32 pqcSigHash);

    constructor(string memory _name, string memory _symbol, uint256 _totalSupply) {
        name = _name;
        symbol = _symbol;
        totalSupply = _totalSupply;
        balanceOf[msg.sender] = _totalSupply;
    }

    function transfer(address to, uint256 value, bytes calldata pqcSig) external returns (bool) {
        bytes32 sigHash = keccak256(pqcSig);
        require(!usedSignatures[sigHash], "QC20: signature reused");
        require(verifyPqcSig(msg.sender, to, value, pqcSig), "QC20: invalid PQC sig");
        usedSignatures[sigHash] = true;
        balanceOf[msg.sender] -= value;
        balanceOf[to] += value;
        emit Transfer(msg.sender, to, value, sigHash);
        return true;
    }

    function verifyPqcSig(address from, address to, uint256 value, bytes calldata sig) internal view returns (bool) {
        bytes memory input = abi.encode(from, to, value, sig);
        (bool success, bytes memory result) = address(0x0A).staticcall(input); // zkVM precompile
        return success && abi.decode(result, (bool));
    }
}
~~~

## 13.2. QC721.sol — NFT с провенансом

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

## 13.3. wQXV.sol — обёрнутые активы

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

## 13.4. Clin.sol — шаблон «квантового клина»

~~~solidity
contract Clin {
    address public creator;
    string public name;
    string public symbol;
    uint256 public totalSupply;
    bytes32 public auditHash;
    mapping(address => uint256) public balanceOf;

    constructor(string memory _name, string memory _symbol, uint256 _totalSupply, bytes32 _auditHash) {
        require(_auditHash != bytes32(0), "Clin: audit required");
        creator = msg.sender;
        name = _name;
        symbol = _symbol;
        totalSupply = _totalSupply;
        auditHash = _auditHash;
        balanceOf[msg.sender] = _totalSupply;
    }

    function mint(address to, uint256 amount, bytes32 newAuditHash) external {
        require(msg.sender == creator, "Clin: not creator");
        auditHash = newAuditHash;
        totalSupply += amount;
        balanceOf[to] += amount;
    }
}
~~~

## 13.5. NameRegistry.sol — реестр @name

~~~solidity
contract NameRegistry {
    struct NameRecord {
        address owner;
        bytes32 phoneHash;
        bytes32 merkleLeaf;
        uint64 registeredAt;
    }

    mapping(bytes32 => NameRecord) public names;
    mapping(bytes32 => bytes32) public phoneToName;
    bytes32 public merkleRoot;

    event NameRegistered(bytes32 indexed nameHash, address indexed owner, bytes32 merkleLeaf);
    event PhoneVerified(bytes32 indexed nameHash, bytes32 phoneHash);

    function registerName(bytes32 nameHash, bytes32 phoneHash, bytes32 merkleLeaf) external {
        require(names[nameHash].owner == address(0), "NameRegistry: taken");
        require(phoneToName[phoneHash] == bytes32(0), "NameRegistry: phone taken");
        names[nameHash] = NameRecord(msg.sender, phoneHash, merkleLeaf, uint64(block.timestamp));
        phoneToName[phoneHash] = nameHash;
        _updateMerkleRoot();
        emit NameRegistered(nameHash, msg.sender, merkleLeaf);
    }

    function _updateMerkleRoot() internal { /* инкрементальное обновление */ }
}
~~~

## 13.6. PolicyRegistry.sol и Commitments.sol

~~~solidity
contract PolicyRegistry {
    mapping(bytes32 => bytes32) public policyOwner; // policy_hash -> @name hash
    mapping(bytes32 => uint8) public minThreshold;  // policy_hash -> threshold
    mapping(bytes32 => bool) public policyActive;

    function registerPolicy(bytes32 policyHash, bytes32 ownerName, uint8 threshold) external {
        require(!policyActive[policyHash], "Policy: exists");
        policyOwner[policyHash] = ownerName;
        minThreshold[policyHash] = threshold;
        policyActive[policyHash] = true;
    }
}

contract Commitments {
    mapping(bytes32 => bool) public usedCommitments;
    mapping(bytes32 => uint64) public revealEpoch;

    function publishCommitment(bytes32 commitment, uint64 epoch) external {
        require(revealEpoch[commitment] == 0, "Commitment: exists");
        revealEpoch[commitment] = epoch;
    }

    function markUsed(bytes32 commitment, uint64 currentEpoch) external {
        require(!usedCommitments[commitment], "Commitment: already used");
        require(currentEpoch <= revealEpoch[commitment], "Commitment: expired");
        usedCommitments[commitment] = true;
    }
}
~~~
