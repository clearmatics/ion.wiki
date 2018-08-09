# Ion Stage 2 Phase 1 Architecture
This document describes the overall architecture of Ion Interoperability framework.

## Ion Interoperability Framework
Ion Stage 2 separates the cross chain payment use case from the interoperability solution. Focus has moved away from pure atomic exchange of value across chains, towards a mechanism to prove state across chains. This facilitates interoperability on a much larger scale than simply value transactions.

However the cross chain payment still serves as an illustrative example of how the solution would work in a specific scenario, but it is not part of the core solution to be developed. Stage 2 relies on an smart contract Ion that allows verification of the state of another chain. The correctness of this state is guaranteed through the signatures of a known validator set.

### Overview
A generic view of Ion stage 2 is described in the sequence diagram below:
![PlantUML model](./images/architecture-generic-flow.png)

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