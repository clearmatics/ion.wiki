# Ion Stage 2 Phase 1 Specification
The Ion Interoperability Framework provides a interface to perform interoperability across multiple turing-complete blockchains. Using the generalised framework specific use cases, such as atomic swaps, can be developed.

For a general overview of the framework please see the [Ion Stage 2 architecture document](https://github.com/clearmatics/ion/wiki/Ion-Stage-2-Architecture).

The Ion Interoperability Framework contains three components:
* [Ion Hub Contract](https://github.com/clearmatics/ion/wiki/Ion-Stage-2-Specification#ion-hub-contract)
* [Ion Framework Contracts](https://github.com/clearmatics/ion/wiki/Ion-Stage-2-Specification#ion-framework-contracts)
* [Modular Block Validation](https://github.com/clearmatics/ion/wiki/Ion-Stage-2-Specification#block-validation-module)
 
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

#### addChain( id )
```
Function: addChain
Purpose: Adds a new chain to persist the state of, called when a new chain is registered to the validation contract.
Arguments:
  * id (bytes32: unique hash identifying the peer chain on the contract, typically the genesis hash)
```

Once a chain has been added whenever the validation receives a new block and successfully validates it, the validation contract updates two separate mappings which persist the data required for a state transition verification.

#### addBlockHash( hash )
```
Function: addBlockHash
Purpose: Appends a hash to mapping of valid blockhashes to boolean, if a blockhash is true in this mapping it is considered valid
Arguements:
  * hash (bytes32: hash of a specific block)
```

#### addBlockHeader( hash, txRootHash, receiptRootHash )
```
Function: addBlockHeader
Purpose: Appends the transaction and root hash to a mapping of block hash to struct, required for the state transition proofs
Arguements:
  * hash (bytes32: hash of a specific block)
  * txRootHash (bytes32: transaction root hash of the block mapping)
  * receiptRootHash (bytes32: receipt root hash of the block mapping)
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

#### CheckTxProof ( id, blockHash, value, parentNodes, path )
```
Function: CheckTxProof
Purpose: Checks whether or not a transaction exists in the trie
Arguments:
    * param: id (bytes32 Unique id of chain submitting block from)
    * param: blockHash (bytes32 Block hash of block being submitted)
    * param: value (bytes RLP-encoded transaction object array with fields defined as: )https://github.com/ethereumjs/ethereumjs-tx/blob/0358fad36f6ebc2b8bea441f0187f0ff0d4ef2db/index.js#L50
    * param: parentNodes (bytes RLP-encoded array of all relevant nodes from root node to node to prove)
    * param: path (bytes Byte array of the path to the node to be proven)
```

#### CheckReceiptProof ( id, blockHash, value, parentNodes, path )
```
Function: CheckReceiptProof
Purpose: Checks whether or not a receipt exists in the trie
Arguments:
    * param: id (bytes32 Unique id of chain submitting block from)
    * param: blockHash (bytes32 Block hash of block being submitted)
    * param: value (bytes RLP-encoded transaction object array with fields defined as: https://github.com/ethereumjs/ethereumjs-tx/blob/0358fad36f6ebc2b8bea441f0187f0ff0d4ef2db/index.js#L50)
    * param: parentNodes (bytes RLP-encoded array of all relevant nodes from root node to node to prove)
    * param: path (bytes Byte array of the path to the node to be proven)
```
#### CheckRootsProof ( id, blockHash, txNodes, receiptNodes )
```
Function: CheckRootsProof
Purpose: Checks whether the tries encode to the expected block header
    * param: id (bytes32 Unique id of chain submitting block from)
    * param: blockHash (bytes32 Block hash of block being submitted)
    * param: txNodes (bytes RLP-encoded relevant nodes of the Tx trie)
    * param: receiptNodes (bytes RLP-encoded relevant nodes of the Receipt trie)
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
```
Property:   Struct
Purpose:    Persist block header data required to perform a proof of state transistion. As this data will be passed RLP-encoded, once decoded, it will be populated into this struct for ease of access.
Arguments:  
    * txRootHash
    * receiptRootHash
```

###### chainId
```
Property:   Variable
Purpose:    Stores the id of the blockchain on which contract is deployed. This is used to identify this chain to other chains being interoperated with.
```

###### registeredChains
```
Property:   Variable Array
Purpose:    Array of all id's of blockchains that have been registered and will be interoperated with. Only implemented to allow users to query what chains are registered with the contract.
```

###### chains
```
Property:   Mapping
Purpose:    Maps all id's of blockchains that have been registered and can be interoperated with returning true or false if registered or not respectively.
Arguements:
    * id (bytes32) -> (boolean)
```

###### m_blockhashes
```
Property:   Mapping
Purpose:    This defines a mapping between submitted blockhashes and a boolean. Should return `true` when block has been submitted to the Ion hub via a validation contract.
Arguments:
    * blockhash (bytes32) -> (boolean)
```

###### m_blockheaders
```
Property:   Mapping
Purpose:    This defines a mapping between submitted valid blockhashes and a struct `BlockHeader` that persists the data required to perform a state transition proof.
Arguments:
    * blockhash (bytes32) -> blockheader (struct)
```

##### Functions

###### constructor
```
Function: Constructor
Purpose: Takes an id upon contract deployment that will be used to identify the target chain to other peer chains. This value must be checked by the contract deployer to ensure no other chain uses the specified `id` prior to deployment.
Arguments:
    * id (bytes32) genesis hash of the chain on which the Ion contract is deployed
```


###### addChain
```
Function:   addChain
Purpose:    This function takes an id and adds it to the list registeredChains and mapping chains to keep a record of all other chains to be interacted with. If a chain is not included, block cannot be submitted for it nor can proofs be made. Called by the validation module.
Arguments:
    * id (bytes32) genesis hash of the chain that is being added to Ion hub contract
```

###### CheckTxProof
```
Function: CheckTxProof
Purpose: Checks whether or not a transaction exists in the trie
Arguments:
    * id (bytes32 Unique id of chain submitting block from)
    * blockHash (bytes32 Block hash of block being submitted)
    * value (bytes RLP-encoded transaction object array with fields defined as: )https://github.com/ethereumjs/ethereumjs-tx/blob/0358fad36f6ebc2b8bea441f0187f0ff0d4ef2db/index.js#L50
    * parentNodes (bytes RLP-encoded array of all relevant nodes from root node to node to prove)
    * path (bytes Byte array of the path to the node to be proven)
```

###### CheckReceiptProof
```
Function: CheckReceiptProof
Purpose: Checks whether or not a receipt exists in the trie
Arguments:
    * id (bytes32 Unique id of chain submitting block from)
    * blockHash (bytes32 Block hash of block being submitted)
    * value (bytes RLP-encoded transaction object array with fields defined as: https://github.com/ethereumjs/ethereumjs-tx/blob/0358fad36f6ebc2b8bea441f0187f0ff0d4ef2db/index.js#L50)
    * parentNodes (bytes RLP-encoded array of all relevant nodes from root node to node to prove)
    * path (bytes Byte array of the path to the node to be proven)
```
###### CheckRootsProof
```
Function: CheckRootsProof
Purpose: Checks whether the tries encode to the expected block header
    * id (bytes32 Unique id of chain submitting block from)
    * blockHash (bytes32 Block hash of block being submitted)
    * txNodes (bytes RLP-encoded relevant nodes of the Tx trie)
    * receiptNodes (bytes RLP-encoded relevant nodes of the Receipt trie)
```

### Summary
Once all verification procedures are completed, we can proceed to executing any contract function desired. By allowing an arbitrary interface to verify state of another chain, we can allow the development of smart contracts to utilise the binding to external state in a powerful way. By requiring a user to provide a proof before being able to execute a function, we tie the state of one chain to that of another mimicking the finality of state on which traditional transactions are based on. As such we enable generic cross-chain interoperation on a large scale.

--------------------------------------------------------------------------------

## Ion Framework Contracts
The proof of state transitions are captured by the three proof steps:
* `CheckTxProof()`
* `CheckReceiptProof()`
* `CheckRootsProof()`

However, in order to execute a function that has a requirement or dependence on a specific state transition, it is necessary to be able to define the set of conditions under which the function will execute. This condition will be a description of the expected state transition on the foreign chain, the proof of which will become the trigger of the condition-bound execution.

As the Ion Stage 2 project **does not** have a specific use case interoperability between chains does not place any requirements on the contract that is being consumed. This allows existing contracts to interoperate without the need to rewrite the contract anyhow.

There are two components of the framework contracts that require specifications to allow interoperability:
* Consumable Event API
* Ion Hub Contract

The consumable event API defines a structure for the consumption of emitted events. This specification should be followed when designing and developing contracts that are used in cross-chain interoperation. An event consumption contract definition implements the specific consumption interface which every contract, that requires state transition proofs to execute, should implement. Contracts implementing this may have radically different use cases but must adhere to the generic design pattern defined in this document.

The Ion hub contract definition describes the core functionalities required to store state about another chain and make proof verifications against this persisted state.

Following this architecture specification the sequence flow of event contract interaction is shown below:
![PlantUML model](./images/ion-framework-contract.png)

### Consumable Event API
Consumable event API allows for interoperability between any contract, agnostic of construction. Events to be consumed require definition of an event specific consumption contract.

Given an event to be consumed:
```
event Triggered(address caller)
```

To consume this event the API should be constructed as an interface between the event consumption contract and the event verification contract. Example for the above event `Triggered()` follows:
```
contract TriggerEventVerifier is EventVerifier {
    bytes eventSignature = keccak256("Triggered(address)");

    function verify(bytes20 contractEmittedAddress, bytes rlpReceipt, bytes20 expectedAddress) {
        ...
    }
}
```
##### Properties

###### Triggered
```
Property:   Event
Purpose:    Event which is being emitted on a foreign chain, just the address of the function caller.
```

###### eventSignature
```
Property:   Constant
Purpose:    Expected event signature should be defined here, so each new consumption contract requires a separate implementation of the TriggerEventVerifier. However this means that any existing contract can be interoperated with.
```

##### Functions

###### verify
```
Function:   verify
Purpose:    Verification of the event signature takes place in this function. First checking whether the contract that emitted the event was correct. If execution is successful each piece of data contained within the event is retrieved, in the example given the `address caller` is found.
Arguments:
    * contractEmittedAddress (bytes20)
    * rlpReceipt (bytes)
    * expectedAddress (bytes20)
```

### Event Consumption Contract and Verification Interfaces
The Function contract is any contract that has functions that intend to be triggered by consumption of events from another chain. It intends to use or respond to an event on another chain to execute a function. We assume for simplicity that our action contract only possesses a single function to execute. It requires that the contract must possess some core functionality:
* Contract must interface with the Ion contract to make assertions of state via proofs
* Contract must define functions that describe mechanisms for proving specific event types
* Contract must define functions that construct expected event for proof
* Contract must define functions to execute after consuming an event

**Note:** Depending on use case it is likely contract should only consume an event once per execution of a function, but this is not a generic requirement.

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
```
Property:   Contract Instance
Purpose:    This is the Ion contract instance that we require to verify state against. We will check submitted proofs against the known state of a foreign chain stored in this contract.
```

#### Functions

##### constructor
```
Function:   constructor
Purpose:    This constructor creates the link between verification and the Ion hub contract, creating an Instance of the deployed Ion contract.
Arguments:  
    * ionAddr (address) address of the deployed Ion contract
```

##### execute
```
Function:   execute
Purpose:    This is the main function to be executed when an event is consumed. This contains all logic that intends to be run dependent on event emission on a foreign chain.
Arguments:
    * N/A depends on logic required for execution
```

##### verifyAndExecute
```
Function:   verifyAndExecute
Purpose:    This function is the only public function. Through the link with the Ion hub contract it initially performs the transaction, receipts and roots proofs followed by the event signature verification, executing if all pass successfully.
Arguments:
        * chainId (bytes32) id of the chain being interoperated with
        * blockHash (bytes32) blockhash in which the state transition occurred
        * contractEmittedAddress (bytes20) account address that triggered event of state transition
        * path (bytes) Patricia merkle trie proof
        * tx (bytes) transaction hash of the state transition
        * txNodes (bytes) 
        * receipt (bytes) 
        * receiptNodes (bytes) 
        * expectedAddress (bytes20) 
```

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
As described in the previous sections and [Ion Stage 2 architecture document](https://github.com/clearmatics/ion/wiki/Ion-Stage-2-Architecture) Ion Stage 2 verifuies the state transitions of chain A on chain B and vice-versa. Communication of separate chains is not part of the EVM core consensus protocol, therefore when the state of A is passed to B it must be verified through other means. In the architecture proposed anyone wishing to prove a state transition blocks must be passed between chains by independent actors which then are verified and persisted.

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

    function RegisterChain(bytes32 id, bytes32 genesisHash, ...) public {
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
```
Property:   constructor
Purpose:    This constructor initialises our Validation contract with the genesis hash or ID of the chain on which the contract is deployed. Additionally it also defines the Ion contract with which the validation should connect.
```


##### registeredIon
```
Property:   registeredIon
Purpose:    Stores the address of the Ion contract being connected to.
```


##### chainId
```
Property:   chainId
Purpose:    Genesis hash of the chain on which the Validation contract is deployed.
```


##### chains
```
Property:   chains
Purpose:    An array of all the chains which are registered with this validation contract
```


##### m_blockhashes
```
Property:   m_blockhashes
Purpose:    Mapping of the chainId and block hash, returning a bool to show if a block has been validated by the contract already.
```


##### m_blockheaders
```
Property:   m_blockheaders
Purpose:    Mapping of chainId, blockhash and struct that persists the data needed to perform validation and update the Ion contracts. Different implementations of the validation contract may require additional information in the `BlockHeader` struct.
```


##### onlyRegisteredChains
```
Function:   onlyRegisteredChains
Purpose:    Modifier that ensures only previously registered chains can be submitted to the validation contract.
Arguments:  

```

#### Functions

##### RegisterChain
```
Function:   RegisterChain
Purpose:    This function instantiates the interoperability between a new chain and the chain on which the validation contract is deployed. Additionally it establishes the link between the Validation and Ion contracts.
Arguments:  

```

##### SubmitBlock
```
Function:   SubmitBlock
Purpose:    Users submit blocks for validation to this function. As each consensus mechanism will utilise very different forms of validation this may be very different between contracts. However the function is responsible for calling both `addBlockHeaderToChain` and `addBlockHashToChain` which must remain identical to allow the Ion contract to be updated.
Arguments:  

```

##### addBlockHeaderToChain
```
Function:   addBlockHeaderToChain
Purpose:    Called by `SubmitBlock` updating the Ion contract with the blockheader information of a validated block.
Arguments:  

```

##### addBlockHashToChain
```
Function:   addBlockHashToChain
Purpose:    Called by `SubmitBlock` updating the Ion contract with the blockhash of a validation block.
Arguments:  

```


### Summary
The generic framework described above allows users to design and implement a validation module for use with Ion for any consensus mechanism. Different validation modules may have stronger or weaker finality and governance of block validation however the scheme allows for users to create contracts as they deem appropriate.

For the Ion Stage 2 Phase 1 an implementation of the validation module using [Clique Proof of Authority](https://github.com/ethereum/EIPs/issues/225) has been released. For more detail of this specific implementation please see [here](https://github.com/clearmatics/ion/wiki/Validation-Module-Clique).
