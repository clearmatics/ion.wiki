# Ion Roadmap

## Interoperability Background Reading

* [Hashed Timelock Contracts](https://en.bitcoin.it/wiki/Hashed_Timelock_Contracts)
* [State Channels](http://www.jeffcoleman.ca/state-channels/)
* [Plasma](https://plasma.io/)
* [Plasma Cash](https://ethresear.ch/t/plasma-cash-plasma-with-much-less-per-user-data-checking/1298)
* [Polkadot](https://polkadot.network/)
* [Cosmos](https://cosmos.network/)

## Assumptions

* Permissioned Blockchain network
* Cryptographic off chain tools are available - such as hashing algorithms or signatures
* Gas usage is not limited
* No minimums on throughput

## Design of the Solution

* There are 2 distinct approaches that allow value/state to be synchronously transferred between two separate blockchains
  - 2nd layer applications: developing and deploying smart contracts
  - Protocol level: potentially requiring modification to consensus mechanism and the DCN

## Implementation

### 2nd layer application

Description of the Ion Stage 1 can be found [here](https://github.com/clearmatics/ion/wiki/Ion-Stage-1).

Some of its characteristics are:
  * Escrow contract to lock funds
  * Withdraw dependent on proof of a leaf on a merkle tree, containing data from the opposite chain
  * A service (or the end users) is responsible for updating the root used to verify the proof for withdrawing funds form the escrow
  * Mechanism design and use of signatures can improve te rubostness of the main mechanics for syncing state

### Protocol level development

* Sketch of this approach was described on the Phase II Tech Arch
* Some of the main points on this solution would be
  - Consensus is able to read and update state through EVM (meaning consensus algorithm can interact with smart contracts)
  - An underlying chain (V-Chain) is used to sync state between multiple smaller blockchains
  - Nodes that belong to V-Chain and to counterparty chains are described as validators (since they have the ability to sync the state locally and publish a block with the current state)

## Road mand releases/checkpoints

Although these indicate a certain rigid structure of the development cycle, the main goal is to highlight the focus areas during each phase. The optimal situation is to have continuos deployment, that can be reviewed and improved by the stakeholders, following Agile methodologies.

### First release (until May)

* Goals
  - First impact with the interoperability problem
  - Develop first simple prototype to solve cross chain payments
  - Educational discussion of a specific problem

* The main goal of this release (named Ion Stage 1) is to have some pratical experience on approaching the interoperability problem
* This release is intended to be a simple version of the interoperability solution (2nd layer application)
* The release will include:
  - [ERC223](https://github.com/ethereum/EIPs/issues/223) Token: similar to the [asset token](https://github.com/clearmatics/asset-token)
  - IonLock: contract responsible for locking funds until an appropriate root as been submited to IonLink
  - IonLink: contract that manages roots used to prove valid withdraws from IonLock
  - Lithium: off chain service that continuously listens to the chains waiting for events from IonLock deposits
  - Beryllium: off chain service responsible for maintaining multiple TxO objects and storing the roots created
  - UI for demonstration of the concept
* Report with the specific mechanics of the solution, its flaws, and what improvements will be explored

* Open Source and comunity
  - Release of simple implementation as work in progress to github
  - Thread on ethresear.ch (or any other comunity groups) about the Ion Stage 1

* Team
  - 3 Developers / Technical researchers

### Second release (May - July)

* Goals
  - Broaden the knowledge spectrum
  - Review and dicuss critically the previous solution (why does it work, why doesn't it work)
  - Try to implement som of the solutions
  - Understand why some solutions might be appropriate for the business requirements and others not
  - Start interacting with the comunity (and opinions out of Clearmatics bubble)

* Research of other approaches
* Business requirements specification
* Improvement of Ion Stage 1 (into Stage 2)
  - Addition of signatures and other cryptographic proofs to improve robustness
  - Adapt the solution to business requirements where it is needed
* Report on findings
* Definition of goals for next approach to be implemented through a PoC (or what can be improved on Ion)

* Open Source and comunity
  - Push improvements (still as WIP)
  - Focus the discussion within the comunity towards our business requirements

* Team
  - 3 Developers / Technical researchers
  - 1 Business analyst

### Third checkpoint (July - September)

* Goals
  - First approach with a known solution to clients
  - Show how can interoperability solve a specific business problem

* Validation of approach for interoperability with clients
  - New business requirements
  - Knowledge exchange between clients and Clearmatics on the subject
* Implementation of PoC agreed previously
* Development of UI demo for clients
  - Validation of business requirements
  - Demo the mechanism appropriate for the business requirements
  - Hightlight the business problem that interoperability solves
* Discuss and define what integration tests should be done on a release of this kind

* Open Source and comunity
  - Marketing material release such as videos and blog posts about presentations to clients

* Team
  - 3 Developers / Technical researchers
  - 1 UI (demo builder)
  - 1 Business analyst

### Fourth checkpoint (September - November)

* Goals
  - Start thiking about production (what new problems it brings for our specific solution)
  - Make a decision to follow (and funnel into) in the next months

* Build basic QA framework (or test suite) against which development will have to happen in the future
* Define what is the Clearmatics solution on the interoperability problem
  - This would be the result of the research and business requirements being nailed down
* Define the main bottlenecks with the solution chosen and how those can be approached
  - Bottlenecks might be created by technology or business requirements
* Define architecture of the implementation

* Open Source and comunity
  - Query the comunity for opinions on preferences according to their business requirements
  - Closed open WIP and focus on chosen solutions

* Team
  - 3 Developers / Technical researchers
  - 1 UI (demo builder)
  - 1 QA Tester
  - 1 Business analyst (full time, requirements need to be determined before next phase)

### Fifth checkpoint (November - February)

* Goals
  - Follow good practices during development (hopefully they are in place by this time)
  - Manage output of production (post its on walls to follow progress)

* Implementation of interoperability solution
* Implementation of test suite

* Open Source and comunity
  - Nothing specific (too much involvement will be more noise than help)

* Team
  - 3 Developers / Technical researchers
  - 1 UI (demo builder)
  - 1 QA Tester
  - 1 Business analyst 

### Sixth checkpoint (February - April)

* Goals
  - Ship to clients
  - Follow ticket system and do support

* Packaging of solution
* Presentation of solution to friendly clients

* Open Source and comunity
  - Nothing specific (too much involvement will be more noise than help)

* Team
  - 2 Developers / Technical researchers
  - 1 UI (demo builder)
  - 1 QA Tester
  - 1 Business analyst 

### Seventh checkpoint (April - ...)

* Goals
  - Go back to starting point
  - Revisit old solutions
  - Research new state of the art

* Release of final solution

* Open Source and comunity
  - Marketing material in the form of blog posts and anouncements

* Team
  - 1 Developers / Technical researchers
  - 1 UI (demo builder)
  - 1 Business analyst 
