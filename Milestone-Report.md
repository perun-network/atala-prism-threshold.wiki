## Architectural Decisions

* **Option 1: Extend Apollo Library with New Modules**
   * Description: Add a separate module for threshold ECDSA inside Apollo, making it an extension to the already existing cryptographic operations. Cloud agents can call this module when required.
   * Advantages: Separation of concerns; minimal disruption to existing components.
   * Challenges: Integration testing for seamless compatibility with ECDSA in Apollo.

* **Option 2: Fork Apollo and Implement the Scheme in Core**
   * Description: Implement the threshold ECDSA functionality directly into the core of Apollo, replacing some existing ECDSA methods.
   * Advantages: Unified cryptographic operations, less overhead when switching between schemes.
   * Challenges: Higher risk of introducing bugs or breaking existing implementations using Apollo.

Our implementation is a mix of both options with the initial step of building an external library and later integrate this into a fork of Apollo. We believes this helps utilize the advantages and leverage the disadvantages of both options.  

---

## Comparison of Threshold ECDSA Schemes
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

## Our Choice: 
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