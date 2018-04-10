Ion Stage 1 is the implementation of simplest mechanism for cross chain payments. That means that this stage is not expected to avoid attacks or to work beyond the _happy path_ described as a simple walkthrough.

The main goal of this implementation is to explore one possible way of executing cross chain payments, there are other methods that can achieve this goal.  

The description of the smart contracts used on the Ion Stage 1 walkthrough can be found [here](https://github.com/clearmatics/ion/wiki/Ion-Stage-1---Smart-Contracts).

## Simple walkthrough

The final goal of these operations is:
> A pays to B in Token A.
> B pays to A in Token B.

***

**Smart Contract on-chain `Token` and `IonLock`**

1) Token A is minted
2) Token A is transfered to A
3) Token B is minted
4) Token B is transfered to B
5) Token A is transfered from A to IonLockA
6) Token B is transfered from B to IonLockB

***

**Excuted by a middleware off-chain that submits to `IonLink` on-chain smart contract**

7)  Merkle Tree is created with a leaf Merkle_A `H( to_B, token_address, ionlock_address,value)`
8)  Merkle Tree is created with a leaf Merkle_B `H( to_A, token_address, ionlock_address,value)`
9) A submits Merkle_A to IonLinkA
10) B submits Merkle_B to IonLinkB

***

**Smart Contract on-chain `IonLock` tha uses `IonLink` to verify proof**

11) B withdraws from IonLockA
12) A withdraws from IonLockB