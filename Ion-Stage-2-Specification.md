# Ion Stage 2 Phase 1 Specification
The Ion Interoperability Framework provides a interface to perform interoperability across multiple turing-complete blockchains. Using the generalised framework specific use cases, such as atomic swaps, can be developed.

For a general overview of the framework please see the [Ion Stage 2 architecture document](https://github.com/clearmatics/ion/wiki/Ion-Stage-2-Architecture).

The Ion Interoperability Framework contains three components:
* Ion Hub Contract
* Ion Framework Contracts
* Modular Block Validation
 
This specification defines the implementation of the above components for the Ion Stage 2: Phase 1 proof of concept.

--------------------------------------------------------------------------------

## Ion Hub Contract
The Ion hub contract is where all construction and verification of state transitions is carried out. This section details how given a valid propagated data set, validation is covered in a later section, state transitions are handled by the Ion hub.

To verify the state of another chain we require being able to verify whether or not a specific transaction and thus it's related state transition actually took place. Verification of state transistions consists of a number of Patricia Trie proofs against the transaction and receipt roots contain in a specific block. The data needed to prove any state transition on another Ethereum blockchain are:
* Block Header (RLP encoding of the following array of items):
    * Tx root hash
    * TxReceipt root hash
* Block Hash

The Ion hub persists all block headers and hashes of valid blocks which can then be used by contracts to verify a state transition has occured on another blockchain.

The generic flow of an interaction with the Ion hub contract is depicted below:
![PlantUML model](./images/state-proof-overview.png)


### Storing State
In order to prove state of another chain, it first needs to exist on the chain.

As noted above, we only need to submit:
  * Block Header:
    - Transaction Root Hash
    - Receipt Root Hash
  * Block Hash

Blockheader and blockhash are stored separately, for ease of use, in two mappings:
#### m_blockhashes
```
Function: m_blockhashes
Purpose: Persists blockhashes against a boolean, allowing simple verification that a block is valid
```

#### m_blockheaders
```
Function: m_blockheaders
Purpose: Persists block header information reuqired for state proofs in mapping fo block hash to struct
```

Ion hub receives all blocks from validation contracts which has checked that the blocks submitted to it are valid. As long as a block has reached the Ion hub and is being persisted it is assumed to be valid and any state proofs made against it to be viable.

We define a simple contract interface for submitting state, which will be called by the validation contract as it registers and validates blocks:

#### addChain( _id )
```
Function: addChain
Purpose: Adds a new chain to persist the state of, called when a new chain is registered to the validation contract.
Arguments:
  * _id (bytes32: unique hash identifying the peer chain on the contract, typically the genesis hash)
```

Once a chain has been added whenever the validation receives a new block and successfully validates it, the validation contract updates two separate mappings which persist the data required for a state transition verification.

#### addBlockHash( _hash )
```
Function: addBlockHash
Purpose: Appends a hash to mapping of valid blockhashes to boolean, if a blockhash is true in this mapping it is considered valid
Arguements:
  * _hash (bytes32: hash of a specific block)
```

#### addBlockHeader( _hash, _txRootHash, _receiptRootHash )
```
Function: addBlockHeader
Purpose: Appends the transaction and root hash to a mapping of block hash to struct, required for the state transition proofs
Arguements:
  * _hash (bytes32: hash of a specific block)
  * _txRootHash (bytes32: transaction root hash of the block mapping)
  * _receiptRootHash (bytes32: receipt root hash of the block mapping)
```
These functions are called by the validation header once it has successfully validated a block, ensuring Ion only persists the data of valid blocks.

### Construction of State Proofs

To prove a state transition on one chain to perform an action on another we must be able to submit a proof of this transition occurring. This transition may be expressed as a transaction or as a receipt. Since world state is a product of applied state transitions of executed transactions, we cannot directly use this to construct a state proof. Instead we can tangibly extract a single transaction or receipt by hash and generate a proof that the item exists in its respective trie.

With a submitted state, `m_blockhash` and `m_blockheader`, we must construct a proof that can verify against this stored data. A correct proof must assert that:
  1. The specified item exists in the supplied trie
  2. The supplied trie hashes to the correct root hash and therefore the `m_blockhash`

As noted above there are multiple pieces of data that must be submitted to prove a state transition:
  * The item being proven (transaction or tx receipt)
  * An RLP-encoded array of items of the respective trie
  * A merkle patricia trie path to the item
  * The root hash of the trie that the item belongs to
  * The `m_blockhash` that the trie belongs to (to get the root hash)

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
  * `m_blockhash`

Using the RLP-encoded array of transactions, we can reform the transactions by encoding the bytes and subsequently using a merkle patricia trie proof with the path provided, we can verify whether the provided transaction exists in the trie. By using `m_blockhash` to fetch the expected `m_blockheader` data including the expected root hash of the transaction trie, we can verify if the constructed trie hashes to the expected root hash.

#### Transaction Receipt Trie Proof
Requires:
  * Receipt to prove
  * RLP-encoded array of receipt trie
  * Path to receipt in trie
  * `m_blockhash`

Using the RLP-encoded array of Transaction receipts, we can reform the receipts by decoding the bytes and subsequently using a merkle patricia trie proof with the path provided, we can verify whether the provided receipt exists in the trie. By using `m_blockhash` to fetch the expected `m_blockheader` data including the expected root hash of the receipt trie, we can verify if the constructed trie hashes to the expected root hash.

#### Trie Hash Proof
Requires:
  * RLP-encoded array of transaction trie
  * RLP-encoded array of receipt trie
  * `m_blockhash`

Similarly to the above, we reconstruct our tries using the RLP-encoded versions of them. We then use these tries to produce the root hashes of them respectively and verify via RLP encoding that they are valid constituents of the stored block header. Again we fetch the expected block header via the `m_blockhash`. We define a contract interface for verification of state:

#### CheckTxProof ( _id, _blockHash, _value, _parentNodes, _path )
```
Function: CheckTxProof
Purpose: Checks whether or not a transaction exists in the trie
Arguments:
    * param: _id (bytes32 Unique id of chain submitting block from)
    * param: _blockHash (bytes32 Block hash of block being submitted)
    * param: _value (bytes RLP-encoded transaction object array with fields defined as: )https://github.com/ethereumjs/ethereumjs-tx/blob/0358fad36f6ebc2b8bea441f0187f0ff0d4ef2db/index.js#L50
    * param: _parentNodes (bytes RLP-encoded array of all relevant nodes from root node to node to prove)
    * param: _path (bytes Byte array of the path to the node to be proven)
```

#### CheckReceiptProof ( _id, _blockHash, _value, _parentNodes, _path )
```
Function: CheckReceiptProof
Purpose: Checks whether or not a receipt exists in the trie
Arguments:
    * param: _id (bytes32 Unique id of chain submitting block from)
    * param: _blockHash (bytes32 Block hash of block being submitted)
    * param: _value (bytes RLP-encoded transaction object array with fields defined as: https://github.com/ethereumjs/ethereumjs-tx/blob/0358fad36f6ebc2b8bea441f0187f0ff0d4ef2db/index.js#L50)
    * param: _parentNodes (bytes RLP-encoded array of all relevant nodes from root node to node to prove)
    * param: _path (bytes Byte array of the path to the node to be proven)
```
#### CheckRootsProof ( _id, _blockHash, _txNodes, _receiptNodes )
```
Function: CheckRootsProof
Purpose: Checks whether the tries encode to the expected block header
    * param: _id (bytes32 Unique id of chain submitting block from)
    * param: _blockHash (bytes32 Block hash of block being submitted)
    * param: _txNodes (bytes RLP-encoded relevant nodes of the Tx trie)
    * param: _receiptNodes (bytes RLP-encoded relevant nodes of the Receipt trie)
```

Although the mechanism above describes a way for a native chain to assert a state transition of a foreign chain, we must allow a way for any action that requires a proof of a state transition on another chain to define an explicit dependence on the exact state transition expected. This is to prevent the execution of an action via the submission of a state proof of an unrelated state transition on the foreign chain.

To achieve this, we will require a number of assertions:
* That a contract will interface with the Ion State contract
* That a contract function is necessarily dependent on proof of a specific state transition as a condition for execution
* That a condition for execution includes usage of proofs only once per function that defines such proof as it's trigger
* That a contract function that requires a specific proof also requires a specific function to assert this proof

These assertions will outline the fundamental requirements of a contract that will be interoperable with the Ion protocol.

#### Ion Contract Overview

The Ion contract interface is the contract that holds the state about another chain. This contract will be the interface through which action contracts will verify their proofs against before performing any action. We intend for the Ion contract to hold state of an arbitrary number of chains and for any action contract to consume events from any relevant chain to them to perform actions. As such, we specify some characteristics that the Ion contract must fulfill:
* Contract must be able to hold state of multiple chains
* Contract must define functions that allow the submission of state
* Contract must define functions that allow action contracts to prove state against
* Contract must be able to identify peer chains by unique id

We define a specification of a basic Ion contract below:

```
contract Ion {

    bytes32 chainId;
    bytes32[] registeredChains;

    struct BlockHeader {
        bytes32 txRootHash;
        bytes32 receiptRootHash;
    }

    
    mapping (bytes32 => bool) public chains;
    mapping (bytes32 => bool) public m_blockhashes;
	mapping (bytes32 => BlockHeader) public m_blockheaders;

    constructor(bytes32 id) public {
        chainId = id;
    }

    function addChain(bytes32 id) {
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
This variable stores the `id` of the current chain that this contract is deployed to. This is used to identify this chain to other chains being interoperated with.

###### registeredChains
This is an array of `id`s of other chains that have been registered and will be interoperated with. Only implemented to allow users to query what chains are registered with the contract.

###### m_blockhashes
This defines a mapping between submitted blockhashes and a boolean. Should return `true` when block has been submitted to the Ion hub via a validation contract.

###### m_blockheaders
This defines a mapping between submitted valid blockhashes and a struct `BlockHeader` that persists the data required to perform a state transition proof.

##### Functions

###### constructor
Takes an `id` upon contract deployment that will be used to identify the target chain to other peer chains. This value must be checked by the contract deployer to ensure no other chain uses the specified `id` prior to deployment.

###### addChain
This function takes an `id` and adds it to the list `registeredChains` and mapping `chains` to keep a record of all other chains to be interacted with. If a chain is not included, block cannot be submitted for it nor can proofs be made.

###### CheckTxProof
This function should be called by an event consumption contract. An expected Tx will be provided and the rest of the proof which will be used to check against the known information about the specified block. Will return a boolean on whether the verification succeeded or not.

###### CheckReceiptProof
This function should be called by an event consumption contract. An expected receipt will be provided and the rest of the proof which will be used to check against the known information about the specified block. Will return a boolean on whether the verification succeeded or not.

###### CheckRootsProof
This function should be called by an event consumption contract. The proposed tx and receipt roots will be provided and checked if they exist in the specified block header

### Summary
Once all verification procedures are completed, we can proceed to executing any contract function desired. By allowing an arbitrary interface to verify state of another chain, we can allow the development of smart contracts to utilise the binding to external state in a powerful way. By requiring a user to provide a proof before being able to execute a function, we tie the state of one chain to that of another mimicking the finality of state on which traditional transactions are based on. As such we enable generic cross-chain interoperation on a large scale.

--------------------------------------------------------------------------------

## Ion Framework Contracts
The proof of state transitions are captured by the three proof steps:
* `CheckTxProof()`
* `CheckReceiptProof()`
* `CheckRootsProof()`

However, in order to execute a function that has a requirement or dependence on a specific state transition, it is necessary to be able to define the set of conditions under which the function will execute. This condition will be a description of the expected state transition on the foreign chain, the proof of which will become the trigger of the condition-bound execution.

As the Ion Stage 2 project **does not** have a specific use case interoperability between chains does not place any requirements on the contract that is being consumed. This allows interoperability with existing contracts without the need to perform rewriting.

There are two components of the framework contracts that require specifications to allow interoperability:
* Consumable Event API
* Ion Hub Contract

The consumable event API defines a structure for events that will be compatible for consumption. This specification should be followed when designing and developing other contracts that intend to be used for cross-chain interoperation. An event consumption contract definition implements the specific consumption interface via which any contract that requires state transition proofs to execute should implement. It outlines the core functionalities that must be included and defined when building contracts that intend to inteoperate with another chain. Contracts implementing this may be drastically different but must adhere to the generic designed pattern as is defined in this document.

The Ion hub contract definition describes the core functionalities required to store state about another chain and make proof verifications against the stored state.

In this architecture, the sequence flow of interaction is shown below:
![PlantUML model](./images/ion-framework-contract.png)

### Consumable Event API
Consumable event API allows for interoperability between any contract, agnostic of construction. Events to be consumed require definition of an event specific consumption contract.

Given an event to be consumed as below:
```
event Triggered(
    address caller
)
```

To consume this event the API should be constructed as an interface between the event consumption contract and the event verification contract. Example for the above event follows:
```
contract TriggerEventVerifier is EventVerifier {
    bytes eventSignature = keccak256("Triggered(address)");

    function verify(bytes20 contractEmittedAddress, bytes rlpReceipt, bytes20 expectedAddress) {
        ...
    }
}
```
#### Properties

##### Triggered
Event which is being emitted on a foreign chain.

##### eventSignature
Expected event signature should be defined here, so each new consumption contract requires a separate implementation of the TriggerEventVerifier. However this means that any existing contract can be interoperated with.

#### Functions

##### verify
Verification of the event signature takes place in this function. First checking whether the contract that emitted the event was correct. If execution is successful each piece of data contained within the event is retrieved, in the example given the `address caller` is found.

### Event Consumption Contract and Verification Interfaces
The Function contract is any contract that has functions that intend to be triggered by consumption of events from another chain. It intends to use or respond to an event on another chain to execute a function. We assume for simplicity that our action contract only possesses a single function to execute. It requires that the contract must possess some core functionality:
* Contract must interface with the Ion contract to make assertions of state via proofs
* Contract must define functions that describe mechnanisms for proofing of specific event type
* Contract must define functions that construct expected event for proof
* Contract must define functions to execute after consuming an event
* Contract must only consume an event once per execution of a function

```
contract Function is IonCompatible {
    TriggerEventVerifier verifier;

    constructor(address ionAddr, address verifierAddr) IonCompatible(ionAddr) public {
        verifier = TriggerEventVerifier(verifierAddr);
    }

    function execute() internal {
        ...
    }

    function verifyAndExecute(
        bytes32 chainId,
        bytes32 blockHash,
        bytes20 contractEmittedAddress,
        bytes path,
        bytes tx,
        bytes txNodes,
        bytes receipt,
        bytes receiptNodes,
        bytes20 expectedAddress
    ) public returns (bool) {
        assert( ion.CheckRootsProof(chainId, blockHash, txNodes, receiptNodes) );
        assert( ion.CheckTxProof(chainId, blockHash, tx, txNodes, path) );
        assert( ion.CheckReceiptProof(chainId, blockHash, receipt, receiptNodes, path) );

        if (verifier.verify(contractEmittedAddress, receipt, expectedAddress)) {
            execute();
            return true;
        } else {
            return false;
        }
    }
}
```

Interface to Ion:
```
contract IonCompatible {
    Ion internal ion;

    constructor(address ionAddr) public {
        ion = Ion(ionAddr);
    }
}
```

Event verification interface is as defined above.

#### Properties

##### ion
This is the Ion contract instance that we require to verify state against. We will check submitted proofs against the known state of a foreign chain stored in this contract.

#### Functions

##### constructor
This constructor initialises our Ion contract as described.

##### execute
This is the main function to be executed when an event is consumed. This contains all logic that intends to be run dependent on event emission on a foreign chain.

##### verifyAndExecute
This function is the only public function. Through the link with the Ion hub contract it initially performs the transaction, receipts and roots proofs followed by the event signature verification, executing if all pass successfully.

### Implementation

As noted above, the characteristics of event consumption and the possible requirement of each function consuming a different event, assuming that each event has a different structure, each function that consumes an event will require it's own specific function that can construct the expected event for proofing purposes. Second to this, each function that consumes an event must also equally persist information about which events have been consumed. The amount of architecture around each event-consumable function leads us to design the implementation of this to encapsulate each function into it's own contract containing all function-specific utilities and data.

We recommend an event-consuming function to be encapsulated in it's own contract and for contracts under the Ion protocol to implement the interfaces defined.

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

### Summary
With the specification, we can thus follow a guideline by which we can construct events and functional contracts that consume events to allow the development of Ion protocol-compliant contracts where any function can be programmed to interoperate with the events of another chain.

--------------------------------------------------------------------------------

## Block Validation Module
As described in the previous sections and [Ion Stage 2 architecture document](https://github.com/clearmatics/ion/wiki/Ion-Stage-2-Architecture) Ion Stage 2 verifuies the state transitions of chain A on chain B and vice-versa. Communication of separate chains is not part of the EVM core consensus protocol, therefore when the state of A is passed to B it must be verified through other means. In the architecture proposed anyone wishing to prove a state transition blocks must be passed between chains by indepedent actors which then are verified and persisted.

This presents two separate problems:
  1. Through what mechanism does chain A become aware of the state of chain B?
  2. Once chain A is aware of chain B how do we achieve secondary consensus of the passed state?

When a block is mined it is validated through the core consensus mechanism through which its chain operates. This means if a block is mined it can be considered as valid. Any solution proposed should leverage the core consensus mechanism of the chain from which state is being passed.

For chain A to receive the state of chain B, the data must cross the air gap that exists between the chains. As is discussed in following sections this state is verified through the passing of an entire block header. This can be passed as a simple data structure. The key issue is the verfication that this block is valid.

It is expected that the Actors who pass this state are simply individuals who wish to make a claim against an occurrence on another blockchain. This is currently unincentivised and permissionless. The only assumption is that the are able to submit commands to each blockchain.


### Modular Validation
As shown in the relevant architeture documents Ion stage 2 allows for interoperablilty with any consensus mechanism. However, each consensus mechanism requires that a new validation contract be written which gives adequate validation of the passed state. This could be implemented via a secondary layer of validation, such as separate signers, or a core consensus approach such as recovery of validator seals from IBFT consensus chains. For the initial phase 1 of Ion stage 2 the consensus mechanism used will be Clique Proof-of-Authority, however the generic interface by which the validation contract updates Ion with validated blocks would be identical for all consensus mechanisms.

A generic sequence flow diagram for validation module is as follows:
![PlantUML model](./images/validation-generic-flow.png)

#### Generic Validation Contract
```
contract Validation {
    address registeredIon;
    bytes32 public chainId;

    struct BlockHeader {
        uint256 blockHeight;
		bytes32 latestHash; 
		bytes32 prevBlockHash;
        bytes32 txRootHash;
        bytes32 receiptRootHash;
	}

    mapping (bytes32 => bool) public chains;
    mapping (bytes32 => mapping (bytes32 => bool)) public m_blockhashes;
	mapping (bytes32 => mapping (bytes32 => BlockHeader)) public m_blockheaders;

    constructor (bytes32 id) public {
		chainId = id;
	}

    function RegisterChain(bytes32 id, address ion, bytes32 genesisHash, ...) public {
        ...
    }

    function SubmitBlock(bytes32 id, ...) onlyRegisteredChains(_id) public {
        ...
    }

    function addBlockHeaderToChain(bytes32 id, bytes32 hash, bytes32 parentHash, bytes32 txRootHash, bytes32 receiptRootHash, uint256 height) internal {
        ...

    }

    function addBlockHashToChain(bytes32 id, bytes32 hash) internal {
        ...
    }

    modifier onlyRegisteredChains(bytes32 id) {
        ...
    }
}

```

#### Properties

##### constructor
This constructor initialises our Validation contract with the genesis hash or ID of the chain on which the contract is deployed. Additionally it also defines the Ion contract with which the validation should connect.

##### registeredIon
Stores the address of the Ion contract being connected to.

##### chainId
Genesis hash of the chain on which the Validation contract is deployed.

##### chains
An array of all the chains which are registered with this validation contract

##### m_blockhashes
Mapping of the chainId and block hash, returning a bool to show if a block has been validated by the contract already.

##### m_blockheaders
Mapping of chainId, blockhash and struct that persists the data needed to perform validation and update the Ion contracts. Different implementations of the validation contract may require additional information in the `BlockHeader` struct.

##### onlyRegisteredChains
Modifier that ensures only previously registered chains can be submitted to the validation contract.

#### Functions

##### RegisterChain
This function instantiates the interoperability between a new chain and the chain on which the validation contract is deployed. Additionally it establishes the link between the Validation and Ion contracts.

##### SubmitBlock
Users submit blocks for validation to this function. As each consensus mechanism will utilise very different forms of validation this may be very different between contracts. However the function is responsible for calling both `addBlockHeaderToChain` and `addBlockHashToChain` which must remain identical to allow the Ion contract to be updated.

##### addBlockHeaderToChain
Called by `SubmitBlock` updating the Ion contract with the blockheader information of a validated block.

##### addBlockHashToChain
Called by `SubmitBlock` updating the Ion contract with the blockhash of a validation block.


#### Validation Contract - Clique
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

### Summary
