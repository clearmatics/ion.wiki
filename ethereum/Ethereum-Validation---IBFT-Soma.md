# IBFT Soma
The Ion interoperability framework uses modular validation to allow interoperability with blockchains of any consensus protocol. For the Ion Stage 2 Phase 1 release a validation module implementation using Clique Proof of Authority was used. This document describes the design of that specific contract.

A sequence diagram for the Clique Proof of Authority validation module is given below:

![PlantUML Model](https://raw.githubusercontent.com/wiki/clearmatics/ion/images/validation-clique-flow.png)

#### Clique Validation Contract
```
pragma solidity ^0.4.23;

import "../libraries/ECVerify.sol";
import "../libraries/RLP.sol";
import "../libraries/SolidityUtils.sol";
import "../IonCompatible.sol";
import "../storage/BlockStore.sol";

contract Clique is IonCompatible {
    using RLP for RLP.RLPItem;
    using RLP for RLP.Iterator;
    using RLP for bytes;

    struct BlockHeader {
        uint256 blockNumber;
	bytes32 blockHash;
	bytes32 prevBlockHash;
        bytes32 txRootHash;
        bytes32 receiptRootHash;
	}

    struct Metadata {
        address[] validators;
        mapping (address => bool) m_validators;
        mapping (address => uint256) m_proposals;
        uint256 threshold;
    }

    event GenesisCreated(bytes32 chainId, bytes32 blockHash);
    event BlockSubmitted(bytes32 chainId, bytes32 blockHash);

    modifier onlyRegisteredChains(bytes32 _id) {
        require(chains[_id], "Chain is not registered");
        _;
    }

    mapping (bytes32 => bool) public chains;
    mapping (bytes32 => mapping (bytes32 => bool)) public m_blockhashes;
    mapping (bytes32 => mapping (bytes32 => BlockHeader)) public m_blockheaders;
    mapping (bytes32 => mapping (bytes32 => Metadata)) public m_blockmetadata;
    mapping (bytes32 => bytes32[]) public heads;

	constructor (address _ionAddr) IonCompatible(_ionAddr) public {}

/* =====================================================================================================================

        Public Functions

   =====================================================================================================================
*/
    function register() public returns (bool) {
        ion.registerValidationModule();
        return true;
    }

    function RegisterChain(bytes32 _chainId, address[] _validators, bytes32 _genesisBlockHash, address _storeAddr) public {
        require( _chainId != ion.chainId(), "Cannot add this chain id to chain register" );

        if (chains[_chainId]) {
            require( !m_blockhashes[_chainId][_genesisBlockHash], "Chain already exists with identical genesis" );
        } else {
            chains[_chainId] = true;
            ion.addChain(_storeAddr, _chainId);
        }

        addGenesisBlock(_chainId, _validators, _genesisBlockHash);
    }

    function SubmitBlock(bytes32 _chainId, bytes _rlpUnsignedBlockHeader, bytes _rlpSignedBlockHeader, address _storageAddr) onlyRegisteredChains(_chainId) public {
        RLP.RLPItem[] memory header = _rlpUnsignedBlockHeader.toRLPItem().toList();
        RLP.RLPItem[] memory signedHeader = _rlpSignedBlockHeader.toRLPItem().toList();
        require( header.length == signedHeader.length, "Header properties length mismatch" );

        for (uint256 i=0; i<signedHeader.length; i++) {
            // Skip extra data field
            if (i==12) {
                bytes memory extraData = new bytes(32);
                bytes memory extraDataSigned = new bytes(32);
                SolUtils.BytesToBytes(extraData, signedHeader[i].toBytes(), 2);
                SolUtils.BytesToBytes(extraDataSigned, header[i].toBytes(), 1);
                require(keccak256(extraDataSigned) == keccak256(extraData), "Header data doesn't match!");
            } else {
                require(keccak256(header[i].toBytes()) == keccak256(signedHeader[i].toBytes()), "Header data doesn't match!");
            }
        }

		bytes32 parentBlockHash = SolUtils.BytesToBytes32(header[0].toBytes(), 1);
		require( m_blockhashes[_chainId][parentBlockHash], "Not child of previous block!" );
        require( checkSignature(_chainId, signedHeader[12].toBytes(), _rlpUnsignedBlockHeader, parentBlockHash), "Signer is not validator" );

        addProposal(_chainId, SolUtils.BytesToAddress(header[2].toBytes(), 1), keccak256(_rlpSignedBlockHeader), parentBlockHash);
        storeBlock(_chainId, keccak256(_rlpSignedBlockHeader), parentBlockHash, SolUtils.BytesToBytes32(header[4].toBytes(), 1), SolUtils.BytesToBytes32(header[5].toBytes(), 1), header[8].toUint(), _rlpSignedBlockHeader, _storageAddr);
        shiftHead(_chainId, keccak256(_rlpSignedBlockHeader), parentBlockHash);

        emit BlockSubmitted(_chainId, keccak256(_rlpSignedBlockHeader));
    }


/* =====================================================================================================================

        Internal Functions

   =====================================================================================================================
*/

    function addGenesisBlock(bytes32 _chainId, address[] _validators, bytes32 _genesisBlockHash) internal {
        BlockHeader storage header = m_blockheaders[_chainId][_genesisBlockHash];
        header.blockNumber = 0;
        header.blockHash = _genesisBlockHash;

        Metadata storage metadata = m_blockmetadata[_chainId][_genesisBlockHash];
        metadata.validators = _validators;

        for (uint256 i = 0; i < _validators.length; i++) {
            metadata.m_validators[_validators[i]] = true;
        }
        metadata.threshold = (_validators.length/2) + 1;

        m_blockhashes[_chainId][_genesisBlockHash] = true;
        shiftHead(_chainId, _genesisBlockHash, 0x0);

        emit GenesisCreated(_chainId, _genesisBlockHash);
    }

    function checkSignature(bytes32 _chainId, bytes _extraData, bytes _rlpBlockHeader, bytes32 _parentBlockHash) internal view returns (bool) {
        bytes memory extraDataSig = new bytes(65);
        uint256 length = _extraData.length;
        SolUtils.BytesToBytes(extraDataSig, _extraData, length-65);

        address sigAddr = ECVerify.ecrecovery(keccak256(_rlpBlockHeader), extraDataSig);
        Metadata storage parentMetadata = m_blockmetadata[_chainId][_parentBlockHash];

	return parentMetadata.m_validators[sigAddr];
    }

    function addProposal(bytes32 _chainId, address _candidate, bytes32 _blockHash, bytes32 _parentBlockHash) internal {
        Metadata storage parentMetadata = m_blockmetadata[_chainId][_parentBlockHash];
        Metadata storage metadata = m_blockmetadata[_chainId][_blockHash];

        if (_candidate != 0x0) {
            uint newVoteCount;
            uint newThreshold = metadata.threshold;
            address[] storage newValidators = metadata.validators;

            if ( (parentMetadata.m_proposals[_candidate] + 1) >= parentMetadata.threshold && !parentMetadata.m_validators[_candidate]) {
                newVoteCount = 0;

                for (uint i = 0; i < parentMetadata.validators.length; i++) {
                    newValidators.push(parentMetadata.validators[i]);
                }
                newValidators.push(_candidate);
            } else if ( (parentMetadata.m_proposals[_candidate] + 1) >= parentMetadata.threshold && parentMetadata.m_validators[_candidate]) {
                newVoteCount = 0;

                for (uint j = 0; j < parentMetadata.validators.length; j++) {
                    if (parentMetadata.validators[j] != _candidate) {
                        newValidators.push(parentMetadata.validators[j]);
                    }
                }
            } else {
                newVoteCount = parentMetadata.m_proposals[_candidate] + 1;

                for (uint k = 0; k < parentMetadata.validators.length; k++) {
                    newValidators.push(parentMetadata.validators[k]);
                }
            }

            metadata.m_proposals[_candidate] = newVoteCount;
            newThreshold = (newValidators.length/2) + 1;

            for (uint vi = 0; vi < newValidators.length; vi++) {
                metadata.m_validators[newValidators[vi]] = true;
                if (newValidators[vi] != _candidate) {
                    metadata.m_proposals[newValidators[vi]] = parentMetadata.m_proposals[newValidators[vi]];
                }
            }
        } else {
            metadata.validators = parentMetadata.validators;
            metadata.threshold = parentMetadata.threshold;

            for (uint pi = 0; pi < parentMetadata.validators.length; pi++) {
                metadata.m_validators[parentMetadata.validators[pi]] = true;
                metadata.m_proposals[parentMetadata.validators[pi]] = parentMetadata.m_proposals[parentMetadata.validators[pi]];
            }
        }
    }

    function storeBlock(
        bytes32 _chainId,
        bytes32 _hash,
        bytes32 _parentHash,
        bytes32 _txRootHash,
        bytes32 _receiptRootHash,
        uint256 _height,
        bytes _rlpBlockHeader,
        address _storageAddr
    ) internal {
        m_blockhashes[_chainId][_hash] = true;

        BlockHeader storage header = m_blockheaders[_chainId][_hash];
        header.blockNumber = _height;
        header.blockHash = _hash;
        header.prevBlockHash = _parentHash;
        header.txRootHash = _txRootHash;
        header.receiptRootHash = _receiptRootHash;

        ion.storeBlock(_storageAddr, _chainId, _rlpBlockHeader);
    }

    function shiftHead(bytes32 _chainId, bytes32 _childHash, bytes32 _parentHash) public {
        int index = -1;
        bytes32[] storage chainHeads = heads[_chainId];

        for (uint i = 0; i < chainHeads.length; i++) {
            if (chainHeads[i] == _parentHash) {
                index = int(i);

                delete chainHeads[uint(index)];
                chainHeads[uint(index)] = _childHash;

                return;
            }
        }
        chainHeads.push(_childHash);
    }

    function getValidators(bytes32 _chainId, bytes32 _blockHash) public view returns (address[]) {
        return m_blockmetadata[_chainId][_blockHash].validators;
    }

    function getProposal(bytes32 _chainId, bytes32 _blockHash, address _candidate) public view returns (uint256) {
        return m_blockmetadata[_chainId][_blockHash].m_proposals[_candidate];
    }
}

```
#### Clique Specific Properties
The core functions and other properties are identical to those found in the generic validation module specifications - [see here](https://github.com/clearmatics/ion/wiki/Ethereum-Specification#block-validation-module). However to support the functionality of the Clique block validation a number of changes are made to the implementation of the validation module.

##### Properties

###### m_validators
Array containing all active validators, which is referenced whenever a block is verified.

#### Functions

##### RegisterChain
```
Function: RegisterChain
Purpose: Registers a new chain to the Ion contract, creating a specific connection between the validation contract and Ion hub contract.
Arguments:
    * id (bytes32 Unique id of another chain to interoperate with )
    * validators (address[] Array containing the validators at the genesis block )
    * genesisHash (bytes32 Hash of the genesis block for the chain being registered with Ion )
```

##### SubmitBlock
```
Function: SubmitBlock
Purpose: Validates a submitted block, needs to recreate the signed hash using the submitted block then perform a verification of the signature used.
Arguments:
  * id (bytes32: the identification hash of the chain being interoperated with )
  * rlpBlockHeader (bytes: rlp encoded blockheader without validator signatures )
  * rlpSignerBlockHeader (bytes: rlp encoded signed block as defined by Clique, including the validator signature )
```
Unsigned blocks should be submitted RLP encoded in the following ordering:
```
{  
    header.ParentHash,
    header.UncleHash,
    header.Coinbase,
    header.Root,
    header.TxHash,
    header.ReceiptHash,
    header.Bloom,
    header.Difficulty,
    header.Number,
    header.GasLimit,
    header.GasUsed,
    header.Time,
    header.Extra[:len(header.Extra)-65],
    header.MixDigest,
    header.Nonce
}
```
In order to extract both the block hash and the hash that is signed by the PoA validators this RLP encoded signed block header must be submitted. Hashing this gives the blockhash:
```
{  
    header.ParentHash,
    header.UncleHash,
    header.Coinbase,
    header.Root,
    header.TxHash,
    header.ReceiptHash,
    header.Bloom,
    header.Difficulty,
    header.Number,
    header.GasLimit,
    header.GasUsed,
    header.Time,
    header.Extra,
    header.MixDigest,
    header.Nonce
}
```

Creating v, r, and s from the hash of the above block data a recovery against the hashed unsigned block can be performed. The public key recovered should exist within the list of validators. However for a given round the validator can only submit once.

Submitted blocks should be rejected if:
  * The signature recovered does not belong to a validator in the whitelist
  * The signatory has exceed their limit of blocks signed for a given round
  * ParentHash is not found in the BlockHeader mappings

If a block is successfully validated two things should happen:
 * Block is appended to the state history of the foreign chain
 * The vote for addition or removal of validators should be tallied

Therefore the list of validators for subsequent epochs will be known prior to the subsequent epochs beginning.

Votes for addition or removals are carried out using repurposed fields in the header. The address of the validator would be contained in the _miner_ block and the indication whether they are to be added or removed indicated through setting the _nonce_ field to 0 or 0xFFFF to add or remove respectively. This should be submitted to the _countVotes()_ function.

### Problems and Attacks
Listed are a number of issues when using clique.

#### Finality
Clique sacrifices consistency over availability. During any given round block sealers can propose a block in any given order it is possible that two separate proposers submit a block at the same time. This would create a small fork in the chain which should be solved using the GHOST protocol, however this would not prevent somebody from submitting an 'incorrect' block to the Ion contract.

PBFT/Istanbul should not suffer from this issue.

#### Validator Set Update
Clique allows additional validators to be added or removed from the validator set using a voting system. Validator sets are valid for a prescribed epoch, the start of an epoch does not require any knowledge of previous state. Validators active during the epoch are able to propose an addition or removal from the validator set, requiring `floor((SIGNER_COUNT/2) + 1)` of the set to agree.

Given N validators and M rounds, giving an epoch of length M*N blocks, validators can vote each time they propose a block. Changes to the set are conducted at the start of every new epoch.

However an edge case whereby removing a validator reduces the threshold which spurs a cascade of removals.

#### RLP Encoding in Solidity
To verify a block it is passed RLP encoded into solidity as a `bytes`. Given a standard clique block we can be assured it has the form `[prefix, length, payload]`. The payload is of the form:

| Field         | Type        | Length        | Prefix  | Example |
| ------------- |:-----------:|:-------------:|:-------:| ------- |
| ParentHash    | String      | 32 bytes      | `0x80 + 0x20 = 0xa0` | `a0cc97e24be8f595ece94c345c88b178e395befbdf4590d861f85fad856630f5e9` |
| UncleHash     | String      | 32 bytes      | `0x80 + 0x20 = 0xa0` | `a01dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347` |
| Coinbase      | String      | 20 bytes      | `0x80 + 0x14 = 0x94` | `940000000000000000000000000000000000000000` |
| Root          | String      | 32 bytes      | `0x80 + 0x20 = 0xa0` | `a0db37435caa1fca7e1aa5b4da1c69fdf1d127232519eb3b1b5069825e6c62f5dc` |
| TxHash        | String      | 32 bytes      | `0x80 + 0x20 = 0xa0` | `a056e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421` |
| ReceiptHash   | String      | 32 bytes      | `0x80 + 0x20 = 0xa0` | `a056e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421` |
| LogsBloom     | String      | 256 bytes     | `0xb7 + 0x02 = 0xb9`, `0x01\0x00` | `b90100000000000000000000000000...000000000000000000000000000000000` |
| Difficulty    | Single Byte | 1 byte        | `0x02` | `02` |
| Number        | Single Byte | 1 byte        | `0x0a` | `0a` |
| GasLimit      | String      | 3 bytes       | `0x80 + 0x03 = 0x83` | `8347e7c4` |
| GasUsed       | String      | 1 bytes       | `0x80 + 0x00 = 0x80` | `80` |
| TimeStamp     | String      | 4 bytes       | `0x80 + 0x04 = 0x84` | `845b2228cb` |
| ExtraData     | String      | 97 bytes      | `0xb7 + 0x01 = 0xb8`, `0x67` | `b861d78301080a846765746887676f31...ebcaba778c634132e5771f19c1e7f00` |
| MixHash       | String      | 32 bytes      | `0x80 + 0x20 = 0xa0` | `a00000000000000000000000000000000000000000000000000000000000000000` |
| Nonce         | String      | 8 bytes       | `0x80 + 0x08 = 0x88` | `880000000000000000` |
| *Total*       | N/A         | 15, 583 bytes [Prefixes, Payload]       | `0xf7 + 0x02 = 0xf9`, `0x02\0x56` | `f90256[payload]` |

Hashing this gives the block hash, in order to verify the signed hash the signature(s) must be extracted from _extraData_ field. Modifing the RLP encoded header however requires recalculating the overall RLP prefix and that of the _extraData_ field.

Removing the

| Field         | Type        | Length        | Prefix  | Example |
| ------------- |:-----------:|:-------------:|:-------:| ------- |
| ExtraData     | String      | 32 bytes      | `0xc0 + 0x20 = 0xe0` | `e0d78301080a846765746887676f312e392e33856c696e75780000000000000000` |
| *Total*       | N/A         | 14, 518 bytes [Prefixes, Payload]       | `0xf7 + 0x02 = 0xf9`, `0x02\0x14` | `f90214[payload]` |

Given any block header the RLP encoding is dependent upon the length of the arguments within each field. A number of fields are of a static length, meaning no matter what data is held it is encoded at the same length for each block. However there are five fields which cannot be expected to always have the same length in bytes:
  * Difficulty [PoW or PoS only]
  * Number
  * GasLimit
  * GasUsed
  * Timestamp
  * ExtraData [Istanbul Only]
