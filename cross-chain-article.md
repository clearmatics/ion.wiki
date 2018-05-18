# Cross-Chain Atomic Swaps

## Introduction - ***Every Scenario is Adversarial***
One of the largest parts of the global financial system are the FX markets. For any blockchain
financial market infrastructure to be truly useful it will need to allow the exchange of value
across two separate chains. Furthermore these exchanges should be atomic and not rely upon third
parties to ensure their successful completion of the transaction.

The central tenant of cross-chain atomic swaps is that _every scenario is adversarial_, translated this
means it should be always assumed that the two parties are always looking to gain the upper hand
against each other. Moreover if there are any weaknesses that can be exploited in the mechanism -
they most definitely will be.

The Ion stage 1 explored how we can exchange value atomically between two parties that are present
on two Ethereum based blockchains. However there were a number of ways in which Alice could cheat
Bob.

## One Way Exchange
[[images/state_machine_ion_stage_1_improvement2.png]]

In the one-way exchange it is not possible for Alice nor Bob to withdraw the funds of the other
without depositing themselves.

  1. Alice deposits funds on chain A, with a hashed preimage as reference
  2. Bob sees the hashed preimage and uses it as the reference for his deposit on chain B, he
    however does not know the preimage used to create the hash
  3. Alice withdraws Bob's deposit using the secret, which is now published for Bob to see
  4. Bob can now withdraw on chain A
  5. Everybody is happy

This unfortunately only works if both parties are benevolent, and breaks if:

  1. Bob never deposits, Alice can never withdraw
  2. Alice may never withdraw, which prevents Bob from withdrawing - though this seems less likely

Of course this is all remedied with the ability for Alice to refund!

However this excitement is somewhat premature and the next section details the issues that occur
when the refund ability is added to the cross-chain atomic swap.

## Solutions

### Forged Proof
[[images/forged_proof_draw_io.png]]

Happy path:

1) Alice deposits
2) Bob Deposits
3) Bob sends signed proof of deposit to Escrow Contract on Chain A, blocking Alice from refunding
4) Alice sends signed proof of deposit to Escrow Contract on Chain B, blocking Bob from refunding
4) Bob withdraws
4) Alice withdraws

***Why it fails***

Neither Bob or Alice need to actually make the deposit to be able to generate the proof of that deposit.

The immediate reaction to this is to make it that the proof of the deposit is submitted by the other party of the trade. This solution also fails, because there isn't any incentive for a party to allow the other to withdraw, once they have withdrawn the funds (e.g. once Alice submits Bob's proof of deposit, allowing Bob to withdraw, there isn't any reason forcing Bob to allow Alice to withdraw).

Another clear issue is that they can refund themselves, even if the other chain has been locked. Meaning that one of the parties would just need to be waiting for one of the chains to be locked, in order to refund, and after that calmly withdraw the funds.

### Bonded Chain Exchange
[[images/ion_refund_loop.png]]

A bonded chain exchange is shown in the image above. This solution uses a bond and two timers, which
operate on chain A only, to try to get Alice and Bob to behave.

Starting at the empty position the happy path flow follows:

  * A. Alice proposes a trade agreement i.e. exchange value, timeout length and bond value
  * B. Bob confirms the trade agreement with his signature
  * C. Alice republishes the trade agreement on chain B
  * D. Bob confirms the trade agreement with his signature
  * E. Alice deposits the agreed value on chain A
  * F. Bob posts his bond on chain A, locking the deposit of Alice activating the timer T1
  * G. Bob deposits the agreed value on chain B
  * H. Bob submits the proof of this transaction on chain A, canceling timer T1 activating timer T2
  * I. Alice agrees she has seen the deposit on chain B
  * J. Bob withdraws from chain A
  * K. Alice withdraws from chain B

This mechanism fixes a number of issues as Alice is always able to refund until Bob posts his bond,
then once Bob's bond is a timer is started which gives an agreed number of blocks in which Bob can
submit a proof of his deposit on chain B.

If Bob does not submit a proof within the timeout his bond is made available for Alice to withdraw.

This should give Bob incentive to deposit and provide the proof in an amount of time to which he has
agreed. Nonetheless Bob may not deposit and just provide a false proof, however to deter Bob from
doing so Alice must also verify the proof. If Alice verifies the proof the reference to allow Bob to
withdraw is made public, else the contract reverts to the previous state.

Allowing Alice to verify Bob's proof gives her power to deny even technically valid submissions.
Thus Alice is left with the ability to eternally lock funds by perpetually denying Bob's
verification.

So we see that even in this design whereby nobody can defraud anybody completely, it is sufficient
for Alice to want to cause Bob harm for the mechanism to break down.

### Refundable Hash-Lock
[[images/bidirectional-atomic-swap.png]]

1) Bob selects _RefundRef_
2) Alice select _WithdrawRef_
3) Alice and Bob agree on a trade agreement and exchange _H(RefundRef)_ and _H(WithdrawRef)_
4) Bob deposits his funds with the trade agreement on chain B
5) Alice deposits her funds with the trade agreement on chain A
6) Alice withdraws from chain B with _WithdrawRef_
7) Bob witnesses _WithdrawRef_ and withdraws from chain A with it

If Bob does not deposit his funds under the same trade agreement i.e. the wrong hashes were supplied, Alice simply does not deposit.

If Alice deposits and Bob then attempts to refund, he supplies the _RefundRef_ in his refund which Alice witnesses and uses it to refund her own funds. Note that Bob cannot simultaneously attempt to refund because Alice holds the knowledge of the _WithdrawRef_ required.

If Alice attempts to withdraw by supplying _WithdrawRef_ required, she cannot simultaneously attempt to refund because Bob holds the knowledge of the _RefundRef_ required.

This set up means that neither party can exploit the other in the traditional manner. However a transaction withholding attack by either party compromises the otherwise secret information:
* If both parties deposit and Alice attempts a withdrawal with _WithdrawRef_, this transaction is included in the TxPool. Bob can then scour the transaction pool, extract _WithdrawRef_, issue a withdrawal from chain A and a refund from chain B by attempting to hold back Alice's withdrawal. He can do this if he happens to be the miner of the next block and choose which transactions to include or if he floods the network with higher gas-paid transactions to attempt to encourage other miners to exclude Alice's transaction.
* If both parties deposit and Bob attempts a refund with _RefundRef_, this transaction is included in the TxPool and a similar attack as above is carried out.

This proves that finality must be somehow governed by an external third-party source as any on-chain mechanism to exchange proofs ultimately results in the vulnerability described above.


## Conclusion
Cross-chain atomic swaps a integral to the utility of blockchains. However without using any form
of validation between
