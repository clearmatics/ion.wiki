# Ion Stage 2 Phase 1 Architecture
This document describes the overall architecture of Ion Interoperability framework.

## Ion Interoperability Framework
Ion Stage 2 separates the cross chain payment use case from the interoperability solution. Focus has moved away from pure atomic exchange of value across chains, towards a mechanism to prove state across chains. This facilitates interoperability on a much larger scale than simply value transactions.

As we move towards a universal model of blockchain interoperability, the core design of Ion Stage 2 revolves around continuous execution of functions across turing-complete blockchains. This requires that the execution of a function on blockchain A is able to be trigger the execution of another function on blockchain B. To consume an event that occurred on an external chain we must be able to verify the successful execution of the transaction. Proving on chain B that a transaction occurred on chain A requires three separate but linked steps:
1. Propogation of the state of chain A to chain B
2. Proof that the state transition occurred
3. Execution of a function if state transition is proven

The Ion framework is thus separated into three key components:
* Ion Hub Contract
* Modular Validation Scheme
* Ion Framework Contracts

The Ion hub contract is the central interface for interoperability on the blockchain where the contract is deployed. It persists the data required to make transaction proofs serving as a hub where multiple Ion framework contracts and validation schemes can be linked. The Ion hub contract allows the validation scheme to be modular, as only generic interfaces must be exposed to the Ion hub by the validation contract. This allows the validation contract to verify submitted blocks in different ways increasing the number of blockchains which can be interoperated with. Additionally the Ion hub reduces the complexity of developing cross-chain Ion framework contracts as the interface to perform transaction proofs is abstracted and contract developers need only to follow generic guidelines allowing them to focus on the logic of their usecase.

## Generic Flow
A generic flow of cross-chain execution as in Ion stage 2 is described in the sequence diagram below:
![PlantUML model](./images/architecture-generic-flow.png)

### Overview
The above sequence diagram shows the generic flow of the Ion Interoperability Framework, where user Alice wants to execute `executeFunction()` on chain A if function `emit()` was called on chain B. To do so she must first register chain B with Ion and submit the block containing the transaction of the execution of `emit()`.

Clearly shown are the three modules, the Ion hub contract, validation module and the Ion framework sibling contracts FunctionTrigger and FunctionExecution.

This is based on interoperation between two Clique Proof of Authority chains using very simple Ion framework contract however for any permution of validation or sibling contracts would follow the identical flow.

### Step 1. Register Chain B to Chain A Ion
As Alice wishes to interoperate with chain B on chain A she must first register chain B with Ion. Registration however passes through the Validation module specific to the consensus mechanism of chain B. Alice calls `registerChain()` which adds the chain to the Validation module and Ion contracts.

The Ion module now persists the data of the first block of chain B, to which subsequent blocks can be appended.

### Step 2. Execute Function Trigger
Continuous execution requires the development of sibling contracts. One contract which emits an event on the chain of which the state is being propogated and the second which will consume this event.

Alice wishes to consume the event created by the `emit()` however first this must be included in a block on chain B.

### Step 3. Submit Blocks to Validation
Propogation of state across chains occurs via the submission of blocks to a validation contract which are then validated as required by the consensus mechanism of the chain being interoperated with.

Having executed the `emit()` function and seen it be included in block X Alice submits block X to the validation contract which would verify whether the block submitted met the requirements of that specific validation contract. If successfully validated the block is pushed to Ion and the validation contract persist any additional data required.

### Step 4. Verify and Execute Function
Finally Alice wishes to execute a function that consumes the `emit()` transaction events on chain B. Having submitted the block successfully Alice now collects the transaction and receipt Patricia trie proofs for the `emit()` transaction and submits this to the function `verifyAndExecute()` whcih executes triggers `executeFunction()` if all proofs pass successfully.
