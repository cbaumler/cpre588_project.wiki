This section describes the design of our Bitcoin mining node. We first provide a conceptual overview that shows the design from a high level and summarizes  each of the major components. We then explain each component in greater detail. We also provide diagrams of the specification model, architecture model, architecture graph, and TLM model we developed through following the system-level design methodology. The specification model was derived from the system requirements we specified for ourselves, and the other models were developed and refined from the specification model.

#Conceptual View

At a high level our Bitcoin mining node consists of five basic components which are summarized below. These components work together to provide a complete system, allowing a user to interact with the Bitcoin peer-to-peer network by mining blocks and sending and receiving Bitcoin. 

![](https://lh3.googleusercontent.com/9p-zK6GBaYIUs4SVmfNKb1XT9L9wqYtvJV2Lb0_RexiNtEwjWl5pjGuW7XQRu1sNXGGGTusDXuO2ktYmicIl14uRZBeC9PcF6NsPVa6n6EO3-GBapkJzw3ranqtKeS8i38L6s2Q)

- **Mining Software** - This component is an abstraction that encompasses a daemon process used to receive transactions from the Peer-to-Peer Network, and a mining application that bundles transactions into blocks, delivers block headers and other parameters to the mining hardware, and interfaces with a Bitcoin “wallet” application for the storage and retrieval of locally owned Bitcoins.
- **Mining Hardware** - This component iterates through the possible nonce values (random numbers) in the header, generates hashes, and checks if the hashes are within a valid range.
- **Wallet** - This component provides storage and retrieval of locally-owned Bitcoins, receiving Bitcoin “rewards” from the Peer-to-Peer Network when successfully completing a transaction block hash before any other miners.
- **Peer-to-Peer Network** - This abstract component represents all other entities in the Bitcoin “world” that the mining node needs to interact with.  Except for the data flows into and out of the Peer-to-Peer Network, modeling of this component is beyond the scope of this project.
- **User Interface** - This component represents the test bench, used to monitor the status of the mining node, monitor transactions in-progress, query for Wallet status, and report performance statistics.

#Specification Model

The specification model we developed contains six major behaviors encapsulated within a test bench used to execute simulations. The stimulus and monitor are part of the test bench and are used to inject test inputs and monitor test outputs respectively. The four components included in the design make up the actual Bitcoin miner system. Details about each component may be found in the following subsections.

![](https://docs.google.com/drawings/image?id=sYryS6pUmxj_saJjVWe08Cw&rev=1&h=433&w=578&ac=1)

#Bitcoin Core (Network Daemon)

The Bitcoin Core component represents a Bitcoin peer node that is part of the peer-to-peer network. This component is responsible for maintaining a local copy of the blockchain as well as a pool of transactions that have yet to be included in a block. As part of the peer-to-peer network, the Bitcoin Core listens for messages from other nodes and sends its own messages to the network. Received messages inform the node of new blocks to add to the blockchain and new transactions to add to the pool. Messages sent to the network include announcing transactions created by the local wallet and announcing new blocks mined by the local miner. 

Since the Bitcoin Core is the central hub of information related to the Bitcoin protocol, it is also responsible for providing a set of remote procedure calls (RPCs) by which the other components get the data they need and interact with the network. A remote procedure call is a communication mechanism that allows a process to call a procedure on another process that may be executing on an entirely different processing element as if the procedure were being called on the current process. To implement this, a client-server model has been chosen. The server instances reside within the Bitcoin Core and communicate with the clients via a pair of request/response channels. Messages sent over these channels are packetized, containing various header and payload information to facilitate RPC. The end user is presented with an Application Program Interface (API) that allows various functions to be called. When this occurs, the client creates a message, sends it to the server, and blocks waiting for a reply. The server performs the desired action and responds. The following APIs are implemented as part of this modeling effort.

| API | Description |
| --- | ----------- |
| getblocktemplate | Returns information used to construct a block during mining |
