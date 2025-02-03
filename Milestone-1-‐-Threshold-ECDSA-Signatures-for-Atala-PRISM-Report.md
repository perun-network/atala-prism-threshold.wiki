# Threshold ECDSA Signatures for Atala PRISM
**Abstract:** In a self-sovereign identity system, issuers issue verifiable credentials to other participants by digitally signing a collection of specific attributes, e.g., their personal identification data.
After receiving a credential in a wallet, users can present the attributes attested in the credential in a privacy-preserving manner to other parties, who can verify its authenticity by verifying the issuer's signature.
However, in many cases, such as in Atala PRISM, credential issuance relies on a single entity holding a single (ECDSA) key pair, leading to a single point of failure for potential cyberattacks or outages.
Therefore, in this report, we propose the usage of a threshold ECDSA scheme for credential issuance, which distributes the trust among multiple entities while keeping credential verification unchanged.
We analyze state-of-the-art threshold ECDSA signature schemes and compare them systematically in terms of security and efficiency relevant to distributed credential issuance. 
Based on our selection, we outline the high-level implementation plan of the threshold signature scheme and the integration of Atala PRISM.


[Atala_PRISM_Threshold_ECDSA_Report.pdf](https://github.com/user-attachments/files/16099716/Atala_PRISM_Threshold_ECDSA_Report.pdf)
