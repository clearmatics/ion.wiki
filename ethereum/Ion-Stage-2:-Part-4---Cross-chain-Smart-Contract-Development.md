# Ion Stage 2: Part 4 - Cross-chain Smart Contract Development

In this fourth and final part in our blog series we delve into the details of how to develop cross-chain interacting smart contracts that leverage the Ion framework.

We've learnt in parts 2 and 3 how we've designed and constructed the Ion framework to facilitate a linkage and dependence on state and events between different blockchains and blockchain systems. The framework sets up the environment with all the data we need to make assertions of a transaction and its associated state transition to exist and provides a simple interface to make these proofs.

How can we utilise the interface to plug our own smart contracts to interact across chains? From a smart contract perspective, our aim is to be able to execute a smart contract function call if and only if we can correctly assert that an expected event existed in a certain transaction in a given block from another chain. The interface provided to us by our block store contract allows basic access to a block to make these checks and return the result of it. Naïvely, we simply need to pass a proof to the function, this proof is checked against the block held by querying the block store contract, and continuing execution of the function if the proof verification returns true and reverting otherwise.

This is the basic flow of how a smart contract would interacting with the Ion framework. There are a few more details that need to be considered when implementing such smart contracts.

## Determining a Use case

Knowing the purpose of a cross-chain interacting smart contract and the way it interacts with other contracts on other chains is paramount to beginning the development. Firstly we must know what contracts our will interact with i.e. what events are we consuming and what are we asserting? If you are not intending to interact with already existing smart contracts and only intending to interact with different deployments of your contract then this is an easier task. However we first must know what events our contract will consume and what functionality we intend to execute upon consumption.

Maybe it's an atomic swap contract or maybe it's a conditional payment, in any case we want to do something if a specific transaction has performed an expected state transition on another chain.

## Sketching the skeleton

Knowing what we intend to do is the beginning. Now we must start generating our functional skeleton. To assert a specific state transition through the consumption of an event we must first know the event signature, and decode it in order to assert the expected parameters. This is what allows us to derive dependence upon the transaction by expanding the contents of it to obtain metadata about its execution; otherwise all data is obfuscated behind a single transaction hash that tells us nothing of what actually occurred. Decoding events allow us to check the parameters of them as part of our verification procedure to ensure what happened and the event we're consuming is what we expect before we execute our own methods.

Now we have a list of relevant events that we intend to consume, we can now start thinking about the user interface to your smart contract and which functions will be exposed for interaction and what events they consume. For simplicity let's say we want to develop a smart contract in solidity, `Function.sol`, with a single function, `execute`, that we want to call after the consumption of an event. The event being consumed has a signature of `Triggered(address)` where the address in the event parameter is the caller of the function that emitted the event. For each function we wish to create that consumes an event, this procedure is an important part of the process in understanding what events it consumes (i.e. how it interacts or draws dependence on other contracts) and what functionality we are implementing based on it.

## Event Verifiers

The general structure and high-level interactions are now known but before writing the smart contract, we are missing a vital part of the puzzle. In order to consume events we need event verifiers. What are event verifiers?

We've identified the set of events that we'll intend on consuming and consumption consists of a verification procedure of an event existing in a transaction with the expected parameters. In order to perform this checking we must be able to decode the events as mentioned before, and to do this we use the event signature. With this event signature we can filter the receipts of a transaction to return us the specific event we care about, if it exists. Once we've filtered, we can use the returned event to check the data contained in the parameters against any expected values to ensure that the transaction did (or did not do) something relevant to us. Event verifiers are smart contracts that provide an interface to decode and check the parameters in an event of a certain type.

Each event type that we intend to consume needs to have its associated event verifier to decode and verify it. Since they are event signature specific, the same verifier may be used by multiple different use-case contracts that require the consumption of an event with that signature. Thus a verifier of a certain event type only needs to be written once and its usage shared amongst those that require it. What does an event verifier look like?


### Base Verifier

Below is the base event verifier class that all event-specific verifiers should inherit from. This provides the required `retrieveLog` function that all event verifiers will use to filter, from a set of RLP-encoded receipts, the relevant event by signature whilst asserting that the event was emitted from a contract origin expected.

```solidity
import "./libraries/RLP.sol";
import "./libraries/SolidityUtils.sol";

/*
    EventVerifier

    This contract is the basic global EventVerifier interface that all specific event verifiers must inherit from.

    It supplies a function `retrieveLog` that will output the relevant log for a specified event signature from the
    provided receipts. Each specific verifier that inherits this contract must hold knowledge of the event signature it
    intends to consume which will be passed to the retrieval function for log separation.
*/

contract EventVerifier {
    /*
        retrieveLog
        param: _eventSignature (bytes32) Hash representing the event signature of the event type to be consumed
        param: _contractEmittedAddress (bytes20) Address of the contract expected to have emitted the event
        param: _rlpReceipt (bytes) RLP-encoded receipt containing the relevant logs

        returns: log (RLP.RLPItem[]) Decoded log object in the form [ contractAddress, topics, data ]

        This decodes an RLP-encoded receipt and trawls through the logs to find the event that matches the event
        signature required and checks if the event was emitted from the correct source. If no log could be found with
        the relevant signature or emitted from the expected source the execution fails with an assert.

        If a log is not found, an `assert(false)` consumes all the gas and fails the transaction in order to incentivise
        submission of proper data.
    */
    function retrieveLog(bytes32 _eventSignature, bytes20 _contractEmittedAddress, bytes _rlpReceipt)
        internal returns (RLP.RLPItem[])
    {
        /*  Decode the receipt into it's consituents and grab the logs with it's known position in the receipt
            object and proceed to decode the logs also.
        */
        RLP.RLPItem[] memory receipt = RLP.toList(RLP.toRLPItem(_rlpReceipt));
        RLP.RLPItem[] memory logs = RLP.toList(receipt[3]);

        /*  The receipts could contain multiple event logs if a single transaction emitted multiple events. We need to
            separate them and locate the relevant event by signature.
        */
        for (uint i = 0; i < logs.length; i++) {
            RLP.RLPItem[] memory log = RLP.toList(logs[i]);
            RLP.RLPItem[] memory topics = RLP.toList(log[1]);

            bytes32 containedEventSignature = RLP.toBytes32(topics[0]);
            if (containedEventSignature == _eventSignature) {
                // If event signature is found, check the contract address it was emitted from
                bytes20 b20_emissionSource = SolUtils.BytesToBytes20(RLP.toData(log[0]), 0);
                assert( b20_emissionSource == _contractEmittedAddress);
                return log;
            }
        }
        assert( false );
    }

}
```

### Event-specific Verifiers

All event-specific verifiers should inherit the base `EventVerifier` contract and keep an immutable copy of the event signature it pertains to which identifies what event each verifier intends to consume. For our example where we will consume an event with a signature of `Triggered(address)` the below is an implementation of an event verifier for this.

```solidity
import "./libraries/RLP.sol";
import "./libraries/SolidityUtils.sol";
import "./EventVerifier.sol";

/*
    TriggerEventVerifier

    Inherits from `EventVerifier` and verifies `Triggered` events.

    From the provided logs, we separate the data and define checks to assert certain information in the event and
    returns `true` if successful.

    Contracts similar to this that verify specific events should be designed only to verify the data inside the
    supplied events with similarly supplied expected outcomes. It is only meant to serve as a utility to perform defined
    checks against specific events.
*/
contract TriggerEventVerifier is EventVerifier {
    bytes32 eventSignature = keccak256("Triggered(address)");

    function verify(bytes20 _contractEmittedAddress, bytes _rlpReceipt, bytes20 _expectedAddress) public returns (bool) {
        // Retrieve specific log for given event signature
        RLP.RLPItem[] memory log = retrieveLog(eventSignature, _contractEmittedAddress, _rlpReceipt);

        // Split logs into constituents. Not all constituents are used here
        bytes memory contractEmittedEvent = RLP.toData(log[0]);
        RLP.RLPItem[] memory topics = RLP.toList(log[1]);
        bytes memory data = RLP.toData(log[2]);

        /*
        This section below is specific to this event verifier and checks the relevant data.
        In this event we only expect a single un-indexed address parameter which will be present in the data field.
        The data field pads it's contents if they are less than 32 bytes. Therefore we know that our address parameter
        exists in the 20 least significant bytes of the data field.

        We copy the last 20 bytes of our data field to a bytes20 variable to compare against the supplied expected
        parameter in the event from our function call. This acts as our conditional check that the event called is what
        the user expects.
        */
        bytes20 b20_address = SolUtils.BytesToBytes20(data, data.length - 20);
        assert( b20_address == _expectedAddress );

        /*
        Once verified, the logs of this specific event are proven as true and returns as such. Else, the execution
        reverts.
        */
        return true;
    }

}
```

As shown, we have a local variable that encodes which event signature this verifier cares about and then uses it as part of the `retrieveLog` function call to retrieve the RLP-encoded event in the receipts. Our event-to-be-consumed contains a single parameter `address`. We want our use-case function to execute only if a certain address had called that function and emitted the event. Here we assert that the address contained in the event is indeed one that we expected as passed into the verify function as `_expectedAddress`. We also assert the source contract address that emitted the event. Since different contracts can emit identical events, part of our check must ensure we are consuming the event from the correct place.

## Use-case Implementation

Now that we have all our necessary contracts, we can start building our use-case contract. We know that our contract needs to fulfill some functionality:

* Must execute a function upon successful consumption of expected event
* Must pass proofs and expectations to EventVerifier(s) to consume event
* Must pass proofs to block store contract to assert transaction and receipt exist in block

Therefore our contract must be able to access:

* Block Store contract for transaction and receipt checking
* All relevant EventVerifiers for event consumption

So our initial naïve contract structure would look like the following:

```solidity
contract TriggerEventVerifier {
    function verify(bytes20 _contractEmittedAddress, bytes _rlpReceipt, bytes20 _expectedAddress) public returns (bool);
}

contract Function is IonCompatible {

    /*  The event verifier for the specific event being consumed. Each event would require a different event verifier to
        be deployed and each consumer would reference the relevant verifier to prove logs. */
    TriggerEventVerifier verifier;

    /*  Constructor. Requires Ion contract address and all used event verifier contract addresses. In this case we only
        use one verifier. */
    constructor(address _ionAddr, address _verifierAddr) IonCompatible(_ionAddr) public {
        verifier = TriggerEventVerifier(_verifierAddr);
    }
}

contract IonCompatible {
    /*  The Ion contract that proofs would be made to. Ensure that prior to verification attempts that the relevant
        blocks have been submitted to the Ion contract. */
    Ion internal ion;

    constructor(address ionAddr) public {
        ion = Ion(ionAddr);
    }
}
```

Where `Ion` is the block store contract. We also need to provide a contract interface for the event verifier so it has knowledge of the methods when attempt to make calls to it after creating a local reference.

Next we can add our function that will execute upon correct checking of all requisites.

```solidity
contract TriggerEventVerifier {
    function verify(bytes20 _contractEmittedAddress, bytes _rlpReceipt, bytes20 _expectedAddress) public returns (bool);
}

contract Function is IonCompatible {

    /*  The event verifier for the specific event being consumed. Each event would require a different event verifier to
        be deployed and each consumer would reference the relevant verifier to prove logs. */
    TriggerEventVerifier verifier;

    /*  Constructor. Requires Ion contract address and all used event verifier contract addresses. In this case we only
        use one verifier. */
    constructor(address _ionAddr, address _verifierAddr) IonCompatible(_ionAddr) public {
        verifier = TriggerEventVerifier(_verifierAddr);
    }

    /* Custom event that fires when execution is performed successfully. */
    event Executed();

    /* This is the function that is intended to be executed upon successful verification of proofs */
    function execute() internal {
        emit Executed();
    }
}
```

However we only want the function to execute once we've successfully made all checks. This part is the hard bit.

In order to make proofs against the existence of a transaction and a receipt in a block there needs to be certain data submitted:

* RLP-Encoded Tx object of the transaction to be checked
* RLP-Encoded set of relevant Txs as part of the merkle patricia proof of the Tx
* Path to the Tx in the trie, as an RLP-encoded transaction index of the tx. The receipt shares this path.
* RLP-Encoded Receipt object of the transaction to be checked
* RLP-Encoded set of relevant Receipts as part of the merkle patricia proof of the receipt

The block store contract holds both Tx trie roots and receipt trie roots. Using the proof data submitted, we can perform merkle patricia trie proofs against those trie roots with the data supplied to assert if the transaction exists in the tx trie root and if the receipt exists in the receipt trie root. The block store contract will already provide the interface to make these checks so our contract now looks like this:

```solidity

contract Function is IonCompatible {

    /*  The event verifier for the specific event being consumed. Each event would require a different event verifier to
        be deployed and each consumer would reference the relevant verifier to prove logs. */
    TriggerEventVerifier verifier;

    /*  Constructor. Requires Ion contract address and all used event verifier contract addresses. In this case we only
        use one verifier. */
    constructor(address _ionAddr, address _verifierAddr) IonCompatible(_ionAddr) public {
        verifier = TriggerEventVerifier(_verifierAddr);
    }

    /* Custom event that fires when execution is performed successfully. */
    event Executed();

    /* This is the function that is intended to be executed upon successful verification of proofs */
    function execute() internal {
        emit Executed();
    }

    function verifyAndExecute(
        bytes32 _chainId,
        bytes32 _blockHash,
        bytes _path,
        bytes _tx,
        bytes _txNodes,
        bytes _receipt,
        bytes _receiptNodes
    ) public returns (bool) {
        assert( ion.CheckRootsProof(_chainId, _blockHash, _txNodes, _receiptNodes) );
        assert( ion.CheckTxProof(_chainId, _blockHash, _tx, _txNodes, _path) );
        assert( ion.CheckReceiptProof(_chainId, _blockHash, _receipt, _receiptNodes, _path) );

        execute();
    }
}
```

Now we need to make event consumption checks against the event verifier with our expected data.

```solidity

contract Function is IonCompatible {

    /*  The event verifier for the specific event being consumed. Each event would require a different event verifier to
        be deployed and each consumer would reference the relevant verifier to prove logs. */
    TriggerEventVerifier verifier;

    /*  Constructor. Requires Ion contract address and all used event verifier contract addresses. In this case we only
        use one verifier. */
    constructor(address _ionAddr, address _verifierAddr) IonCompatible(_ionAddr) public {
        verifier = TriggerEventVerifier(_verifierAddr);
    }

    /* Custom event that fires when execution is performed successfully. */
    event Executed();

    /* This is the function that is intended to be executed upon successful verification of proofs */
    function execute() internal {
        emit Executed();
    }

    function verifyAndExecute(
        bytes32 _chainId,
        bytes32 _blockHash,
        bytes20 _contractEmittedAddress,
        bytes _path,
        bytes _tx,
        bytes _txNodes,
        bytes _receipt,
        bytes _receiptNodes,
        bytes20 _expectedAddress
    ) public returns (bool) {
        assert( ion.CheckRootsProof(_chainId, _blockHash, _txNodes, _receiptNodes) );
        assert( ion.CheckTxProof(_chainId, _blockHash, _tx, _txNodes, _path) );
        assert( ion.CheckReceiptProof(_chainId, _blockHash, _receipt, _receiptNodes, _path) );

        if (verifier.verify(_contractEmittedAddress, _receipt, _expectedAddress)) {
            execute();
            return true;
        } else {
            return false;
        }
    }
}
```

Since we need to assert the correct emission source and any expected event parameter values, these are extra data that need to be passed to the verification function. As shown, a single function will query the block store contract to assert the state transition exists, then consume the contained relevant event with expected data and then execute some required process once they all pass. With this we can encode any behaviour to derive dependence on the state from another chain.

The interfaces provide easy access to both state transition verification of a block but also easy event decoding and parameter checks.

## Build your own contracts!

All the code included above can be found at our repository [here](https://github.com/clearmatics/ion/tree/ion-stage-2/contracts) with tests that ensure they are working correctly.

It's time to put what you've learnt here to the test! So let's summarise how you could go about writing your own cross-chain smart contracts using the Ion framework.

1. Know what events you intend to consume. You can't interact with other contracts without first knowing which ones they are and what events they emit.
2. Write and deploy event verifiers. If the event verifiers you need to consume events haven't already been written and deployed you'll need to do it yourself.
3. Ensure the block store contract and the event verifiers are deployed. In order to use Ion, you'll need to find the deployed reference to the block store contract otherwise you'll have no blocks to verify against.
4. Write your intended functionality. With all the above done, you can write your contract with the functionality you intend whilst implementing all the necessary checks to ensure that you're truly interacting with events from another chain.
5. Test and Deploy your contracts! Ensure that your functionality works as you intend without any unintended consequences. Check thoroughly as coding cross-chain smart contracts require more thought in terms of attack vectors that arise from the possible vulnerabilities introduced by varying validation schemes. When all is working, deploy!

We've deployed a basic contract that emits the `Triggered(address)` event we've been working with on the Rinkeby test network at `0x61621bcf02914668f8404c1f860e92fc1893f74c`. An function call that emitted the event is contained in the transaction `0xafc3ab60059ed38e71c7f6bea036822abe16b2c02fcf770a4f4b5fffcbfe6e7e`. You can attempt to make verifications of this yourself and 'interoperate' with the public test network!

This is all still a work in progress and we'd love your feedback and contribution over on [Github](https://github.com/clearmatics/ion).

Thanks for reading and we hope you've learnt something.