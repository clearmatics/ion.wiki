WIP

Ion is designed to provide a simple library in the form of interfaces that can be use to build cross-system interacting applications. The aim of Ion is two-fold. 

Our high-level aim is to achieve generalised interoperability. Generalised interoperability is the ability to connect two systems and allow them to interact with each other as if they were one system. Facilitating such a connection is the design goal of Ion and achieving it without being opinionated on the target systems or the target use cases is the core of the Ion protocol. We abstract away the specifics and focus on the fundamental mechanisms via which a common language can be built.  

Our second aim is to use this abstraction to obfuscate the complexities of the interoperability between two systems away from the developer allowing greater innovation of possible use cases to bridge a distributed ecosystem. We see most of the value and motivation for Ion in the meaningful connection across separate siloed functional systems that would create more value and utility in a cross-functional ecosystem. Thus easing the development process of these applications is an important goal of Ion.

The Ion protocol describes an architecture that separates the core of interoperability into two discrete layers. The implementation of this architecture in each instance of a required bilateral system interaction defines the interface that can be used to develop applications across the two systems.

## Abstracting the complexity

Connecting disparate systems is hard. Doing so requires deep understanding of each network, the topology, motivations and purpose, and more depending on the networks themselves. Only until an understanding of each network intended to interoperate is gained can you begin to bridge them. Many solutions simplify this bridge through greater assumptions or constraints to the mechanism. We find these too restrictive and do not facilitate a generalised interoperability that can flexibly support a future interwoven mesh of systems that should be able to interact freely. Thus understanding each system deeply and creating deep bridges between them is the only way we see a truly interconnected future.

The complexities behind the individual system properties is what inhibits building applications or use-cases or innovating across different networks. In order to progress to a state where the meaningful interactions between chains is the focus we need to obfuscate the difficulties in bridging them. The Ion protocol aims to describe an architecture for a simple interface that encapsulates all the details and implication of connecting different systems to allow applications to be built upon.

Our two protocol layers:

* State Persistence
* State Validation

### State Persistence

Disparate systems lie totally separate. In order to connect them there must be transmission of data from one to another. The state persistence layer handles the storage of data from one system on another.

As both systems are independent their data is also written in differing formats/encoding. Stored state must also be intelligible by the destination system and thus translation of source system data to destination system data formats is essential.

Crucially the data stored is also the data that will be leveraged by applications on the system to interact with the state from another. Thus this also becomes the interface through which application developers will access external state meaning the designing of this interface must be as minimal as possible.

### State Validation



## Building your application

