## Fluoride Overview

Fluoride is a lock-step escrowing mechanism, allowing two parties to swap assets "cross-chain".

Using the canonical example of Alice and Bob, we show the example of swapping two ERC20 tokens on two separate blockchains - know as A and B.

### Step 1 - Alice deposits on Blockchain A

The first step is for Alice to deposit her tokens to an escrow account on her blockchain A. To do so she must 

Input:

### Step 2 - Bob deposits on Blockchain B


### Step 3 - Alice transfers the funds to the Sodium contract

This transfer then causes the ERC223 contract to escrow the funds using the tokenFallback funciton.