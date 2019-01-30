# Ion Stage 2 Phase 1 Architecture
This document describes the overall architecture of Ion Interoperability framework.

## Ion Interoperability Framework
Ion Stage 2 separates the cross chain payment use case from the interoperability solution. Focus has moved away from pure atomic exchange of value across chains, towards a mechanism to prove state across chains. This facilitates interoperability on a much larger scale than simply value transactions.

As we move towards a universal model of blockchain interoperability, the core design of Ion Stage 2 revolves around continuous execution of functions across turing-complete blockchains. This requires that the execution of a function on blockchain A is able to be trigger the execution of another function on blockchain B, known as event emission and consumption respectively. 

Phase 1 involves our PoC of implementing a validation contract that replicates the Clique (Proof of Authority) consensus mechanism in order to verify correct incoming blocks.

To consume an event that occurred on chain A we must be able to verify the successful execution of the specific transaction on chain B. Proving on chain B that a transaction occurred on chain A requires three separate but linked steps:
1. Propogation of the state of chain A to chain B
2. Proof that the state transition occurred
3. Execution of a function if state transition is proven

To enable this the Ion interoperability framework is separated into three key components:
* Ion Hub Contract
* Modular Validation Scheme
* Ion Framework Contracts

The Ion hub contract serves as the central interface for interoperability on the blockchain on which the Ion contract is deployed. The Ion contract has the responsibility:
* Persist data required to perform a transaction proof of validated blocks
* Generic interface for event consumption contracts to utilise
* Ability for validation schemes to supply valid blocks and register blockchain for interoperation

Modular validation scheme allows the Ion contract to interoperate with any blockchain with any consensus mechanism, however users must ensure that individual validation schemes are correctly validating blocks. Any validation modules developed are required to update the Ion hub with newly registered chains and valid submitted blocks.

The Ion hub reduces the complexity of developing cross-chain Ion framework contracts as the interface to perform transaction proofs is abstracted and contract developers need only to follow generic guidelines allowing them to focus on the logic of their usecase.

## Generic Flow
A generic flow of cross-chain execution as in Ion stage 2 is described in the sequence diagram below:
![PlantUML model](./images/architecture-generic-flow.png)

### Overview
The above sequence diagram shows the generic flow of the Ion Interoperability Framework, where user Alice wants to execute `executeFunction()` on chain A if function `emit()` was executed on chain B. To do so she must first register chain B with Ion and submit the block containing the transaction of the execution of `emit()`.

Clearly shown are the three modules the Ion hub contract, validation module and the Ion framework sibling contracts FunctionTrigger and FunctionExecution.

This example is based on the Ion Stage 2 tutorial showing interoperation between two Clique Proof of Authority chains using very simple Ion framework contract. However this flow apply to any permutation of validation module and framework contracts.

### Step 1. Register Chain B to Chain A Ion
As Alice wishes to interoperate with chain B on chain A she must first register chain B with Ion hub. Registration of chains is performed through the Validation module specific to the consensus mechanism of chain B, so each specfic chain uses the relevant validation module. 

Alice calls `registerChain()` which adds the chain to the Validation module and Ion contracts.

The Ion module now persists the data of the first block of chain B, to which subsequent blocks can be appended.

### Step 2. Execute Function Trigger
Continuous execution requires the development of sibling contracts. One contract which emits an event on the chain of which the state is being propagated and the second which will consume this event.

Alice wishes to consume the event created by the `emit()` however first this must be included in a block on chain B.

### Step 3. Submit Blocks to Validation
Propogation of state across chains occurs via the submission of blocks to a validation contract which are then validated as required by the consensus mechanism of the chain being interoperated with.

Having executed the `emit()` function and seen it be included in block X Alice submits block X to the validation contract which would verify whether the block submitted met the requirements of that specific validation contract. If successfully validated the block is pushed to Ion and the validation contract persist any additional data required.

### Step 4. Verify and Execute Function
Finally Alice wishes to execute a function that consumes the `emit()` transaction events on chain B. Having submitted the block successfully Alice now collects the transaction and receipt Patricia trie proofs for the `emit()` transaction and submits this to the function `verifyAndExecute()` whcih executes triggers `executeFunction()` if all proofs pass successfully.
