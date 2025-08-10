[Video here](https://youtu.be/4saglmQVxU0)

## Next Steps
Hendrik to update the SDK documentation to include Python as a supported language.
Hendrik to provide more information on the maximum size limit for transactions in a Hiero-based network.
Development team to continue working on improving the developer experience for enterprise developers using Hiero.
Hendrik to share more details about the solo tool for setting up and maintaining Hiero-based networks.
Development team to investigate and potentially implement support for other consensus algorithms besides EVM in Hiero.

## Summary
### Distributed Ledgers in Banking Transactions:

Hendrik explained the concept of distributed ledgers using a real-world use case of money transfer between banks in South Africa and South Korea. The current system involves multiple steps and fees, taking up to 6 business days. By using Hedera's network for a proof of concept, the banks were able to reduce transaction time to less than a minute and costs to less than 10 cents, while still maintaining a fee for their services.



### Hedera Network and Hiro Project:

Hendrik discussed the Hedera network, highlighting its decentralized structure with a council of companies from various industries and regions operating the consensus nodes. He emphasized Hedera's high transaction speed and low energy costs compared to other networks. Hendrik also introduced the Hiro project, an open-source implementation of the Hedera network hosted by the Linux Foundation's Decentralized Trust. He noted that Hiro has attracted over 22,000 contributions from more than 400 individuals across 50 companies since its launch, making it a vendor-neutral and collaborative project. Hendrik concluded by explaining the role of open-source foundations like the Linux Foundation in fostering trust and sustainability in enterprise software development.



### Hedera Java NFT Development Demo:

Hendrik presented a live coding session demonstrating how to interact with a Hiero-based network using a Java SDK. He showed how to set up a Spring Boot application that can mint NFTs on the Hedera testnet, with 1,000 HBAR available daily for testing purposes. The application uses environment variables to securely store account information, and Hendrik walked through the process of configuring the application to connect to the testnet and minting an NFT, which could be verified on HashScan.



### Hiro SDK Token Development Demo:

Hendrik demonstrated how to create and manage tokens using Hiero SDKs, including a low-level example of creating a token transaction. He explained two testing approaches: running tests against a testnet network, which incurs costs, and using a Github action to set up a full Hiero network for integration testing. Hendrik also showed a prototype for running a full network in a Docker container, which is currently in development and takes time to set up.



### Hiero for Private Network Development:

Hendrik explained the benefits of using Hiero to build private networks based on the Hedera code, such as sharing test data securely among companies or universities. He clarified that while Hiero is compatible with Ethereum through its EVM, it cannot directly support smart contracts from other blockchains like Polkadot. Hendrik demonstrated how to set up and interact with a private network using the Hiero SDK, showcasing its service-based infrastructure and capabilities.
