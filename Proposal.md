# Ion Stage 2 Phase 1 Specification
This specification details Clearmatics' continued approach towards blockchain interoperability for Ion Stage 2 Phase 1. The specification is designed to be used as a reference for a future proof of concept.

## Ion Stage 2
Ion Stage 2 separates the cross chain payment use case from the interoperability solution. Focus has moved away from pure atomic exchange of value across chains, towards a mechanism to prove state across chains. This facilitates interoperability on a much larger scale than simply value transactions.

However the cross chain payment still serves as an illustrative example of how the solution would work in a specific scenario, but it is not part of the core solution to be developed. Stage 2 relies on an smart contract Ion that allows verification of the state of another chain. The correctness of this state is guaranteed through the signatures of a known validator set.

### Overview
A generic view of Ion stage 2 is described in the sequence diagram below:
```plantuml
@startuml
skinparam ParticipantPadding 20
skinparam BoxPadding 10

actor Alice

box "Chain A"
participant EA as "Escrow"
participant SA as "State"
participant RA as "Ion"
end box

box "Chain B"
participant RB as "Ion"
participant SB as "State"
participant EB as "Escrow"
end box

actor Bob

Alice -> EA : deposit(10)
SA->SA : blockMined(S(block, validators)
SA--[#555555]>>RB : Off chain update

Bob -> EB : deposit(5)
SB->SB : blockMined(S(block, validators)
SB--[#555555]>>RA : Off chain update

Alice->EB : withdraw(5)
activate EB
EB->RB : verifyState()
deactivate EB

Bob->EA : withdraw(10)
activate EA
EA->RA : verifyState()
deactivate EA

@enduml
```

This approach separates the escrow functionality from the interoperability problem. Our focus during Ion Stage 2 is on the interoperability problem, and how can state be shared and verified securely across chains. Solving the interoperability problem generically will allow for deployment of different applications.

Two main issues arise when solving interoperability from a generic standpoint:
- How are proofs made against a state?
- How can a block with a specific state be validated?

We are aiming to be able to have descriptions that address the following technical problems:
  * Validator Set
    - Construct
    - Update
    - Validate
  * State Handling
    - Storing State
    - Construction of state proofs

More subjective questions relating with the solutions are:
  * How are the validators governed?
  * What is the preferred state to be handled, block hash state or smart contract shared state?

#### Assumptions
  * Ethereum based blockchain
  * Deterministic finality consensus mechanism i.e. PBFT or PoA
  * Permissioned network

--------------------------------------------------------------------------------

## Validation
In order to transact value across to independent blockchains, named A and B, we want to be able to verify the state of chain A on chain B and vice-versa. Communication of separate chains is not part of the EVM core consensus protocol, therefore when the state of A is passed to B it must be verified through other means. Indeed for chain A to be accessed on chain B an actor must pass the state to the corresponding chain and store it.

This presents two separate problems:
  1. Through what mechanism does chain A become aware of the state of chain B?
  2. Once chain A is aware of chain B how do we achieve consensus of the passed state?

When a block is mined it is validated through the core consensus mechanism through which its chain operates. This means if a block is mined it can be considered as valid. Any solution proposed should leverage the core consensus mechanism of the chain from which state is being passed.

For the initial phase 1 of Ion stage 2 the consensus mechanism used will be Clique Proof-of-Authority. Using Clique allows for simple management of the validator set and verification of a block given the honesty of the validator set.

### Validators
Given there are two separate blockchains A and B, named the native and foreign chains respectively. Updating the native chain with that of the foreign required taking a block that has been mined and then storing it on the native chain. However the native chain must be able to identify if the block being updated was indeed mined on the foreign chain.

#### Assumptions
  * Initialisation of the validator set is trusted
  * Clique Proof of Authority is the consensus mechanism used
  * Anyone can submit a block across chains

### State Update
For chain A to receive the state of chain B, the data must cross the air gap that exists between the chains. As is discussed in following sections this state is verified through the passing of an entire block header. This can be passed as a simple data structure. The key issue is the verfication that this block is valid.

It is expected that the Actors who pass this state are simply individuals who wish to make a claim against an occurrence on another blockchain. This is currently unincentivised and permissionless. The only assumption is that the are able to submit commands to each blockchain.

### Specification
Forgoing the initialisation of the validator set, an initial strawman of the validation mechanism is proposed:
```plantuml
@startuml
skinparam ParticipantPadding 20
skinparam BoxPadding 10

box "Chain A"
participant SA as "State B"
participant IA as "Ion"
end box

actor PA as "Actor"

box "Chain B"
participant SB as "State"
end box

PA --[#555555]>> SB : [Get block - off chain]
PA -> IA : submitBlock(block[])

group Submit Block

alt Block is Valid
IA -> SA : updateState(blockHash)
end
alt Unknown Validator
IA -> IA : revert()
end
alt Validator Already signed
IA -> IA : revert()
end
alt ParentHash not found in m_blockhashes
IA -> IA : revert()
end

@enduml
```

The Actor is present on two separate blockchains A and B. Having transacted on chain B the Actor now needs to make a claim against this transaction on chain A. To do so the Actor needs to update chain A with the state of chain B.

Using a proof of authority consensus mechanism, specifically Clique, blocks automatically contain the signature of the block sealer - where the sealer is the equivalent of miner in a proof of work chain. In order to validate that a block submitted is indeed valid, within the limitations of proof of authority, the signature of the submitted block must be verified. The signature is contained in last 65 bytes of the extraData field. The recovered signature from this hash must the be on the whitelist of pre-approved validators.

As the block will contain a signature automatically the Actor must simply request the block they need from chain B and submit it to the Ion contract on chain A. The Ion contract contains a whitelist of validators who can submit blocks. The smart contract appends the block to a list of valid blocks if the signature is valid, else it simply rejects the block.

#### Ion Contract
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

##### eth.getBlock()
```
Function: eth.getBlock()
Purpose: Should return a signed block. A signed hash is stored in the final 65 bytes of the extraData field, fixed as signatures are based on the standard secp256k1 curve
Arguments:
  * blockNumber (uint64: number of the block you want)
```
This function exists already as a standard feature of the geth interface.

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

--------------------------------------------------------------------------------

## State Handling
As we move towards a universal model of blockchain interoperability, the crux of our design constraints revolve around the propagation of state. The proposed design is to be able to pass the entire state of a chain and allow another chain to operate dependent on this state. In this section we will discuss the construction and verification of state transitions within a propagated set of data and assume that the validity of the information is handled by our validator set as defined above.

To verify the state of another chain we require being able to verify whether or not a specific transaction and thus it's related state transition actually took place. To do this we need all information pertaining to the contents of the block that we are attempting to generate a proof on.  The core data that is needed to prove any state transition on another Ethereum blockchain are:
  * Block Header (RLP encoding of the following array of items):
      * Previous block hash
      * State root hash
      * Tx root hash
      * TxReceipt root hash
  * Block Hash

By transmitting the above data about one chain to another we can then use it to prove the existence of any state transition.

Talks of using the world state trie and using proofs to a specific state leaf in this trie to minimise data passed looks to be infeasible.

RLP encoding and decoding methods will be handled by a [standard contract](https://github.com/androlo/standard-contracts/blob/master/contracts/src/codec/RLP.sol).

In future there are mentions of migrating the serialisation of blobs from RLP encoding to a [new method](https://ethresear.ch/t/blob-serialisation/1705) which we will have to account for. This also opens up the possibility of requiring contracts to support different serialisation methods for submitted data.

### Storing State

In order to prove state of another chain, it first needs to exist on the chain.

As noted above, we only need to submit:
  * Block Header
  * Block Hash

Part of the design will be the signing of this data by a set of validators which is checked when submitted and is defined in the section above. We will assume that a set of signatures have signed the block hash being submitted and are being supplied with the block data submission. As we intend to be able to handle interoperation between multiple chains, the stored state will be differentiated between each chain by `id`. Another method would be to deploy a different state persistence contract per chain to interoperate with but may be harder to manage.

We define a simple contract interface for submitting state:

#### registerChain( chain_id )
```
Function: registerChain
Purpose: Adds a new chain to persist the state of.
Arguments:
  * chain_id (bytes32: unique hash identifying the peer chain on the contract)
```

#### submitBlock ( chain\_id, block\_hash, block\_header )
```
Function: submitBlock
Purpose: Submits block data about a chain identified by chain_id
Arguments:
  * chain_id (bytes32: unique hash identifying the peer chain to update state of)
  * block_hash (bytes32: block hash of block being submitted)
  * block_header (bytes: RLP encoded array of block header contents as defined above)
```

Blocks may not be submitted sequentially and thus there could be a gap between submitted blocks to the contract. Since proofs only prove the existence of an item in one of the tries of a block header and are thereby block-specific, if a block was skipped and a later one was submitted but we require proving that a transaction occurred in the skipped block, we simply require that the block is submitted prior to attempting a proof. Since each block submission is not dependent on the existence of it's previous and therefore the block submission order is not a restriction, we can submit blocks in an arbitrary manner and still maintain that proofs are verified correctly.

### Construction of State Proofs

To prove a state transition on one chain to perform an action on another we must be able to submit a proof of this transition occurring. This transition may be expressed as a transaction or as a receipt. Since world state is a product of applied state transitions of executed transactions, we cannot directly use this
to construct a state proof. Instead we can tangibly extract a single transaction or receipt by hash and generate a proof that the item exists in its respective trie.

With a submitted state, `block_hash` and `block_header`, we must construct a proof that can verify against this stored data. A correct proof must assert that:
  1. The specified item exists in the supplied trie
  2. The supplied trie hashes to the correct root hash and therefore the
  `block_hash`

As noted above there are multiple pieces of data that must be submitted to prove a state transition:
  * The item being proven (transaction or tx receipt)
  * An RLP-encoded array of items of the respective trie
  * A merkle patricia trie path to the item
  * The root hash of the trie that the item belongs to
  * The `block_hash` that the trie belongs to (to get the root hash)

--------------------------------------------------------------------------------

There is a multi-stage verification process of the proof. First the transaction is verified in the transaction trie, then the receipt of that transaction is verified in the receipt trie. Once these two have been verified, we must verify that the supplied RLP-encoded tries hashes to the correct root hash.

The proofs and paths submitted can be acquired via two possible means:
* Off-chain generation with knowledge of the item being proved
* Smart contract on chain with function call that returns all relevant proofs

Currently we are agnostic to the approach through which these proofs are generated but may veer towards one option in the future.

#### Transaction Trie Proof
Requires:
  * Transaction to prove
  * RLP-encoded array of transaction trie
  * Path to transaction in trie
  * `block_hash`

Using the RLP-encoded array of transactions, we can reform the transactions by encoding the bytes and subsequently using a merkle patricia trie proof with the path provided, we can verify whether the provided transaction exists in the trie. By using `block_hash` to fetch the expected `block_header` data including the expected root hash of the transaction trie, we can verify if the constructed trie hashes to the expected root hash.

#### Tx Receipt Trie Proof
Requires:
  * Receipt to prove
  * RLP-encoded array of receipt trie
  * Path to receipt in trie
  * `block_hash`

Using the RLP-encoded array of Tx receipts, we can reform the receipts by decoding the bytes and subsequently using a merkle patricia trie proof with the path provided, we can verify whether the provided receipt exists in the trie. By using `block_hash` to fetch the expected `block_header` data including the expected root hash of the receipt trie, we can verify if the constructed trie hashes to the expected root hash.

#### Trie Hash Proof
Requires:
  * RLP-encoded array of transaction trie
  * RLP-encoded array of receipt trie
  * `block_hash`

Similarly to the above, we reconstruct our tries using the RLP-encoded versions of them. We then use these tries to produce the root hashes of them respectively and verify via RLP encoding that they are valid constituents of the stored block header. Again we fetch the expected block header via the `block_hash`. We define a contract interface for verification of state:

#### transactionProof ( chain\_id, block\_hash, transaction, trie, path )
```
Function: transactionProof
Purpose: Checks whether or not a transaction exists in the trie
Arguments:
  * chain_id (bytes32: unique hash identifying the peer chain to prove state of)
  * block_hash (bytes32: block hash of block to prove state of)
  * transaction (bytes32: transaction hash of transaction to prove)
  * trie (bytes: RLP-encoded array of transaction trie)
  * path (uint[]: Merkle patricia path of transaction in trie)
```

#### receiptProof ( chain\_id, block\_hash, receipt, trie, path )
```
Function: receiptProof
Purpose: Checks whether or not a receipt exists in the trie
Arguments:
  * chain_id (bytes32: unique hash identifying the peer chain to prove state of)
  * block_hash (bytes32: block hash of block to prove state of)
  * receipt (bytes32: transaction hash of tx receipt to prove)
  * trie (bytes: RLP-encoded array of receipt trie)
  * path (uint[]: Merkle patricia path of receipt in trie
```
#### trieHashProof ( chain\_id, block\_hash, transaction\_trie, receipt\_trie )
```
Function: trieHashProof
Purpose: Checks whether the tries encode to the expected block header
Arguments:
  * chain_id (bytes32: unique hash identifying the peer chain to update state of)
  * block_hash (bytes32: block hash of block to prove state of)
  * transaction_trie (bytes: RLP-encoded array of transaction trie)
  * receipt_trie (bytes: RLP-encoded array of receipt trie)
```

Although the mechanism above describes a way for a native chain to assert a state transition of a foreign chain, we must allow a way for any action that requires a proof of a state transition on another chain to define an explicit dependence on the exact state transition expected. This is to prevent the execution of an action via the submission of a state proof of an unrelated state transition on the foreign chain.

To achieve this, we will require a number of assertions:
* That a contract will interface with the Ion State contract
* That a contract function is necessarily dependent on proof of a specific state transition as a condition for execution
* That a condition for execution includes usage of proofs only once per function that defines such proof as it's trigger
* That a contract function that requires a specific proof also requires a specific function to assert this proof

These assertions will outline the fundamental requirements of a contract that will be interoperable with the Ion protocol.

--------------------------------------------------------------------------------

Once all verification procedures are completed, we can proceed to executing any contract function desired. By allowing an arbitrary interface to verify state of another chain, we can allow the development of smart contracts to utilise the binding to external state in a powerful way. By requiring a user to provide a proof before being able to execute a function, we tie the state of one chain to that of another mimicking the finality of state on which traditional transactions are based on. As such we enable generic cross-chain interoperation on a large scale.

--------------------------------------------------------------------------------

### Specification

An end to end proof of state transition consists of different discrete steps:
```plantuml
@startuml
skinparam ParticipantPadding 20
skinparam BoxPadding 10

actor P as "Proposer"

box "Chain A"
participant I as "Ion"
participant C as "Action Contract"
end box

actor A as "Actor"

P -> I : Submit block
A -\ C : SubmitProof(tx, txRoot, RLPTxTrie, txPath, receipt, receiptRoot, RLPReceiptTrie, receiptPath, blockHash)
activate A
group SubmitProof
C -\ C : ProveTx(tx, txRoot, RLPTxTrie, path, blockHash)
group Proof of Transaction
C -> I : CheckProof()
activate I
I --\ C : Result
deactivate I
alt Result: Proof failed
C -\ A : revert
end
end

C -\ C : ProveReceipt(receipt, receiptRoot, RLPReceiptTrie, path, blockHash)
group Proof of Receipt
C -> I : CheckProof()
activate I
I --\ C : Result
deactivate I
alt Result: Proof failed
C -\ A : revert
end
end

C -\ C : ProveTrieHash(txRoot, receiptRoot, blockHash)
group Proof of Trie Roots
C -> I : CheckProof()
activate I
I --\ C : Result
deactivate I
alt Result: Proof failed
C -\ A : revert
end
end
C -> C : ExecuteAction()
end
deactivate A

@enduml
```

The proof of state transitions are captured by the three proof steps as noted in the section above. However, in order to execute an action that has a requirement or dependence on a specific state transition, it is necessary to be able to define the set of conditions under which the action will execute. This condition will be a description of the expected state transition on the foreign chain and the proof of which will become the trigger of the condition-bound execution.

We construct the condition to be a 'consumable' event emitted from a foreign chain. The event must be implemented in a certain structure to allow capability for consumption for interoperability purposes. This event must possess the following characteristics:
1. Allow specifying of origin and destination chain
2. Allow specifying of origin contract address
3. Allow inclusion of arbitrary parameters as metadata
4. Be consumable only once per contract per chain
5. Be uniquely identifiable

Characteristics `1` and `2` enable us to direct the consumability of a event to a specific chain. Thus we allow the restriction of events to only those chains we wish to be able to interoperate with.

Characteristic `3` allows us to include any piece of metadata that we may need for a dependent action and to verify that it exists in our event.

Characteristic `4` allows us to ensure that an event can only become the trigger of a single function execution and is invalid once consumed. This was designed to mitigate re-consumption attacks to use a stale event as proof to execute an action more than once. This may have restrictions in the case where an event may need to trigger multiple actions.

Characteristic `5` allows us to ensure that all events are unique and to assert that identical events emitted from different valid transactions are actually different events. This will minimise problems associated with characteristic `4` and others.


There are three main components of the mechanism that require specifications for them to integrate with each other.

* Consumable Event API
* Action Contract
* Ion Contract

The consumable event API defines a structure for events that will be compatible for consumption. This specification should be followed when designing and developing other contracts that intend to be used to interoperate with.

The action contract definition describes the interface via which any contract that consumes events to perform events should implement. It outlines the core functionalities that must be included and defined when building contracts that intend to inteoperate with another chain. Contracts implementing this may be drastically different but must adhere to the core parts of what is defined here.

The Ion contract definition describes the core functionalities required to store state about another chain and make proof verifications against it. This should typically not veer far from what is being defined here and it intends to describe a simple storage of state and verification mechanism that should allow any action contract to interact with for proofing.


#### Consumable Event API

For events to be compatible for consumption and usable as part of the Ion protocol, we must define a detailed construct that should describe all the necessary components to allow an event to be consumed successfully across chains.

From the requirements listed above, `1` through `3` are fairly self-explanatory to implement as they already define the type of data required to be included.

Requirements `4` and `5` are somewhat relevant to each other but are more complex. `4` requires us to be able to ensure that if this event is consumed by a contract on another chain, that we can prevent consuming it again. This means that we either give each event a unique identifier to separate each emission or track when the events were emitted to discern which events have already been consumed. There are problems with either approach.

An incrementable nonce can be used to track how many unique emissions of the event have occurred but would require persisting this information. Use of extra identifier data like this to identify unique emissions would thereby also require other chains or users to be knowledgeable about this nonce in order to construct the correct trigger conditions. For example, a contract would have to know which nonce the expected consumable event should be higher than. This would require the consuming contract to hold nonce information and only consume events that possess a nonce greater than the last one consumed.

Without using a nonce, block height or internal clock variables could be used but would also require some persistence on the native chain to ensure that it would only consume events that have occurred after the last timestamp or block height of the previous event consumed.

We define our event structure from a Solidity perspective. Ion compatible events must be structured as follows:

```
event IonCompatibleEvent(
    bytes32 originChain,
    bytes32[] destinationChain,
    address emittedFromContract,
    uint256 nonce,
    ...
)
```

##### originChain

`bytes32` unique id identifying a this chain. Should be created upon deployment of Ion contract.
This parameter ensures that any proof only succeeds if the event originates from the chain that we expected. Partly fulfills requirement `1`.

##### destinationChain

`bytes32[]` array of unique ids identifying peer chains that can consume the event.
This parameter ensures that any proof only succeeds if the event was intended to be consumed there. This holds an array of different chain IDs listing all the chains that can consume this event. Partly fulfills requirement `1`.

##### emittedFromContract

`address` of contract emitting the event.
This parameter should hold the contract address where the event is emitted from typically by passing `address(this)` for this parameter when emitting from a contract function. This ensures that the event can be identified as originating from the expected contract. Fulfills requirement `2`.

##### nonce

`uint256` incrementable identifier to distinguish unique emissions. Must be incremented after each emission.
This parameter should start at 1 and increment everytime it is emitted. Relevant consuming contracts of this event type should keep a record of which nonces have been consumed to avoid a double consumption.

##### ... Extra data

The implementor of the event can variably add extra parameters as required for the consumption of this event. Note that the function that attempts to prove the existence of an event must accurately reflect the extra fields included.



#### Action Contract

The action contract is any contract that has functions that intend to be triggered by consumption of events from another chain. It intends to use or respond to an event on another chain to execute a function. We assume for simplicity that our action contract only possesses a single function to execute. It requires that the contract must possess some core functionality:
* Contract must interface with the Ion contract to make assertions of state via proofs
* Contract must define functions that describe mechnanisms for proofing of specific event type
* Contract must define functions that construct expected event for proof
* Contract must define functions to execute after consuming an event
* Contract must only consume an event once per execution of a function

We define a specification of a basic action contract below:

```
contract Action {

    Ion ion;

    uint256[] consumedNonces;

    constructor(address ionAddr) public {
        ion = Ion(ionAddr);
    }

    function execute() internal {
        ...
    }

    function VerifyTx(tx, txRoot, RLPTxTrie, path, blockHash) internal view returns (bool) {
        ...
    }

    function VerifyReceipt(receipt, receiptRoot, RLPReceiptTrie, path, blockHash) internal view returns (bool) {
        ...
    }

    function VerifyRoots(txRoot, receiptRoot, blockHash) internal returns (bool) {
        ...
    }

    function SubmitProof(tx, txRoot, RLPTxTrie, txPath, receipt, receiptRoot, RLPReceiptTrie, receiptPath, blockHash) public {
        require( VerifyTx(tx, txRoot, RLPTxTrie, path, blockHash) );
        require( VerifyReceipt(receipt, receiptRoot, RLPReceiptTrie, path, blockHash) );
        require( VerifyRootsAndExecute(txRoot, receiptRoot, blockHash) );
        execute();
    }
}
```
##### Properties

###### ion

This is the Ion contract instance that we require to verify state against. We will check submitted proofs against the known state of a foreign chain stored in this contract.

###### consumedNonces

Assuming that the action contract contains only a single executable, event-consuming function, this array tracks for the specific consumable event, which nonces have been consumed and used to trigger the function execution. This prevents double-execution of functions using the same consumed event.

##### Functions

###### constructor

This constructor initialises our Ion contract as described.

###### execute

This is the main function to be executed when an event is consumed. This contains all logic that intends to be run dependent on event emission on a foreign chain.

###### VerifyTx

This function verifies the existence of the transaction that emitted the event in an expected block.

###### VerifyReceipt

This function verifies the contents of the event by examining the logs of the receipt. We first construct the expected receipt dependent on the structure of the event being consumed and check this against the receipt trie in the block held by the Ion contract.

###### VerifyRootsAndExecute

This function verifies the supposed trie root hashes and ensures that they hash to the expected block hash before executing the function.

###### SubmitProof

This function is the only public function. This takes the proofs required to perform the execution and does so when all proofs have been verified. It sequentially performs each verification of state and executes when proved that the expected event has occurred.


#### Ion Contract

The Ion contract interface is the contract that holds the state about another chain. This contract will be the interface through which action contracts will verify their proofs against before performing any action. We intend for the Ion contract to hold state of an arbitrary number of chains and for any action contract to consume events from any relevant chain to them to perform actions. As such, we specify some characteristics that the Ion contract must fulfill:
* Contract must be able to hold state of multiple chains
* Contract must define functions that allow the submission of state
* Contract must define functions that allow action contracts to prove state against
* Contract must be able to identify peer chains by unique id

We define a specification of a basic Ion contract below:

```
contract Ion {

    struct BlockHeader {
        bytes32 prevBlockHash;
        bytes32 stateRootHash;
        bytes32 txRootHash;
        bytes32 receiptRootHash;
    }

    bytes32 chainId;
    bytes32[] chains;
    mapping (bytes32 -> bytes32) m_blockhashes;
    mapping (bytes32 -> BlockHeader) m_blockheaders;

    constructor(bytes32 id) public {
        chainId = id;
    }

    function RegisterChain(bytes32 chainId) onlyOwner {
        ...
    }

    function SubmitBlock(bytes32 chainId, bytes32 blockHash, bytes rlpBlockHeader) {
        ...
    }

    function CheckTxProof() {
        ...
    }

    function CheckReceiptProof() {
        ...
    }

    function CheckRootsProof() {
        ...
    }
}
```

##### Properties

###### BlockHeader

This defines a structure that we will use to persist block header data submitted. As this data will be passed RLP-encoded, once decoded, it will be populated into this struct for ease of access.

###### chainId

This variable keeps the `id` of the current chain that this contract is deployed to. This is to identify this chain to other chains being interoperated with.

###### chains

This is an array of `id`s of other chains that have been registered and will be interoperated with.

###### m_blockhashes

This defines a mapping between `chainId`s and all block hashes stored that are associated with the chain.

###### m_blockheaders

This defines a mapping between `blockHash`es and the block header structs associated with that block hash.

##### Functions

###### constructor

Takes an `id` upon contract deployment that will be used to identify the target chain to other peer chains. This value must be checked by the contract deployer to ensure no other chain uses the specified `id` prior to deployment.

###### RegisterChain

This function takes a `chainId` and adds it to the list `chains` to keep a record of all other chains to be interacted with. If a chain is not included, block cannot be submitted for it nor can proofs be made.

###### SubmitBlock

This function accepts block header and block hash information for a specified chain. Currently this defines the core part of state submission but should later be revised to include validation of signatures to ensure the passed block information has been agreed.

###### CheckTxProof

This function should be called by an action contract. An expected Tx will be provided and the rest of the proof which will be used to check against the known information about the specified block. Will return a boolean on whether the verification succeeded or not.

###### CheckReceiptProof

This function should be called by an action contract. An expected receipt will be provided and the rest of the proof which will be used to check against the known information about the specified block. Will return a boolean on whether the verification succeeded or not.

###### CheckRootsProof

This function should be called by an action contract. The proposed tx and receipt roots will be provided and checked if they exist in the specified block header.


#### Implementation

As noted above, the characteristics of event consumption and the possible requirement of each function consuming a different event, assuming that each event has a different structure, each function that consumes an event will require it's own specific function that can construct the expected event for proofing purposes. Second to this, each function that consumes an event must also equally persist information about which events have been consumed. The amount of architecture around each event-consumable function leads us to design the implementation of this to encapsulate each function into it's own contract containing all function-specific utilities and data.

We recommend an event-consuming function to be encapsulated in it's own contract and for contracts under the Ion protocol to implement the interfaces defined.

##### Event-consuming contract interface
```
contract EventConsuming {
    uint256[] consumedNonces;
    address ionCompatible;

    constructor(address ionCompAddress) public {
        ionCompatible = ionCompAddress;
    }

    modifier IonCompatibleOnly(){
        require(
            msg.sender == ionCompatible,
            "Caller is not IonCompatible contract."
        );
        _;
    }

    function consumeEvent(uint256 nonce) internal {
        consumedNonces.push(nonce);
    }
}
```

This interface defines the generic skeleton for a contract that encapsulates an event-consuming function. We track the nonces of the events consumed by the contract and we include a modifier that will be applied on to the implementation defined below.

##### Event-consuming contract implementation
```
contract SomeFunction is EventConsuming {

    constructor(address ionCompAddress) EventConsuming(ionCompAddress) public {}

    function execute(...) IonCompatibleOnly {
        ...
        consumeEvent(...);
    }

    function CheckReceipt(...) IonCompatibleOnly {

    }

}
```

This implementation requires the implementor to define the `execute` function which is the main block run when an event has been proven to exist. We implement the `CheckReceipt` function where we supply the expected parameters in the event that we intend to consume and compare it to that which is contained in the logs of the receipt and assert if we are witnessing the expected event.

Both functions apply the modifier as defined in the `EventConsuming` contract. Herein within the section of Implementation, we will refer to this as an `EventConsuming` function.

##### Ion compatible contract interface
```
contract IonCompatible {
    Ion ion;

    constructor(address ionAddr) public {
        ion = Ion(ionAddr);
    }
}
```

This interface simply defines accessibility to the Ion contract to perform proofs in the implementation against.

##### Ion compatible contract implementation
```
contract InteropContract is IonCompatible {
    SomeFunction someFunction;

    constructor(address ionAddr, address funcAddr) IonCompatible(ionAddr) public {
        someFunction = SomeFunction(funcAddr);
    }

    function SubmitProofSomeFunction(...) {
        require( ion.CheckTxProof(...) );
        require( someFunction.CheckReceipt(...) );
        require( ion.CheckReceiptProof() );
        require( ion.CheckRootsProof(...) );

        someFunction.execute(...);
    }
}
```

This interface implementation requires all known `EventConsuming` functions to be included and the addresses at which they are deployed to be passed to the deployment of this contract. There must also define a function that will take proofs and execute for each `EventConsuming` function included. Here we only include a single `SomeFunction` function contract.

An example of an `IonCompatible` implementation that possesses multiple `EventConsuming` functions:

```
contract InteropContract is IonCompatible {
    SomeFunction someFunction;
    AnotherFunction anotherFunction;

    constructor(address ionAddr, address someAddr, address anotherAddr) IonCompatible(ionAddr) public {
        someFunction = SomeFunction(someAddr);
        anotherFunction = AnotherFunction(anotherAddr);
    }

    function SubmitProofSomeFunction(...) {
        require( ion.CheckTxProof(...) );
        require( someFunction.CheckReceipt(...) );
        require( ion.CheckReceiptProof() );
        require( ion.CheckRootsProof(...) );

        someFunction.execute(...);
    }

    function SubmitProofAnotherFunction(...) {
        require( ion.CheckTxProof(...) );
        require( anotherFunction.CheckReceipt(...) );
        require( ion.CheckReceiptProof() );
        require( ion.CheckRootsProof(...) );

        anotherFunction.execute(...);
    }
}
```

As described, each `EventConsuming` function would perform receipt checks, execution and event consumption within the context of the functions themselves by encapsulating them and keeps the container contract lightweight.

In this architecture, the resulting sequence flow of interaction would be more akin to the following:


```plantuml
@startuml
skinparam ParticipantPadding 20
skinparam BoxPadding 10

actor P as "Proposer"

box "Chain A"
participant I as "Ion"
participant F as "Function Contract"
participant C as "Interoperable Contract"
end box

actor A as "Actor"

P -> I : Submit block
A -\ C : SubmitProofForFunction(tx, txRoot, RLPTxTrie, txPath, receipt, receiptRoot, RLPReceiptTrie, receiptPath, blockHash)
activate A
group SubmitProof
C -\ C : ProveTx(tx, txRoot, RLPTxTrie, path, blockHash)
group Proof of Transaction
C -> I : CheckProof()
activate I
I --\ C : Result
deactivate I
alt Result: Proof failed
C -\ A : revert
end
end

C -\ C : ProveReceipt(receipt, receiptRoot, RLPReceiptTrie, path, blockHash)
group Proof of Receipt
C -> F : CheckReceipt()
activate F
F --\ C : Result
deactivate F
C -> I : CheckProof()
activate I
I --\ C : Result
deactivate I
alt Result: Proof failed
C -\ A : revert
end
end

C -\ C : ProveTrieHash(txRoot, receiptRoot, blockHash)
group Proof of Trie Roots
C -> I : CheckProof()
activate I
I --\ C : Result
deactivate I
alt Result: Proof failed
C -\ A : revert
end
end
C -> F : ExecuteAction()
F -> F : ConsumeEvent()
end
deactivate A

@enduml
```

With the specification, we can thus follow a guideline by which we can construct events and functional contracts that consume events to allow the development of Ion protocol-compliant contracts where any function can be programmed to interoperate with the events of another chain.

--------------------------------------------------------------------------------

## Open Issues

### Proof of Liveness

The concepts discussed allow us to prove any state transition on one chain to another through the submission of block information. The very obvious caveat here though is that there is no guarantee the last submitted data is indeed the latest data available from the other chain. A mismatch between what is communicated across chains may arise due to delay in propagation or simply because there lacks a mechanism to ensure that all new blocks are updated to the other as soon as available. This introduces a liveness issue where the submitted state of another chain may not mirror it's actual live state. This could be utilised to exploit users on another chain to act upon old information.

As such we would intend to introduce a method to protect against actions based on stale information. Possibilities include:
* Incentivisation scheme to encourage the propagation of block data as soon as available
* Mechanism to request live verification
* Allow a chain to hold metadata about another to measure the relative liveness of currently held state

This issue is relevant to all angles of the design and will require more research and understanding of our problem to form more informed opinions about how this issue could be tackled.

### Governance of Validator set

Up until this point we have assumed that propagation of state should remain trustless which is achieved by signing this state by a set of trusted parties. We've simplified the scheme to assume that any state being passed is valid if a superset of these validators sign off on it and that changing the threshold of the superset or the set of validators itself would require the signatures of a superset. However there are a number of complications that have been omitted in the simplification of the mechanism.

The initiation of a trusted set of validators is the foremost question. There must be a way for a chain to know about the validator set initially without risk of contamination or forgery.

Another question is the long-term governance of validators. How can we assert that there is no way to maliciously manipulate the set of validators over time? How do we seamlessly and trustlessly perform an update of validators?

The areas of research include consensus mechanisms, signature schemes and general problems in distributed systems.

### Forming the Problem Statement

As our exposure to this problem is still fairly fresh, our understanding and scope of the problem is narrow. This constricts our view of the problem (and other possible future vulnerabilities) and the range of possible ways to tackle them. As such we believe that understanding both our problem and the space better is paramount in being able to develop a more comprehensive picture on:
* Our design contraints
* Our intended core function
* Scope of future
* Avenues for vulnerability

which in tandem can aid us in formulating a more distinct problem statement around which we can elegantly design our mechanism.
