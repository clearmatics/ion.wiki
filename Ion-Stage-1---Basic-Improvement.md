# Basic Mechanism Improvement

Although initially the basic mechanism seemed sound, we quickly realized that it was mostly obfuscating its problems. This page presents an improvement of the initial basic mechanism, that makes it possible for a participant to withdraw, once the counter party has withdrawn (even if only one side has shared the secret to allow withdrawing).

**Note**: This does not intend to solve the *refund problem*. It is assumed that both participants will make the initial deposit.

## Current solution

After some discussion it was noticed that the current solution based on this state machine:

[[images/state_machine_ion_stage_1.png]]

Allows for a bad behaviour of this kind:

1) Alice deposits
2) Bob does not deposit
3) Bob uses the Ref submited by Alice to withdraw the funds

## Proposed improvement 1

[[images/state_machine_ion_stage_1_improvement.png]]

This forces this behaviour:

1) Alice deposits
2) Bob Deposits
3) Bob checks that there are funds from Alice in one of the IonLock and shares his RefB
4) Alice does not share her RefA
5) Alice withdraws (using RefA and RefB)
6) Bob now knows RefA because Alice had to input it to the public chain (even if she did not share it with Bob directly)
7) Bob withdraws

## Proposed improvement 2

[[images/state_machine_ion_stage_1_improvement2.png]]

1) Alice deposits with H(Ref) where she decides the secret reference
2) Bob witnesses this deposit and deposits using the same H(Ref)
3) Alice withdraws from Bob's chain using the pre-image that only she knows
4) Bob witnesses this deposit and extracts the pre-image for use in his withdrawal

This solution is asymmetrical in that there must be an initiator and the sequence of events proceed in a very specific order. However it prevents the need for multiple checks and does not require trusted relayer of state. This simple solution reduces the number of required verifications in the form of signatures and secrets whilst maintaining the integrity of the atomic swap.

The only caveat is that we cannot refund.

## Failed solutions

### Forged Proof

Happy path:

1) Alice deposits
2) Bob Deposits
3) Bob sends signed proof of deposit to Escrow Contract on Chain A, blocking Alice from refunding
4) Alice sends signed proof of deposit to Escrow Contract on Chain B, blocking Bob from refunding
4) Bob withdraws
4) Alice withdraws

[[images/forged_proof_draw_io.png]]

***Why it fails***

Neither Bob or Alice need to actually make the deposit to be able to generate the proof of that deposit.

The immediate reaction to this is to make it that the proof of the deposit is submitted by the other party of the trade. This solution also fails, because there isn't any incentive for a party to allow the other to withdraw, once they have withdrawn the funds (e.g. once Alice submits Bob's proof of deposit, allowing Bob to withdraw, there isn't any reason forcing Bob to allow Alice to withdraw).

Another clear issue is that they can refund themselves, even if the other chain has been locked. Meaning that one of the parties would just need to be waiting for one of the chains to be locked, in order to refund, and after that calmly withdraw the funds.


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
