This section describes the design of our Bitcoin mining node. We first provide a conceptual overview that shows the design from a high level and summarizes  each of the major components. We then explain each component in greater detail. We also provide diagrams of the specification model, architecture model, architecture graph, and TLM model we developed through following the system-level design methodology. The specification model was derived from the system requirements we specified for ourselves, and the other models were developed and refined from the specification model.

#Conceptual View

At a high level our Bitcoin mining node consists of five basic components which are summarized below. These components work together to provide a complete system, allowing a user to interact with the Bitcoin peer-to-peer network by mining blocks and sending and receiving Bitcoin. 

![](https://lh3.googleusercontent.com/9p-zK6GBaYIUs4SVmfNKb1XT9L9wqYtvJV2Lb0_RexiNtEwjWl5pjGuW7XQRu1sNXGGGTusDXuO2ktYmicIl14uRZBeC9PcF6NsPVa6n6EO3-GBapkJzw3ranqtKeS8i38L6s2Q)