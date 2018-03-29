# Ion
Ion is a general purpose mechanism used to transfer Events from one Ethereum blockchain to another, instead of sending each event on chain A to chain B it compresses all events for each block into a merkle tree and only the root hash is sent across, on the other chain a merkle proof can be used as evidence that an event occurred.
A distributed Authority DAO is used to ensure that only valid notarised merkle roots can be relayed to other chains, contracts which need to verify a merkle proof must implicitly trust that the information being provided is correct. This makes the system less complicated as a whole, but introduces a single point of failure.
Great care has been taken to allow this system to be easily scalable and resiliant, only the on-chain components maintain state, any ephemeral state the off-chain components need can be quickly recovered by querying the on-chain components.
## Components
The Ion constellation is composed of the following elements:
 * **Lithium**: Off-chain event Logger and merkle tree manager
 * **Beryllium**: Off-chain merkle-root notary and relay
 * **Sodium**: On-chain merkle-proof validator
 * **Hydrogen**: Multi-chain Authority DAO


Lithium monitors the source chain and compiles events into a merkle tree for each block, it can be queried to provide a merkle proof for any event or the merkle root for any block.
Beryllium verifies the merkle trees produced by Lithium, it then relays the merkle roots for each block to the Sodium contact on upstream block chains.
Sodium can be used by smart contracts to verify merkle proofs, it can only be updated with new merkle roots if they have been verified by Hydrogen to have been notarised by Beryllium.
Hydrogen is a distributed Authority DAO, with approval from the authority it can be cloned from its starting chain onto other chains, it is used to verify instructions and updates are authentic.

      Chain A   |    Off-Chain       |   Chain B
     ________   |    ____     ____   |    ____     ___
    /        \  |   /    \   /    \  |   /    \   /   \
    | Events |--|-->| Li |<->| Be |--|-->| Na |<->| H |
    \________/  |   \____/   \____/  |   \____/   \___/
                |                    |
### Lithium: Event Logger and Merkle Manager
This component compiles merkle trees and provides proofs for Events emmitted by Ethereum blocks. The service can be asked 'What is the Merkle Root of Block N', it can also be asked 'What is the Merkle Proof for Event X in Block N'.
If the block hasn't been mined yet it will not provide the merkle root. In order to provide the merkle proof of an event it must either have the merkle tree for that block available with an index to map between the event and the leaf node in the tree.
It fits into the bigger picture like this:
 1. After the block has been mined the merkle root is synchronised with the other chain
 2. When the next block on the other chain has been mined the proofs will be valid
 3. This means anybody wishing to provide a merkle proof needs to wait for 2 blocks to be mined
 4. Then they can query the Lithium service for the merkle proof of their event
 5. This merkle proof can then be validated on the other chain
This service can operate with no persistent state as all information it needs is held by the Ethereum chain it queries. However, the merkle trees for recent blocks should be cached as they can be expensive to regenerate on-demand.
Lithium has the following methods exposed:
 * `GetRoot(block_no)` - Returns merkle root for the required block, if block not mined yet, error
 * `GetProof(block_no, event_id)` - Returns all information necessary to prove the event occurred when all that's known is the block number and the merkle root
The result of `GetProof` can be passed, along with the `block_no` to the `Prove` function of Sodium.
For more details on generating the merkle root and proofs, see: http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.84.9700&rep=rep1&type=pdf
#### Threats
The Lithium service can lie and insert spurious nodes into the merkle tree, a trust relationship exists between anything that relies on the output of Lithium and doesn't perform the same computation, therefore it trusts Lithium.
The Lithium service relies on a connection to an Ethereum instance, it must validate that the information retrieved from Ethereum has not been intercepted or tampered with to the best of its knowledge.
### Beryllium: Merkle root notary and relay
This component notarises the merkle roots from Lithium and relays them to upstream chains by invoking the `Update` method of the Sodium contract. It must notarise them so Sodium can know the merkle roots are coming from a trusted authorative source while allowing anybody to relay the message.
In its simplest form it does the following:
 * Request merkle roots from Lithium for each block
 * Only notarise each merkle root once
 * Deliver the merkle roots to Sodium
#### Scalability and Threats
In a distributed setting there may be multiple Beryllium nodes and multiple Lithium nodes there are further concerns which must be taken into account. Because Beryllium is the authorative source of truth to all Sodium elements it is important to reduce the possibilty that tampering with either Lithium of Beryllium could insert fake events into the merkle roots.
For example:
 * With multiple Lithium nodes, Beryllium must verify there is a consensus among them. The underlying Ethereum nodes should handle one level of the consensus, however we need to make sure that a single compromised Lithium node cannot include fake Events into the merkle root.
 * A simple 51% majority of Lithium nodes can be accepted as the truth, however there are edge cases when a Lithium node is down - does this count towards a 'no vote', or an 'abstain' and how does this influence the consensus.
 * With multiple Beryllium nodes there must be a consensus between them to agree on the Lithium readings they independently make to ensure that whichever merkle root they all choose can't have been tampered with by a rogue actor.
The simplest form of Beryllium is a single node which is tightly coupled with a single Lithium instance, in this case there is an absolute trust relationship between the two and none of the threats mentioned above need to be countered, but as soon as there are multiple Lithium or Beryllium nodes, or any combination thereof, it is necessary to introduce a consensus mechanism.
We recommend implementing Beryllium first in the tightly-coupled fashion, and when necessary undertaking further work to adapt Beryllium to operate as a state machine ontop of Tendermint, then scaling out by adding more Lithium and Beryllium nodes.
#### Questions
 * Do the merkle roots need to be relayed in-order?
 * Can the relay skip some blocks, for example if only the last 100 blocks are needed, is it necessary to sync all previous blocks even if they won't be needed.
### Sodium: On-Chain Merkle Proof Validator
This contract accepts merkle roots notarised by Beryllium and allows other smart contracts on the same chain to verify if an event was observed. Anybody can relay the merkle roots from Beryllium to Sodium as long as they pay the Gas.
Sodium keeps an internal mapping of `block no -> merkle root`, to verify a merkle proof the prover must provide the following information:
 * leaf content, where `H(content) = leaf`
 * Non-leaf path
The `Update` method accepts:
 * Block Number (`uint`)
 * Merkle Root (`bytes32`)
 * Proof of Authority (`bytes`)
The `Prove` method accepts:
 * Block Number (`uint`)
 * Merkle Path (`bytes`)
For the `Update` method the hash of parameters `Block Number` and `Merkle Root` is passed to the authority validator contract along with the `Proof of Authority` bytes, the contract will `revert()` if invalid authority proof is provided.
### Authority DAO (Hydrogen)
This provides a mechanism for an authority to prove its decisions or state, and for the authority state to be relayed across multiple chains.
The authority contract has the following state variables:
 * Sequence
 * Authorise Contract Address
 * Authorise Contract Code Hash
 * Approved contract addresses (for `this`)
 * Proof of liveness (block height)
It has a single method `Update()` which accepts the full new state and authorisation for the state change. Updates must be applied in sequence and are the only mechanism to modify the contract.
The Authorise Contract is a contract which can perform arbitrary verification of proof of authority. It is called using `staticcall` and cannot modify state, this is required so that the Authority State can be relayed across multiple block-chains while keeping the DAO contract as simple as possible.
If the Authorise Contract validates a majority of signatures, the signer addresses must be included in the contract, to modify the members the Authorise Contract must be changed. The AuthoriseContractCodeHash is used to verify the contract has the correct code, again this is necessary for the state to be relayed to another chain.
## Implementation
The implementation is easiest done incrementally and some bits can be done in parallel, where things that are linked together should probably be done by the same person or the data that either side needs to handle should be specified first:

Chunk 1:
 * Lithium, merkle tree builder from items (go)
 * Sodium, merkle tree validator (solidity)

Chunk 2:
 * Beryllium notarise things (go)
 * Sodium verify signatures (solidity)

Chunk 3:
 * Hydrogen, mock interfaces
## Related Projects and References
 - [Tendermint Merkalized Immutable AVL+ tree](https://github.com/tendermint/iavl)
 - [Trusted Relay Networks](https://blog.gridplus.io/introducing-trusted-relay-networks-6c168f72a6f6)
 - [ETGate](https://github.com/mossid/etgate) [Article](https://blog.cosmos.network/etgate-md-6a31f049a62f) (uses IAVL trees)
 - [BTCRelay](https://github.com/ethereum/btcrelay)
 - [BankEx/PlasmaETHexchange](https://github.com/BankEx/PlasmaETHexchange)
## Design Decisions
One option was to validate Ethereum block headers and transaction receipts to check if an action had happened on another chain, this was decided against and instead a slimmed down version of the concept is used instead because:
 * Validating Ethereum block headers is complicated and expensive, it costs an estimated 2.8 million Gas to perform this option: see: https://medium.com/@loiluu/peacerelay-connecting-the-many-ethereum-blockchains-22605c300ad3
 * The NP-hard problem of `HASH(x) = leaf` must be proven, to check that not only is a transaction ID valid, but to verify that it is what it purports to be (e.g Alice Deposits X for Bob)
 * It must be possible to validate events from non-Ethereum chains
### Design Problems
Regardless of other decisions the biggest problem with this design is with the amount of information transferred between the two chains. In the worst case scenario every event emitted on Chain A is proven on Chain B, the proof requires a `log(n)*32` byte overhead where `n` is the number of leafs in the merkle tree.
Because of the nature of Ethereum the arguments to all contract invocations are stored forever, this becomes a problem because in order to prove the NP-hard problem of `H(x) = leaf` you must also provide `x` otherwise you cannot verify anything other than "This is a hash which exists in the set", rather than "This Deposit of X from Alice, which when hashed exists in the set".
This means that the full contents of every event (`x for H(x)`) from on Chain A that is verified on Chain B is also stored on Chain B, in addition to the merkle proof for the event.
If all that was needed to validate an event on Chain B was "Does `H(x)` exist in this set?" then a mapping could be used, where the keys of all known hashes of `x` could be used to verify if an event is valid. But that wouldn't solve the "Is it Alice, and what is X" problem.
Anyway, the ideal 1-1 production/consumption ratio you have the following pattern:
 * For every event, it's hashed (`H(x)`), each hash is replicated onto the other chain
 * This gives you `(n*32) + (notary overhead)` bytes replicated to the other chain
 * Then, for each `n` you also provide `x`, which gives you `(n*32) + (n*avg(len(x))) + (notary overhead)` bytes in total consumed on the other chain.
With a merkle proof for each `n` you not only provide `x` but you also have to show `log(n)*32` as 'proof', which makes `32 + (n*avg(len(x)) + (log(n)*32))` total information replicated to chain B to prove events from chain A...
The cross-over point is the number of events consumed on chain B versus the number of events produced on chain A, lets take a simple example and some assumptions:
 * Number of events emmitted per block `n`
 * Number of events consumed per block `c`
 * Height of tree per block `h = O(log n)`
 * Average size of leaf data `x` where `H(x)` is the leaf
 * Size of merkle proof for each leaf `2 * h * len(H(x)) - 1`
Where the lower bound is `(n * len(H(x))) + (n * avg(len(x)))` iif every event is consumed for a 1-1 mapping and the upper bound is `(n * (2 * h * len(H(x)) - 1)) + (n * avg(len(x)))` for a merkle proof where every item is consumed.
Using the formula `(((n * len_h_x) + (n * avg_len_x)) / n) - avg_len_x` the average overhead per `len(x)` is `32` where `len(H(x)) = 32` regardless of `n`.
Whereas `((n * (2 * h * len_h_x - 1)) + (n * avg_len_x)) / n  - avg_len_x` results in `442` bytes of overhead per `x` with `n=1024`, `398` bytes with `n=512` and `709` bytes with `n=2**16`.
Intuitively, given the merkle proof and `x` must be stored permanently, the system gets less and less efficient the higher `n` gets.
If the merkle proofs *and* the arguments aren't stored permanently then it's much cheaper to validate only the merkle proofs before storing the result on the blockchain - but the block chain requires the merkle proofs to be stored because the entire history must be deterministic.