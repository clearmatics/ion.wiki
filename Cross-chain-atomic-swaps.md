A Clearmatics perspective on Interoperability.

Our model focuses on the transfer of value between two chains and as such, herein, we define _atomic swap_ as a pair of transactions, one on each chain, between two trading counterparties that exist on both chains where each individual is the sender on one chain and the recipient on the other and the outcome of both transactions must be the same. If one transaction fails, the other must also fail to fulfill atomicity.

## State Proofs

State proof mechanisms are the core structure behind which atomic swaps can be made functional. They define the agreement by which two parties intend to trade and allow the participants to identify and authenticate the transaction. These kinds of verifications already are required for same-chain trades for similar reasons but the information and methods used to construct these verifications are slightly different for cross-chain atomic swaps.

To achieve atomic swaps, each participant escrows their funds into a contract and locks them for withdrawing by the counterparty. The withdraw can only be performed by proving that the party attempting the withdraw has fulfilled the condition by which the deposit will be released under. This condition is normally defined by a trade agreement set up by the parties that outlines the grounds of the swap:

- Amount being sent
- Amount being received 
- Currency being sent
- Currency being received
- Address of recipient
- Nonce (if required)

The above is required for each party respective to their perspective.

Different state proof mechanisms may require more data in the trade agreement to be verified.

The characteristics of state proof mechanisms include:
* Both parties require knowledge of the counterparty's intent to trade
* Both parties must agree the condition of the trade
* Both parties must exchange information as part of the trade agreement that uniquely identifies and verifies the authenticity of participation
* Both parties must be actively participating in the verification of the trade agreement on both chains

There are few different methods to facilitate a swap, and will typically involve an escrow contract requiring participants to deposit the funds they intend to trade with into a contract with conditions for the trade agreement to allow the specified recipient to withdraw if those conditions are met. The conditions include the above information pertaining to the details of which trade is being executed, and the guarantee that the counterparty has also committed.

Refunds have been proven to not work with state proofs. We assume that any participant only takes action that benefits them. This single postulate shows the breakdown of secure refunds across chains. Since Alice would only take action that would benefit her and Bob the opposite, by symmetry, there would be no action taken for anything that does not certainly benefit the respective actor. In the refund scenario, it is impossible to give one actor the full jurisdiction of the finality of a refund execution without allowing them to cheat the other party. If Alice was able to decide when she wanted to refund, she could simultaneously perform a refund on her chain and a withdrawal on Bob's chain. In an ideal world, the two possible solutions would suffice, Alice would decide when to refund and not attempt to cheat Bob; or Alice and Bob both agree on both chains to refund and not disagree on one chain to cheat the other, however this cannot be upheld if you assume an adversarial relationship.

If we involve the second party's verification this would violate our postulate as we can see that a malicious Bob could always refuse a refund and lock up Alice's funds; although his funds are also locked up his intention may simply be to lock up Alice's funds and Alice would be out of money. Currently if we give Alice the jurisdiction, she can easily cheat Bob, now if we give both parties the jurisdiction, our postulate is violated. Thus, if we can give jurisdiction to the opposing party of the refund beneficiary and incentivise them to act benevolently we can possibly find a mechanism. However we will show that this simply violates our postulate in a similar way.

We give Bob the decisive power to initiate a refund for Alice which he is incentivised to do. How do we incentivise Bob? If we assume Bob is a benevolent actor, his goal is to refund his own deposit; this is simple if we assume the same of Alice. If Bob is malevolent his goal is to lock up Alice's funds or withdraw them; a simple mechanism will prevent the split intention and rule out withdrawing of funds as he cannot both intend to refund Alice's deposit and withdraw it, but he may decide to stall the refund procedure and manipulate the process in order to be able to keep Alice from retrieving her funds regardless of what happens to his own deposit. Therefore, the outcome of incentivising Bob must be a successful refund to Alice, yet that is no guarantee that the reverse will happen. 

To uphold the atomicity of an atomic swap, we define our participants to have two choices, refund or withdraw. How could we prevent each participant from being able to choose both, and how can we restrict the outcome so that withdraw only occurs if both participants choose to withdraw?

### Step Lock Contracts

Step lock contracts enforce a strict serial execution flow that requires the participating users to perform actions in a very specific order. This is due to the nature of the way we construct the verification method. This method consists of constructing trades using a hash and ensuring the atomicity of it by restricting the knowledge of the pre-image.

1. Alice chooses a ref and deposits funds for Bob with H(ref)
2. Bob witnesses H(ref) and deposits funds for Alice using the same H(ref)
3. Alice witnesses Bob's deposit and submits ref to withdraw. This checks the supplied pre-image against the hash used to secure the transaction.
4. Bob witnesses Alice's usage of ref and similarly uses it to withdraw

This method ensures that both can withdraw if the initiator withdraws.

Caveats:
* The flow is very dependent on the initiator and the serial nature of the execution means delays can be introduced by slow interaction
* If the initiator abtains from withdrawing once both users have deposited, there is no way for either user to get their funds back
* Both participants perform their own verification by witnessing both chains

### Hash-Time Lock Contracts

Hash-time lock contracts aim to solve the issues present in step lock contracts.


### State Channels

The below has been proved not to work due to withholding attacks.

The state channel solution provides a characteristic that is unique to other solutions. Refunding has been a major issue due to the possible reversion of state. Participants could express intent to trade by depositing funds but allowing refunds enables this commitment to be reversed leaving one participant out of money if the other decided to act maliciously. There is no way to guarantee that the state on one chain remains in the state that it was reported to be regardless of the mechanism by which this state is transmitted across chains. Adding other possible state transitions makes this problem more complicated as the synchronisation of state between chains and performing actions based on this state (which requires that the previous state is final) whilst also providing a facility to revert undermines the finality that each chain needs to securely transact.

State channels circumvent this issue. Traditionally, any intent to trade, commitment or any other step in an atomic swap would be committed directly to the blockchain. This state would be what a trading counterparty witnesses to verify the engagement of the other party. However, allowing for refund means that a malicious actor could both attempt to refund his deposit on one chain and withdraw simultaneously on the other chain by exploiting latency in the updating of state between chains assuming that the ability to withdraw is dependent on a proof being supplied that the counterparty has deposited. We can leverage state channels to perform these expressions of commitment and reversion in a non-final way whilst maintaining atomicity across chains. By allowing participants to perform their intended transactions and validating the agreed state, we can then only subsequently commit the result if the final state is as agreed by both parties to the blockchain. If this agreed state is duplicitously reverted by a participant in an attempt to cheat their counterparty, the counterparty can submit a **proof of witness** that proves that the reversion was fraudulent and violates the agreed state penalising the faulty actor and reapplying the expected state.

*Note that this only guarantees the finality of intent of the participants defined by their agreement and not the finality of the state of the blockchains themselves i.e. this mitigates any possible exploit by a malicious actor but does not guarantee the finality of the underlying consensus mechanism for each chain.*

This is achieved with the following:

1. Alice and Bob agree mutually on each chain to perform a trade
2. Two state channels are opened, one for each chain with a condition that if the designated recipient has withdrawn the deposited funds and they post a proof that the depositor withdrew on the opposite chain, the channel will automatically close and post the outcome to the blockchain, otherwise it will close the channel and commit nothing to the blockchain
	* State channel is opened on Alice's chain with a condition that if Bob has withdrawn and Bob provides a proof that Alice has withdrawn on his chain the channel will close successfully
	* State channel is opened on Bob's chain with a condition that if Alice has withdrawn and Alice provides a proof that Bob has withdrawn on her chain the channel will close successfully
3. Alice and Bob perform their respective deposits designated to be withdrawn by the other party with a unique hashed reference each
4. Alice witnesses Bob's deposit on his chain and commits a signed message containing that transaction to her chain which unlocks her funds for withdrawal
5. Bob witnesses Alice's deposit on her chain and commits a signed message containing that transaction to his chain which unlocks his funds for withdrawal
6. Alice and Bob perform withdrawals on their respective opposite chains
7. Alice signs Bob's withdrawal transaction and submits it to Bob's chain to close the channel
8. Bob signs Alice's withdrawal transaction and submits it to Alice's chain to close the channel

If *(at step 4)* Bob attempts to withdraw from Alice's chain without unlocking his funds for withdrawal, he cannot close Alice's channel and commit this state to the blockchain as he requires that Alice withdraw from his chain and submit this withdraw transaction signed by Bob to Alice's chain. This would allow Alice to revert her channel if Bob chose not to submit his witness confirmation which closes the channel and commits nothing to the blockchain.

If both parties withdraw but Alice attempts to revert her channel and close Bob's by submitting a his withdraw transaction to his chain, Bob can use Alice's signed transaction that proves she witnessed Bob's withdrawal as a proof that Alice acted fraudulently to cheat Bob. This proof is submitted to Alice's chain by Bob which then penalises Alice whilst upholding the agreement. This method removes time as a factor for the trade and encourages the participants to act in a timely manner to increase the velocity of the transaction. The mechanism means that the channels will only close if a valid proof is supplied or the channel opener (the depositor) cancels the trade. If the trade is cancelled, the counterparty is also incentivised to cancel in order to retrieve their deposited funds.

The main concern in this solution is finding a penalisation system to punish fraudulent actors. It could be made possible to require depositing, for example, 1.5 times the amount intended to be traded where the extra funds are used as collateral and kept for a quarantine period after the trade fails. This quarantine period then allows for possible disputes and submissions of proof of witness if the cancelling party can be proven to have acted fraudlently on the opposite chain. The amount to be used as collateral may be increased if the depositor wishes to reduce the quarantine period as during this time, the collateral funds cannot be spent, and increasing this collateral amount, and thereby increasing their risk de-incentivises them to act fraudulently but provides a mechanism via which their funds can remain as liquid as possible.


## Relay

As in state proof mechanisms, there must exist a verification method to attain parity of transactions on two different chains to ensure the atomicity of the transactions i.e. for both transactions on each chain to execute or none at all. This verification method allows each participant to ensure that the counterparty involved is transacting under the same agreed trade agreement and that the transaction is being executed as agreed and non-fraudulently. A desired characteristic of our mechanism is to reduce the involvement of the participants to
manually verify the activity and to remove the responsibility of the finality of the trade from the users (as it should be a trait of the system). To achieve this we propose a third-party intermediary, a relay that can submit state from one chain to another to facilitate the verification of actions.

A relay that intermediates two chains would update relevant state information from one chain to another (typically reducing this to only cross-chain interactions) and allow each participant to perform actions based upon the reported state of the opposite chain. In order to function, the parties would have to wait until the chains were synchronised before being able to verify their withdrawals. This design is heavily trusted on the relay component itself. If the submitted information would be tampered with, any data could be submitted which compromises the entire stack's verification layer and the reported state of the other chain could not be trusted.


## V-Chain

As in state proof mechanisms, there must exist a verification method to attest the state of the chains in order to trigger an effect or action on the other. Since each chain's actions are dependent and determined by the state of the other chain there must be a way to verify the finality of state comprised of multiple chains and to dictate such state to all relevant interoperating chains. This results in an intermediary layer that must perform it's own verification of state, which to achieve in a trustless manner requires implementation of it's own consensus protocol.

To achieve the desired autonomous nature of an atomic swap, we propose a consensus-driven deterministic relay chain that consolidates state from multiple chains into a universal teller of finality.




## Consensus Protocol

Finality of state is the driver of interaction between parties. By attacking the problem at it's heart, we can attempt to mitigate the issue of dual intention by malicious parties. Similarly to the V-chain solution, we require a verification of state to attest to the truthiness of any state transition and this layer is already achieved within each chain by their consensus protocol. There may exist a method to modify this protocol to be able to allow the finality of each individual chain to be also dependent on external state in a verifiable way.

To achieve the simplicity of traditional state transitions on a blockchain to facilitate a cross-chain atomic swap, we propose a modification of the consensus layer of interoperating blockchains to enable verifiable external state-dependent transactions.

## P2P Layer

This solution seems the most attractive to me currently. Due to the nature of the space, most interoperability is in the realm of interoperating between two different blockchain systems. We have a different but quite special case. Since our primary goal will be to interoperate between two Ethereum blockchains, modifying the P2P layer could open up a possibility where discoverability of nodes on a different network would allow direct interoperation between blockchains. Since it would be part of the Ethereum protocol, it would also be backed by consensus and removes the extra issue of achieving finality for third party intermediaries.