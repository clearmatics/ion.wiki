The description of the smart contracts used on the Ion Stage 1 walkthrough can be found [here](https://github.com/clearmatics/ion/wiki/Ion-Stage-1---Smart-Contracts).



## Simple walkthrough

The final goal of these operations is:
> A pays to B in Token A.
> B pays to A in Token B.

1) Token A is minted
2) Token A is transfered to A
3) Token B is minted
4) Token B is transfered to B
5) Token A is transfered from A to IonLockA
6) Token B is transfered from B to IonLockB
7)  Merkle Tree is created with a leaf H(to_B,token_address,ionlock_address,value) = Merkle_A
8)  Merkle Tree is created with a leaf H(to_A,token_address,ionlock_address,value) = Merkle_B
9) A submits Merkle_A to IonLinkA
10) B submits Merkle_B to IonLinkB
11) B withdraws from IonLockA
12) A withdraws from IonLockB