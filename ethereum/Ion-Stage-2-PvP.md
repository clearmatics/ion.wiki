# Ion Stage 2 Payment Versus Payment and Settlement Finality

**NOTE: This document is a work in progress and does not reflect the final opinion of Clearmatics**

## Abstract
This paper marries the legal finality requirements of a Payment-vs-Payment (PvP), as defined by directive 98/26/EC of the European Parliament and Council [2], with the implementation of a PvP scheme to exchange tokenised assets across two separate Turing-complete blockchain using the Ion Stage 2 Interoperability framework [1].

It is shown that the IonLock PvP implementation described can successfully fulfill all requirements for Settlement Finality I, II and III.

## Introduction
Ion Stage 2 is a framework designed to allow general interoperation between multiple Turing-complete blockchains. As Ion Stage 2 is a general interoperability solution it allows multiple use cases to be developed ontop of the core framework, for more details please refer to [Ion Stage 2 architecture document](https://github.com/clearmatics/ion/wiki/Ion-Stage-2-Architecture). The PvP scheme described within this document, named IonLock, is a single use case.

The Ion Stage 2 interoperability framework is comprised of three components:

* Ion hub contract
* block validation module
* continuous execution contracts (IonLock is an implementation of such a contract)


### Ion Hub Contract
Given two separate DCNs the Ion hub contract would act as the centre of interoperability on each platform. Each Ion hub would persist the block data of any external DCNs being interoperated with. The data contained within blocks could then be used by continuous execution contracts to make assertions of state transitions (read transactions) on any external DCN with which we are interoperating. The assumption being that only valid blocks are made available to the Ion hub so any transaction proofs made can be _trusted_.

### Block Validation Modules
Prior to being persisted by the Ion hub contract blocks of external DCNs woulds need to be submitted to a validation module. Each validation module would validate blocks submitted using a method appropriate to the consensus mechanism used by the DCN from which the blocks hail. The validation module would ensure that only valid block were persisted by the Ion hub and thus transactions from external DCNs can be trusted to contain valid data and have achieved appropriate finality.

### Continuous Execution Contracts
Continuous execution contracts will implement the business logic for any use case that requires cross-chain interoperation. The concept of continuous execution is predicated upon the emission of events, through execution of transactions, on an external DCN which then are consumed by a contract deployed on another DCN through the transaction receipts. Thus any continuous execution step has two parts:
* action
* verification

In the action step a function is triggered, on an external DCN, that emits an event which is persisted in the event logs of a specific block. Once the block, in which this transaction is included, is mined/sealed it can be passed to the interoperating DCN. Having submitted the block to the external DCN and successfully validated the verfication of the trnasaction state transition can be performed. In order to do so Patricia trie proofs [3] for the transaction and receipt tries are passed to the verification function which can then attest that the expected state transition occured. The successful verification of these state transitions can then execute some business logic as required.

A generic overiew of the framework including a basic implementation of the IonLock contract is shown below:
![IonLock Framework](./diagrams/ionlock-framework.png)

## Settlement Finality and PvP
A continuous execution contract IonLock that allows two parties to perform a cross-chain exchange of ERC223 tokens is proposed. However any exchange of tokenised assets must adhere to the requirements of settlement finality as defined by the jurisdiction(s) in which the transaction occurs. Thus first the concepts of settlement finality and payment-versus-payment are explored.

The European Central Bank defines PvP as _"a mechanism which ensures that the final transfer of a payment in one currency occurs if – and only if – the final transfer of a payment in another currency or currencies takes place"_. Within the context of the project this is the exchange of tokenised assets between two parties with disctinct addresses across separate DCNs. Not only must this exchange be atomic but it must clearly adhere to the process of settlement finality as defined by the jurisdiction(s) under which the DCNs are regulated.

For the Clearmatics DCN settlement finality will follow the regulation of Directive 98/26/EC [2]. At a high level the directive separates settlement finality into three stages Settlement Finality I, II, and III - also commonly referred to as _hold, match and settle_ respectively. The three stages are important for the correct and robust functioning of the DCN as each individual stage will have implications  on the _real-world_ ownership of tokenised assets, especially in the arbitration of insolvency proceedings and other edge case scenarios.

Any PvP scheme must accomodate the three stages of settlement finality with clear definition when each stage occurs. The three stages of settlement are defined as:

    * Settlement Finality I: Definition of a transfer order enters the system(s)
    * Settlement Finality II: Definition of when a transfer of cannot be revoked
    * Settlement Finality III: Definition of irrevocability and enforceability of settlement

Each individual step will be defined in the common rule-book of the IonLock PvP contract.

### IonLock PvP Scheme
A PvP scheme IonLock, that satisfies the requirements of EU directive 98/26/EC on clearing and settlement finality [2], is described below. 

Given two separate DCNs A and B, on which a single instance of the Clearmatics asset token is deployed, referred to alpha and beta respectively. On each DCN a separate instance of the IonLock contract is deployed with references to the local asset token contract and Ion hub.

Shown below is a sequence diagram detailling the exchange of token alpha for token beta between two parties Alice and Bob using the IonLock continuous execution contracts. Both parties have access to each DCN.

![IonLock PvP Sequence Diagram](./diagrams/pvp-diagram.png)

Having matched the exchange off-chain, through some matching engine, the trade agreement must enter into the DCN system. As the trade is not symmetric, i.e. both parties do not perform exactly the same actions, and two separate platforms are used one party must act as the _market maker_ or _lead counterparty_. Note that there is no benefit or advantage to be gained by assuming this role.

In this example Alice takes the position as lead counterparty and the DCN on which the token she is trading is deployed becomes the entry point for the trade into the "system". Lead platform and counterparty could be mandated by a rule book dependent currency pairings - which would have no effect on the atomicity of an exchange.

#### IonLock PvP Sequence Diagram Walkthrough

##### 1. Trade Initialisation
Having matched to trade externally to the two DCNs, Alice and Bob submit their intent to trade to the lead ledger. As the trade is not a payment but an exchange both counterparties must sign the trade agreement. IonLock requires that the lead counterparty initiates the trade. In this example Alice, as lead counterparty, submits the details of the exchange to the IonLock function `initiateTrade(value, destination, reference, signature)` using cryptographic signature of the trade agreement to verify that is was indeed Alice who executed the transaction.

This transaction is committed to the state of DCN A when it is included in a mined block.

##### 2. Trade Commitment
Next Bob must confirm his participation as per Alice's signed trade agreement. Bob cryptographically countersigns the trade agreement by calling the function `confirmTrade(value, destination, reference, signature)`. Once both signatures have been submitted the trade is initiated within the IonLock contract. As both Alice and Bob have displayed their commitment to the exchange it now be seen as legally irrevocable, though the trade may yet not be settled.

This transaction is committed to the state of DCN A when it is included in a mined block.

##### 3. SF I & II Fulfillment
**Definition SF I:**
_"the moment of entry of a transfer order into the system(s)"_

**Definition SF II:**
_"the moment of irrevocability of the transfer order"_

Once the trade agreement has been countersigned by both parties and included in the ledger of DCN A the trade is deemed have _entered the system irrevocably_. This fulfills the requirements of both SF I and II.

SF I could be deemed to have occurred when Alice has intiated the trade in step 1. However to ensure the trade was agreed upon by both parties it should not be seen as a valid trade until it has been signed by both. Ergo SF I and II are fulfilled simultaneously.

##### 4. Transfer to IonLock
As the lead counterparty Alice sends the agreed value of token alpha to the IonLock contract. Performing this through a metadata token transfer a tokenFallback is triggered locking the funds away until the relevant proofs are submitted. Additionally the event `IonDeposit(address,address,uint256,bytes32)` is emitted which is used later in the verification of transaction on DCN B.

This transaction is committed to the state of DCN A when it is included in a mined block.

##### 5. Generate Proof of Deposit
Either party now can generate the transaction and receipt trie proofs required to perform the deposit verification on chain B. This requires the use of generic off-chain tools.

##### 6. Verification of Deposit
Either party may now submit the proof generated in step 5 to the function `verifyDeposit(trieProof, expectedSource, expectedValue, expectedReference)`. This requires that the validation module on DCN B has been updated with the block in which this transaction is included. Execution of this function instantiates the trade in the IonLock instance on DCN B into which now Bob can deposit his funds.

This transaction is committed to the state of DCN B when it is included in a mined block.

##### 7. Commitment to Trade
Following the verification of the deposit of Alice on DCN A, Bob can now make a payment of token beta to Alice. To do so he simply calls the function `commitTrade(reference)` which queries the trade data persisted post instantiation and sends the relevant value to the address specific therein. Simultaneously the event `IonTrade(address,address,uint256,bytes32)` is emitted which will be used to prove that Bob has fulfilled his end of the exchange.

**Note:** If Bob does not ever commit to this trade the function may be called by Alice. This would enable her to submit the proof as follows to IonLock on DCN A and withdraw her funds. However once Bob has called this function she is not able to do so ensuring that the exchange is atomic.

This transaction is committed to the state of DCN B when it is included in a mined block.

##### 8. Generate Proof of Trade Commitment
Either party now can generate the transaction and receipt trie proofs required to perform the trade **committent** verification on chain A. This requires the use of generic off-chain tools.

##### 9. Verification of Trade
The proof generated in step 8 is the submitted to IonLock on DCN A, via the function `verifyTrade(trieProof, expectedSource, expectedValue, expectedReference)`.

This transaction is committed to the state of DCN A when it is included in a mined block.

##### 10. Withdrawal
If the verification in step 9 completed successful Bob may now withdraw the alpha tokens escrowed by Alice in step 4. Bob calls the function `withdraw()` which uses the reference to verify that Bob is the correct receipient and transfers the tokens to his **account**.

This transaction is committed to the state of DCN A when it is included in a mined block.

##### 11. SF III Fulfillment
**Definition SF III:**
_"the moment of irrevocability of transfer"_

Once Bob has withdrawn his alpha token the trade is completed and SF III is fulfilled as it is no longer possible for any party to leave their obligation unfulfilled.


### IonLock Contract
Shown here is a brief overview of the IonLock contract that fulfills the SF regulation for the Ion Stage 2 framework.

#### Properties

#### Constructor
```
Function:   constructor
Purpose:    instantiates the IonLock contract and defines the asset token being traded and the link to the Ion hub contract
Arguments:
    * (ERC223 currency) instance of the asset token that is to be traded through this instance of IonLock
    * (address ion) address of Ion hub contract to allow querying of the persisted blocks
    * (address verifier) address of the verification contract attached to the IonLock instance that queries event logs to ensure expected data is found
```

#### Functions
```
Function:   tokenFallback
Purpose:    when a metadata transfer occurs of the asset token it calls this function which escrows funds with the reference provided if sender has enough funds
Arguments:
    * (address from) tells us who sent the token
    * (uint value) number of tokens that are escrowed
    * (bytes data) unique reference hash with which these funds can be accessed and prevents double spend
```

```
Function:   commitTrade
Purpose:    settles the trade that has been verified using the verifyDeposit() function
Arguments:
    * (bytes32 ref) unique reference hash which the trade is associated with, this retrieves the data of the trade agreement
```

```
Function:   verifyDeposit
Purpose:    performs the verification of a state transition that has occured on the chain on which a tokenFallback was called
Arguments:
    * (bytes32 trieProof) proof required to verify state transition
    * (address expectedSender) expected contract from which event was emitted
    * (uint256 expectedValue)
    * (bytes32 expectedRef)
```

```
Function:   verifyTrade
Purpose:    performs the verification of a state transition that has occured on the chain on which commitTrade was called
Arguments:
    * (bytes32 trieProof) proof required to verify state transition
    * (address expectedSender) expected contract from which event was emitted
    * (uint256 expectedValue)
    * (bytes32 expectedRef)
```
## Key Assumptions
* Both DCN are using a consensus protocol with deterministic block finality
* trade matching engine is off-chain
* No liquidity-saving-mechanism is required
* No transaction privacy is required

## Open Issues

## Nomenclature
| Term | Definition |
| :---------- | :---------- |
|DCN| Decentralised Clearing Network. A distributed peer-to-peer software network where all nodes validate transactions. In the context of this paper the _DCN_ is considered to be running as a _system_|

## References
1. [Ion Wiki](https://github.com/clearmatics/ion/wiki)
2. [Directive 98/26/EC of the European Parliament and of the Council](https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=CELEX:31998L0026)
3. [Patricia Tree](https://github.com/ethereum/wiki/wiki/Patricia-Tree)