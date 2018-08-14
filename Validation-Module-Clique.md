# Validation Module Clique
The Ion interoperability framework uses modular validation to allow interoperability with blockchains of any consensus protocol. For the Ion Stage 2 Phase 1 release a validation module implementation using Clique Proof of Authority was used. This document describes the design of that specific contract.

```
contract Ion {

    struct ProposedValidators {
      uint64 votes;
      bool flag;
    }

    struct BlockHeader {
        bytes32 prevBlockHash;
        bytes32 stateRootHash;
    }

    mapping (bytes32 -> BlockHeader) m_blockhashes;
    mapping (address -> ProposedValidators) m_proposals;

    address[] public m_validators;

    uint64 m_epoch;
    uint64 m_latestBlock;
    uint64 m_threshold;

    constructor(address[] validators, uint64 epoch) public {
        m_validators = validators;
        m_epoch = epoch;
        m_threshold = floor(validators.length()/2) + 1;
    }

    function SubmitBlock(bytes rlpBlockHeader, bytes signature) {
        ...
    }

    function countVotes(address proposer, bool vote) {
        ...
    }

}
```
#### Properties

##### ProposerValidators
As part of a mapping ProposerValidators maintains the number of votes a specific address has received and a flag indicating whether it is to be added or removed.

##### BlockHeader
In BlockHeader the parent and state hashes of a submitted block are maintained. This is used to ensure that blocks are submitted sequentially as a block can only be submitted if the parent hash in this structure is found in the `m_blockhashes` mapping.

##### m_blockhashes
A mapping that maintains the block hash and the minimum header information required to create a list of valid blocks.

##### m_proposals
The addresses are mapped to the struct which stores the votes to add or remove the specific address.

##### m_validators
Array containing all active validators, which is referenced whenever a block is verified.

##### Additional Properties
  * `m_epoch` epoch length of the chain, defines the period over which validator proposals are valid.
  * `m_latestBlock` used to measure how far into an epoch the contract is.
  * `m_threshold` number of signatures needed to add or remove a validator.


#### Functions
For the initial strawman concept the smart contract will require the following functions.

##### SubmitBlock()
```
Function: submitBlock
Purpose: Validates a submitted block, needs to recreate the signed hash using the submitted block then perform a verification of the signature used.
Arguments:
  * block (bytes: rlp encoded block)
  * signature (bytes: signed block hash as defined by Clique, extraData[extraData.length-65:])
```
Blocks should be submitted RLP encoded in the following ordering:
```
{  
    header.ParentHash,#### Validation Contract - Clique
Defined 

```
contract Ion {

    struct ProposedValidators {
      uint64 votes;
      bool flag;
    }

    struct BlockHeader {
        bytes32 prevBlockHash;
        bytes32 stateRootHash;
    }

    mapping (bytes32 -> BlockHeader) m_blockhashes;
    mapping (address -> ProposedValidators) m_proposals;

    address[] public m_validators;

    uint64 m_epoch;
    uint64 m_latestBlock;
    uint64 m_threshold;

    constructor(address[] validators, uint64 epoch) public {
        m_validators = validators;
        m_epoch = epoch;
        m_threshold = floor(validators.length()/2) + 1;
    }

    function SubmitBlock(bytes rlpBlockHeader, bytes signature) {
        ...
    }

    function countVotes(address proposer, bool vote) {
        ...
    }

}
```
#### Properties

##### ProposerValidators
As part of a mapping ProposerValidators maintains the number of votes a specific address has received and a flag indicating whether it is to be added or removed.

##### BlockHeader
In BlockHeader the parent and state hashes of a submitted block are maintained. This is used to ensure that blocks are submitted sequentially as a block can only be submitted if the parent hash in this structure is found in the `m_blockhashes` mapping.

##### m_blockhashes
A mapping that maintains the block hash and the minimum header information required to create a list of valid blocks.

##### m_proposals
The addresses are mapped to the struct which stores the votes to add or remove the specific address.

##### m_validators
Array containing all active validators, which is referenced whenever a block is verified.

##### Additional Properties
  * `m_epoch` epoch length of the chain, defines the period over which validator proposals are valid.
  * `m_latestBlock` used to measure how far into an epoch the contract is.
  * `m_threshold` number of signatures needed to add or remove a validator.


#### Functions
For the initial strawman concept the smart contract will require the following functions.

##### SubmitBlock()
```
Function: submitBlock
Purpose: Validates a submitted block, needs to recreate the signed hash using the submitted block then perform a verification of the signature used.
Arguments:
  * block (bytes: rlp encoded block)
  * signature (bytes: signed block hash as defined by Clique, extraData[extraData.length-65:])
```
Blocks should be submitted RLP encoded in the following ordering:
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
In order to extract both the block hash and the hash that is signed by the PoA validators this RLP encoded list needs to be manipulated. The block should arrive as a RLP encoded list with the form:
```
[prefix, length, payload]
```
The prefix is `0xf7` plus the length in bytes of the length of the payload in binary form, i.e. if the payload is length `532` giving `0000001000010100` in binary which has length 2 in bytes. Given `0xf7 = 247` in decimal `247 + 2 = 249 = 0xf9` converted into hex.

Continuing using a payload with length `532` the length is the hexadecimal encoding `0214`.

This RLP encoded block header is hashed using keccak256 which gives the block hash. Subsequently the signature hash, the hash which validators sign to authenticate a block, needs to be extracted. This hash is created through a slight modification of the block header:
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
To do this the original passed header needs to be modified, firstly extracting the signed hash `header.Extra[len(header.Extra)-65:]`.

Creating v, r, and s from the hash of the above block data a recovery against the `header.Extra[len(header.Extra)-65:]` can be performed. The public key recovered should exist within the list of validators. However for a given round the validator can only submit once.

Submitted blocks should be rejected if:
  * The signature recovered does not belong to a validator in the whitelist
  * The signatory has exceed their limit of blocks signed for a given round
  * ParentHash is not found in the BlockHeader mappings

If a block is successfully validated two things should happen:
 * Block is appended to the state history of the foreign chain
 * The vote for addition or removal of validators should be tallied

Therefore the list of validators for subsequent epochs will be known prior to the subsequent epochs beginning.

Votes for addition or removals are carried out using repurposed fields in the header. The address of the validator would be contained in the _miner_ block and the indication whether they are to be added or removed indicated through setting the _nonce_ field to 0 or 0xFFFF to add or remove respectively. This should be submitted to the _countVotes()_ function.

##### countVotes()
In order to add or remove validators each block proposal can be accompanied by a vote for the addition or removal of a validator. When a block is submitted the address of the proposal will be given to _countVotes()_ which appends the address to the _ProposedValidators_ mapping. The function appends validators to the list if the threshold is passed, updating the threshold, and resets the mapping at the beginning of each new epoch.

##### Ion Constructor
```
Function: Constructor
Purpose: Takes an array of addresses and adds them to a mapping which represents the whitelist of validators. Called on initialisation and whenever the group is to be updated.
Arguments:
  * validators (address[]: array of the addresses of the approved validators)
  * epoch (uint64: length of epochs in blocks)
Notes: Internal function only.
```
This should be the contract constructor and thus accessed only by the _trusted_ contract owner.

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

To recalculate the payload RLP encoding the _extraData_ field needs to be identifiable within the array. Consideration should however be given to the gas cost and thus it is not desirable to perform excessive calculation understanding the encoded header. It is preferential to "hard code" key indices of the array and recalculate the  prefixes accordingly.

As the _extraData_, _mixHash_, and _nonce_ fields are all of known length it possible to identify the beginning of the _extraData_ field from the end of the array. For a Clique chain _extraData_ should begin `encodedHeader[encodedHeader.length-140]`, as the sum of the last three fields amounts to 140 bytes including prefixes.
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
In order to extract both the block hash and the hash that is signed by the PoA validators this RLP encoded list needs to be manipulated. The block should arrive as a RLP encoded list with the form:
```
[prefix, length, payload]
```
The prefix is `0xf7` plus the length in bytes of the length of the payload in binary form, i.e. if the payload is length `532` giving `0000001000010100` in binary which has length 2 in bytes. Given `0xf7 = 247` in decimal `247 + 2 = 249 = 0xf9` converted into hex.

Continuing using a payload with length `532` the length is the hexadecimal encoding `0214`.

This RLP encoded block header is hashed using keccak256 which gives the block hash. Subsequently the signature hash, the hash which validators sign to authenticate a block, needs to be extracted. This hash is created through a slight modification of the block header:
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
To do this the original passed header needs to be modified, firstly extracting the signed hash `header.Extra[len(header.Extra)-65:]`.

Creating v, r, and s from the hash of the above block data a recovery against the `header.Extra[len(header.Extra)-65:]` can be performed. The public key recovered should exist within the list of validators. However for a given round the validator can only submit once.

Submitted blocks should be rejected if:
  * The signature recovered does not belong to a validator in the whitelist
  * The signatory has exceed their limit of blocks signed for a given round
  * ParentHash is not found in the BlockHeader mappings

If a block is successfully validated two things should happen:
 * Block is appended to the state history of the foreign chain
 * The vote for addition or removal of validators should be tallied

Therefore the list of validators for subsequent epochs will be known prior to the subsequent epochs beginning.

Votes for addition or removals are carried out using repurposed fields in the header. The address of the validator would be contained in the _miner_ block and the indication whether they are to be added or removed indicated through setting the _nonce_ field to 0 or 0xFFFF to add or remove respectively. This should be submitted to the _countVotes()_ function.

##### countVotes()
In order to add or remove validators each block proposal can be accompanied by a vote for the addition or removal of a validator. When a block is submitted the address of the proposal will be given to _countVotes()_ which appends the address to the _ProposedValidators_ mapping. The function appends validators to the list if the threshold is passed, updating the threshold, and resets the mapping at the beginning of each new epoch.

##### Ion Constructor
```
Function: Constructor
Purpose: Takes an array of addresses and adds them to a mapping which represents the whitelist of validators. Called on initialisation and whenever the group is to be updated.
Arguments:
  * validators (address[]: array of the addresses of the approved validators)
  * epoch (uint64: length of epochs in blocks)
Notes: Internal function only.
```
This should be the contract constructor and thus accessed only by the _trusted_ contract owner.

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

To recalculate the payload RLP encoding the _extraData_ field needs to be identifiable within the array. Consideration should however be given to the gas cost and thus it is not desirable to perform excessive calculation understanding the encoded header. It is preferential to "hard code" key indices of the array and recalculate the  prefixes accordingly.

As the _extraData_, _mixHash_, and _nonce_ fields are all of known length it possible to identify the beginning of the _extraData_ field from the end of the array. For a Clique chain _extraData_ should begin `encodedHeader[encodedHeader.length-140]`, as the sum of the last three fields amounts to 140 bytes including prefixes.