# Basic Mechanism Improvement

Although initially the basic mechanism seemed sound, we quickly realized that it was mostly obfuscating its problems. This page presents an improvement of the initial basic mechanism, that makes it possible for a participant to withdraw, once the counter party has withdrawn (even if only one side has shared the secret to allow withdrawing).

**Note**: This does not intend to solve the *refund problem*. It is assumed that both participants will make the initial deposit.

### Current solution

After some discussion it was noticed that the current solution based on this state machine:

[[images/state_machine_ion_stage_1.png]]

Allows for a bad behaviour of this kind:

1) Alice deposits
2) Bob does not deposit
3) Bob uses the Ref submited by Alice to withdraw the funds

### Proposed improvement

[[images/state_machine_ion_stage_1_improvement.png]]

This forces this behaviour:

1) Alice deposits
2) Bob Deposits
3) Bob checks that there are funds from Alice in one of the IonLock and shares his RefB
4) Alice does not share her RefA
5) Alice withdraws (using RefA and RefB)
6) Bob now knows RefA because Alice had to input it to the public chain (even if she did not share it with Bob directly)
7) Bob withdraws
