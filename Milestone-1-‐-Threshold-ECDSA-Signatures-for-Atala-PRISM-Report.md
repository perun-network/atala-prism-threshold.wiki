# Threshold ECDSA Signatures for Atala PRISM
**Abstract:** In a self-sovereign identity system, issuers issue verifiable credentials to other participants by digitally signing a collection of specific attributes, e.g., their personal identification data.
After receiving a credential in a wallet, users can present the attributes attested in the credential in a privacy-preserving manner to other parties, who can verify its authenticity by verifying the issuer's signature.
However, in many cases, such as in Atala PRISM, credential issuance relies on a single entity holding a single (ECDSA) key pair, leading to a single point of failure for potential cyberattacks or outages.
Therefore, in this report, we propose the usage of a threshold ECDSA scheme for credential issuance, which distributes the trust among multiple entities while keeping credential verification unchanged.
We analyze state-of-the-art threshold ECDSA signature schemes and compare them systematically in terms of security and efficiency relevant to distributed credential issuance. 
Based on our selection, we outline the high-level implementation plan of the threshold signature scheme and the integration of Atala PRISM.

### Comparison of Threshold ECDSA Schemes
| **Scheme**            | **Security Model**                            | **Adversary Model**             | **Majority**  | **Rounds (Online)**     | **Implementable**                  | **References**          |
|-----------------------|-----------------------------------------------|---------------------------------|---------------|-------------------------|------------------------------------|-------------------------|
| Gennaro18 [GG18]       | DDH, strong RSA                               | Static, h-b-c dishonest         | Dishonest     | 9 rounds                | Yes [Zen23; BNB24]                | [GG18]                  |
| Lindell [LN18]         | UC model, DDH, Paillier Ind.                  | Static, malicious dishonest     | Dishonest     | 8 rounds                | Partly in [nak20]                 | [LN18]                  |
| Doerner19 [Doe+19]     | UC model, ECDH                                | Static, h-b-c dishonest         | Dishonest     | 6 + ⌈log t⌉ rounds (1 online) | Yes [Nor23]                      | [Doe19]                 |
| Canetti [CMP20]        | UC model, DDH, strong RSA                     | Adaptive, malicious, IA         | Dishonest     | 4 rounds (1 online)      | Yes [Tau24]                       | [CMP20]                 |
| Castagnos [Cas+20]     | DDH, strong root assumption, low order        | Static, h-b-c dishonest         | Dishonest     | 8 rounds                | Limited references [CL15]         | [Cas20]                 |
| Gągol [Gąg+20]         | UC model, DDH, (other req. primitives)        | Static, malicious, IA           | Dishonest     | 13 rounds (3 online)     | Yes, similar to [LN18]            | [Gąg20]                 |
| Gennaro20 [GG20]       | DDH, strong RSA                               | Static, h-b-c dishonest         | Dishonest     | 7 rounds (1 online)      | Yes [Zen23]                       | [GG20]                  |
| Abram [Abr+22]         | UC model, ROM, Module-LPN w/ static leakage   | Static, malicious, IA           | Dishonest     | 2 rounds (1 online) + PCG setup | Complex, PCGs, trusted dealer [Zen21] | [Abr22]                 |
| Damgård [Dam+22]       | Only ECDSA                                    | Static, h-b-c honest            | Honest        | 4 rounds (1 online)      | Yes                               | [Dam22]                 |
| Doerner23 [Doe+23]     | UC model, ROM (others of VOLE instantiation)  | Static, malicious               | Dishonest     | 3 rounds, more complex (OT-based VOLEs) | Yes                       | [Doe23]                 |

### Notes:
- "Rounds" refers to the total number of rounds, and "(Online)" indicates how many rounds are interactive.
- "Malicious" vs "Dishonest" Majority refers to whether the scheme assumes some parties may try to actively subvert the protocol (malicious) or just act in their own interest (dishonest).
- References can be found in the accompany report.
---

### Our Choice: 
We decide to build upon the threshold ECDSA scheme proposed by Canetti et al.
[CMP20]. Concretely, their scheme only requires 4 communication rounds, while only the last one is
online. Due to this fact, the first 3 rounds can be executed independently from a concrete signature
request in a dedicated preprocessing phase. Furthermore, their scheme requires no complex or novel
cryptographic building blocks like PCGs or OTs and instead only relies on Paillier encryption with
zero-knowledge (range) proofs. The Paillier encryption scheme is used as a commitment scheme
that provides perfect binding and computationally hiding and is used in the proof to extract the
adversaries’ secrets. Since their scheme supports proactive key refreshing to ensure security against
adaptive corruption in addition to providing malicious security, this scheme is further suitable for
our application. Also, there already exists publicly available implementations of this scheme that
can be used as a reference for our integration task.


[Atala_PRISM_Threshold_ECDSA_Report.pdf](https://github.com/user-attachments/files/16099716/Atala_PRISM_Threshold_ECDSA_Report.pdf)
