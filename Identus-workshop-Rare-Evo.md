[Video](https://youtu.be/vlBsXzNqvDc)

**Quick Recap**  
The workshop introduced participants to Hyperledger Identus concepts and protocols, including digital identity, verifiable credentials, and DIDComm v2, with demonstrations of the end-to-end flow for issuing, verifying, and holding credentials on the Cardano blockchain. The team discussed their ongoing development work, including SDKs for multiple platforms, cloud agent platforms, and mediator systems for secure communication, while emphasizing the importance of decentralized approaches and chain-agnostic implementations. The session concluded with discussions about verifiable credentials in various use cases, including educational authentication and age verification, along with an overview of the platform's architecture and open-source contributions.

**Next Steps**

* Hyperledger Identus team to continue development of SDKs to match feature parity with cloud agent implementation  
* Socious team to continue using Hyperledger Identus for their decentralized ecosystem products including Socious Fund and Socious Work  
* Hyperledger Identus team to maintain support for both traditional seed phrase and new recovery file options for wallet management  
* Hyperledger Identus team to add support of Mdoc credential support for Android, Google, and Apple integration.  
* Hyperledger Identus team to maintain and improve the out-of-band credential exchange specification  
* Hyperledger Identus team to continue supporting the presentation exchange 2.0 specification across all SDKs  
* Socious team to expand use of Hyperledger Identus for age verification in alcohol sales across Japan  
* Hyperledger Identus team to maintain and improve the selective disclosure feature for sensitive information protection  
* Identus team to explore OIDC, OIDC VC, and OIDC VP for communication protocols  
* Ry to publish the recorded meeting on the LFDT YouTube channel  
* Attendees to review use case tracker on https://www.lfdecentralizedtrust.org/learn/use-case-tracker  
* Attendees to email rjones@linuxfoundation.org for use case information  
* Attendees to join LFDT working groups for contribution opportunities

**Summary**  
**Hyperledger Identus Workshop Overview:**  
The workshop, led by Javier and Gonçalo, introduced participants to Hyperledger Identus, focusing on digital identity concepts, verifiable credentials, and protocols like DIDComm v2. Javier highlighted the project's evolution, its integration with Hyperledger, and its support for various credential types, including JWT, selective disclosure, and zero-knowledge proofs. The team discussed their ongoing work, including the development of SDKs for multiple platforms, a cloud agent platform for issuing credentials, and a mediator for secure communication. Participants were encouraged to reach out for assistance with setting up meetings or addressing any questions.

**Cardano Identus Workshop Overview:**  
Javier led a workshop on using Identus on the Cardano blockchain, demonstrating the end-to-end flow for issuing, verifying, and holding credentials. He explained how to publish did’s on the blockchain using the Lace wallet and showed code examples for creating and verifying credentials. The workshop covered the process of creating a credential offer, sharing it with a holder, and verifying the credential with a verifier, all while emphasizing the importance of decentralized publishing and blockchain-based verification. Javier also addressed questions about the chain-agnostic nature of the implementation and mentioned ongoing work to integrate wallet addresses with did’s.

**Decentralized SDK Integration Strategies:**  
Javier discussed the importance of developing agnostic implementations to facilitate integration with various technologies and protocols, emphasizing the flexibility of their SDK over other solutions. He highlighted the benefits of their decentralized approach, which reduces the need for centralized services, and mentioned ongoing efforts to enhance the SDK's capabilities across different platforms. Siera, representing Socious, expressed gratitude for the team's work on Hyper Identus and discussed their use of the technology in creating decentralized products like Socious Fund and Socious Work, which empower founders and facilitate hiring. He also promoted an upcoming event in Japan and encouraged contributions to the open-source project.

**Verifiable Credentials for Trust Assurance:**  
Siera discussed the importance of verifiable credentials and their role in combating educational certificate fraud, highlighting cases where individuals were forced to resign or were arrested due to falsified credentials. He explained how Hyperledger Identus can help authenticate credentials quickly and efficiently, reducing the need for time-consuming and costly background checks. Siera also described two main use cases for Hyperledger Identus: anonymous account verification for the Socious Fund crowdfunding platform, which aims to address investment disparities by allowing community members to make funding decisions, and anonymous age verification for age-restricted substances.

**Self-Sovereign Identity Platform Development**:  
Siera discussed a Japanese alcohol sales company's need for age verification without collecting personal information, leading to the development of a no-code platform for self-sovereign identity. He then explained improvements to the SDK for managing seed phrases, introducing a two-factor authentication system using recovery files protected by passwords. Siera encouraged open source contributions to the project and reminded attendees about free shirts and stickers available at the booth.

**Credential Wallet System Development:**  
Gonçalo discussed the development of a wallet system that supports credentials, issuers, and orders, focusing on how holders can manage and recover their credentials using a seed phrase and derivation paths. He explained that the system allows for the rotation of public keys and the recovery of did’s, but not the recovery of credentials themselves. Gonçalo also described the process of issuing credentials through cloud agents and the use of SD-JWT credentials, highlighting the role of verifiers and the ability for holders to request verifications. He mentioned ongoing work to specify how credentials are presented on wallets and the importance of encryption and backup features provided by the SDK.

**Blockchain Platform Architecture Overview:**  
Gonçalo discussed the platform's architecture, emphasizing its abstract and modular design to support various blockchain implementations and use cases, including government, ticketing, and medical records. He highlighted the platform's flexibility, allowing for changes in cryptographic libraries and the addition of custom methods, while maintaining compatibility. Gonçalo also mentioned the importance of open-source contributions and invited attendees to get involved. He concluded by emphasizing the focus on cost savings rather than revenue generation in the identity and credentials verification space.  
