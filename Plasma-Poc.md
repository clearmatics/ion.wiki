## Code Structure

Flow of the code is as follows:

1. Lithium generates merkle roots

2. Sodium takes these new states from lithium

3. Fluoride escrows the funds and releases when Sodium provides correct release proofs


## Fluoride

Alice wishes trade token A on chain A, with Bobs token B on chain B.

### Step 1:

Alice locks her funds on chain A.

Requires: 
 - address of fluoride contract on A
 - timeout expiry
 - address of token contract on A
 - amount of token to be deposited on A
 - signature from A
 - address of fluoride contract on B
 - root hash of current state of B
 - some signature from B
 - some signature C
