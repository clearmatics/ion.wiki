# Ion Framework Threat Model
This document details the threat model of the Ion Interoperability Framework. The threat model objective is to identify they key assets of the the framework and analyse the precautions required for the robust and secure function of the Ion framework and development of the continuous execution contracts.

Prior to reading this document please take the time to read Ion framework documentation found at the Ion wiki - [Ion Stage 2 Architecture][1] and [Specification][2].

The threat model is compromised of 3 sections:

1. System overview and model scope
2. Threat structure modelling
3. Threat model analysis

Section 1 gives a brief overview of the system and defines the scope of the threat model. Section 2 outlines the key assets which require protection and the surfaces through which attacks could be carried out. Finally, section 3 offers analysis of the overall system and assesses the likelihood of any open attack surfaces from being used.

## 1. System Overview and Model Scope
The Ion layer diagram shows the entire ecosystem required to utilise the Ion framework and it is presented below.

![Ion Layer Diagram](./images/ion-layer-diagram.png)

Broadly the system consists of a number of separate areas, the local blockchain, any external blockchain being interoperated with and any off-chain components. Given two blockchains A and B, chain A is the local chain and chain B the external chain, though these are relative relationships and chain A is the external chain from the perspective of chain A.

The Ion hub, block validation module and event consumption contracts are deployed on chain A. Conversely the event emitting contracts are deployed on the external chain B. Included in the system is the off-chain tooling.

Off-chain tools are required to generate a number of Patricia trie proofs and perform RLP encoding of blocks (all of these off chains tools are normaly provided by well known Ethereum implementations). Despite being integral to the use of the Ion ionteroperability framework as they perform standardised functions that are implemented in a number of languages there is no mandate to use any specific tool. Indeed users are encouraged to develop their own tools for their workflow.

* In Scope
    * Ion hub contract
    * Block validation module interface
    * Event trigger and consumption contract interfaces (it is important note that interfaces are not the same as the implmentation of the mechanisms, the later ones are the responsability of their own implementers, and a good point of attack if not handled carefully)
* Out of Scope
    * Turing-complete blockchain
    * Block validation module implementation
    * Event trigger and consumption contract implementation
    * Off chain tools

Thus the scope is limited to the core components of the Ion interoperability framework. The Ion hub contract is where the data key to interoperability between separate chains is persisted therefore the guarding of data held is the primary concern of any threat analysis.

Individual threat analyses should be completed for specific implementations of the block validation modules and event contracts. Furthermore it is assumed that the blockchains between which interoperation is occuring are not corrupted, and the mechanisms implemented that use the event consumption interface given are not flawed.

## 2. Threat Structure Modelling
The Ion framework sequence diagram shows the basic flow between interfaces during the deployment and execution of generic Ion event consumption contracts.

![PlantUML model](./images/architecture-generic-flow.png)

For a more detailed description of the architecture and logic flow please see the [Ion architecture document](https://github.com/clearmatics/ion/wiki/Ion-Stage-2-Architecture) and [Stage 1 Specification](https://github.com/clearmatics/ion/wiki/Ion-Stage-2-Specification). The generic sequence diagram clearly shows the key assets of the Ion framework which are detailed below.

The scope of the generic Ion framework threat model does not account for a malicious or incorrect instance of validation contract. Rather we assume that the blocks received by the Ion hub are, generally, validated appropriately. 

### Assets

#### Stored Blocks

##### Description
The key part of the Ion framework that allows the verification of external state transitions are the validated blockheaders stored by the hub contract.

Block header data persisted by the Ion hub is located in two mappings:
* `m_blockhashes`
* `m_blockheaders`

The first mapping `m_blockhashes` is a mapping of the blockhash to a boolean which is used to verify whether a block exists within the Ion hub or not. Second mapping `m_blockheaders` persists the data associated with blocks required to validate proofs submitted to Ion framework contracts - notably the transaction and receipt trie root hashes. These mappings are important as they are the _source of truth_ for the execution Ion framework contracts.

##### Attack Surface
Block header mapping are only accessible internally through the function `addBlock()`. The `addBlock()` function is a primary attack surface through which the through which an threat agent could attack the integrity of the Ion hub contract.

##### Potential Attacks and Security Controls
The continuous execution contracts anticipate that any block queried will only be available if it has been validated by an appropriate validation module. Consequentially the validation module is a threat surface.

Blocks submitted through this here could be corrupted in two ways:
* Completely false 
* Correct block hash, incorrect block fields

Both cases _should_ be prevented by the validation modules internal security. However as validation modules can be created by anyone the block storage hub should add a second layer of security.

1. Submission of Completely Fraudulent Blocks
The scenario where a completely incorrect block is submitted to the validation module is likely to occur. Especially where chains can fork, potential users may submit blocks that do not originate from the longest chain. Though these should not be received by Ion it could occur. If blocks made it to Ion they could contain events that a contract may be able to consume.

2. Submission of Partially Fraudulent Blocks
A Byzantine user may wish to use valid transaction and receipt state tries with a new invalid hash. In order to prevent this from being performed Ion requires the RLP encoded block to be passed when adding a new block to the store. This RLP block can then be parsed and each field hashed together ensuring that the block is consistent.


### Threat Agents
Threat agents are actors who act maliciously within the system. Three threat agents are detailed below:
* Block validation developers
* Ion framework contract developers
* Byzantine actors

#### Block Validation Developers
The Ion framework depends on the assumption that blocks submitted to Ion via a validation contract are valid - where valid implies they form part of the blockchain being interoperated with. As the Ion framework is agnostic to the consensus mechanism being used the validation module can be implemented in many different ways it is assumed that validation modules are implemented to a standard that users are happy to accept for their requirements.

#### Ion Framework Contract Developers
To enable the execution of business logic across two separate blockchains continuous execution contracts need to be developed. These should be developed in pairs as the emission and consumption of events are required to follow the same format.

#### Byzantine Actors
As blockchain are inherently open platforms they are vunerable to attack by outside actors. Byzantine actors are those trying to use the contracts to their advantage.

## Threat Model Analysis
Shown below is a sequence diagram of the generic Ion framework. In the diagram the minimum steps are shown to register a chain for validation; execute a transaction on the external blockchain; submit the block with the executed transaction to the validation module; generate and verify proof of the transaction on the original blockchain and execute another transaction if the proof is successful. To perform the prior a minimum of 11 steps are required. Each step needs to be analysed separately to understand the actors involved and the potential threats possible.


## Nomenclature

| Word | Definition |
|:----:|-----|
| **Asset** | Property or artifact that requires protection |
| **Security Control** | A mechanism to protect an asset |
| **Threat Agent** | Actor that wishes to attack an asset |
| **Attack Surface** | Mechanism by which a threat agent attacks an asset |
| **Threat** | The threat definition or outcome |
| **Likelihood** | Ease of attack, easy to perform is more likely, harder to perform is less likely |
| **Impact** | Consequences of a successful attack |
| **Mitigation** | Risk management of attacks |

## References
[1]: https://github.com/clearmatics/ion/wiki/Ion-Stage-2-Architecture
[2]: https://github.com/clearmatics/ion/wiki/Ion-Stage-2-Specification
