#Introduction

According to Alqassem and Svetinovic in their paper “Towards Reference Architecture for Cryptocurrencies: Bitcoin Architectural Analysis,” a new financial technology labeled a “cryptocurrency” is emerging where digital money is treated as a currency, a global digital payment system, and a peer-to-peer electronic financial institution. They go on to describe how cryptocurrencies work by providing a public ledger for storing transactions that is distributed across all the nodes in a peer-to-peer network.

Several different cryptocurrencies have been created, with "Bitcoin" being the most recognizable name. The technology associated with the Bitcoin "system" covers many areas, including something known as Bitcoin "mining". Bitcoin mining involves specialized processing nodes designed to support validation of Bitcoin transactions through the use of 256-bit hash codes, using the NSA's standardized SHA-256 hashing algorithm. 

Bitcoin "miners" monitor the Bitcoin network, looking for transactions to validate. A mining “node” bundles one or more transactions into a “block”, then begins computing SHA-256 hashes to validate the transaction block. Upon successful completion, the mining node submits the hash to the Bitcoin network and receives a number of Bitcoins as a reward. This process of rewarding a successful miner with Bitcoins is the mechanism by which Bitcoins are “minted”. The challenge with mining comes from the fact that many "miners" are working to solve the same problem simultaneously. Only the first miner to report a successful hash receives the reward, making speed a key objective of any mining node.

The key to profitable mining is to minimize the power consumption of the mining hardware while maximizing its speed. In their paper “A Green Computing Based Architecture Comparison and Analysis,” Feng and Lung emphasize the importance of simulation in designing low power embedded systems. This mindset has been carried forward in the implementation of this project which attempts to model and simulate a Bitcoin mining node.
Paragraph 3.1 (Conceptual View) describes a notional mining node, forming the basis for the project design. Note that this conceptual view is simplified to illustrate the basic concepts of a Bitcoin mining node; additional details emerge in the Specification Model section (paragraph 3.2).

The Team 4 project involves the design of a Bitcoin mining node, with a focus on performance measurements for the SHA-256 hashing algorithm. These measurements are captured for a number of target processing elements to help identify an optimal solution.

Source code and test data associated with the project are provided in a separate file (zip folder). Paragraph 6 (References) provides a list of files included in the folder.
