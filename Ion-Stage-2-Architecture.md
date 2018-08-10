# Ion Stage 2 Phase 1 Architecture
This document describes the overall architecture of Ion Interoperability framework.

## Ion Interoperability Framework
Ion Stage 2 separates the cross chain payment use case from the interoperability solution. Focus has moved away from pure atomic exchange of value across chains, towards a mechanism to prove state across chains. This facilitates interoperability on a much larger scale than simply value transactions.

As we move towards a universal model of blockchain interoperability, the core design of Ion Stage 2 revolves around the propagation of state between two or more blockchains. Ion stage 2 is able to pass the entire state of a chain and allow another chain to operate dependent on this state. To do this Ion Stage 2 Phase 1 has three main components:
    * Ion Hub Contract
    * Modular Validation Scheme
    * Ion Framework Contracts

### Ion Hub Contract
The Ion hub contract is the central interface on a specific blockchain and all external blockchain with which it can interoperate. In order to allow the Ion framework contracts to make state proofs against blocks propagated to the Ion contract the hub must persist the following:
* Block Header (RLP encoding of the following array of items):
  * Tx root hash
  * TxReceipt root hash
* Block Hash

Blocks propagated to the Ion hub contract must however be _valid_, as defined by the consensus mechanism from which the block come. Thus the blocks are propogated to Ion via a validation scheme.

### Modular Validation Scheme
Generic interoperability should allow a connection to be made with any turing-complete blockchain using any consensus mechanism. Validation is therefore kept separate from the core Ion hub in a modular fashion. Blocks are then submitted to the validation contract which then passes only the valid blocks to the Ion hub.

Creating modular validation allows not only multiple blockchains to be connected to the same Ion contract but also to allow for multiple implementations of validation. Currently a validation contract only for [Clique PoA](https://github.com/ethereum/EIPs/issues/225) exists but any other consensus mechanism can be interoperated with as long as the validation exposes a number of key interfaces to the Ion hub contract.

### Ion Framework Contracts


## Generic Flow
A generic view of Ion stage 2 is described in the sequence diagram below:
![PlantUML model](./images/architecture-generic-flow.png)

The sequence diagram shows the generic flow of the phase 1 proof of concept, where we verify an event was emitted on another blockchain other use cases would have to emit specific events for their logic but the steps required would not change.


--------------------------------------------------------------------------------