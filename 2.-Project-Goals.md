From the outset, the project team established very high expectations. The following list summarizes key goals for the project. A brief discussion of accomplishments ensues.

- System Design and Modeling
  - Executable System Specification model developed in SpecC
    - Model implements most Bitcoin mining node features
    - Model instrumented to measure speed and power for hashing function
  - Architecture Graphing
  - Executable Architecture Model in SpecC
  - Executable Network Transaction Level Model (TLM) in SpecC
- Design Space Exploration
  - Profiling of Multiple Processing Elements (speed and power)
  - Simulation of each Processing Element to Collect Speed and Power Metrics
- Design Space Exploration
  - Specification Model Instrumented to Collect Power Consumption Metrics
  - Simulations Include Power Data for Actual Components

All of the goals stated above were accomplished. In order to complete all of the goals, some elements of the model were simplified. None of the simplifications involved the instrumentation or measurement of speed or power. The types of simplifications are summarized as follows:

- The hashing algorithm in the hardware miner does not use the entire transaction block header provided by the mining software, but instead uses a randomizing function to mimic portions of the block header. Since those portions of the header are somewhat random in nature already, this simplification does not alter the speed or power measurements of the hashing algorithm.
- Selected data structures and representation, outside of the hardware miner, were simplified to permit abstraction of behavioral elements that were not central to the collection of speed and power metrics.
- Selected algorithms, outside of the hardware miner, were simplified to permit abstraction of behavioral elements that were not central to the collection of speed and power metrics. These include hashing functions and encryption.
- Certain interface protocols were abstracted within SpecC channels.
