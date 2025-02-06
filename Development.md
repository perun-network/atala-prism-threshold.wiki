## System Design
### Design Decision: Extend Apollo Library with New Modules
#### Chosen Option: **Option 1: Extend Apollo Library with New Modules**

##### Description:
We have decided to extend the Apollo Library by adding a separate module for threshold ECDSA, integrating it as an extension to the existing cryptographic operations within Apollo. Cloud agents can invoke this new module when necessary, without altering the core functionality of Apollo.

##### Advantages:
- **Separation of Concerns**: By modularizing the threshold ECDSA functionality, we keep it distinct from the core cryptographic processes in Apollo, which simplifies maintenance and testing.
- **Minimal Disruption**: This approach minimizes changes to the existing components of Apollo, ensuring that the overall system remains stable and backward compatible.

##### Challenges:
- **Integration Testing**: While the extension will minimize disruptions, rigorous integration testing is necessary to ensure seamless compatibility between the threshold ECDSA module and existing ECDSA operations within Apollo.

---

#### Alternative Option: Fork Apollo and Implement the Scheme in Core

##### Description:
An alternative approach would involve forking Apollo and integrating the threshold ECDSA functionality directly into its core, replacing or modifying the existing ECDSA methods.

##### Advantages:
- **Unified Cryptographic Operations**: With the threshold ECDSA functionality embedded in the core, switching between schemes would be more streamlined and incur less overhead.

##### Challenges:
- **Higher Risk**: Integrating the new functionality into the core could potentially introduce bugs or break existing implementations that rely on the current Apollo framework.

---

#### Decision Rationale:
While Option 2 offers the benefit of unified cryptographic operations, the risks of altering Apollo’s core outweighed the benefits in this case. Therefore, we chose **Option 1**, which allows for the safe extension of Apollo's functionality with minimal disruption to existing systems. This approach gives us the flexibility to ensure proper testing and validation of the new module without the complexity and risk associated with modifying Apollo's core.


### Algorithm Decision
We choose the threshold ECDSA scheme by **Canetti et al. [CMP20]** due to its efficiency and security. It requires only **4 communication rounds**, with just the last one being online, allowing **the first 3 rounds to be preprocessed independently**. The scheme relies solely on **Paillier encryption with zero-knowledge proofs**, avoiding complex cryptographic primitives like PCGs or OTs. It also supports **proactive key refreshing** for resilience against adaptive corruption and provides **malicious security**, making it well-suited for our use case. Additionally, existing **public implementations** offer valuable references for integration. 

Reference: [Milestone 1 Report](Milestone-1-‐-Threshold-ECDSA-Signatures-for-Atala-PRISM-Report)

## Architecture
![Architecture Diagram](https://github.com/user-attachments/assets/8b9b55a4-240a-4a3a-91e2-d3e72ceea566)

The project is structured into several packages:

- **`ecdsa`**: Core ECDSA functionalities and mathematical operations.
- **`precomp`**: Centralized key generation and precomputation.
- **`math`**: Mathematical operations and utilities used throughout the signing process.
- **`paillier`**: Implementation of the Paillier cryptosystem for encryption.
- **`pedersen`**: Pedersen commitment scheme with parameter generation.
- **`sign`**: Signing process management and partial signature combination.
  - **`keygen`**: 3-round Key generation protocol.
  - **`aux`**: 3-round key refresh/auxiliary-info protocol.
  - **`presign`**: 3-round presigning protocol.
- **`zero_knowledge`**: Zero-knowledge proof implementations.

## Code Structure
- **`src`**: Contains all source code.
  - **`main`**: Contains main functionality.
    - **`ecdsa`**: Core functionalities.
    - **`precomp`**: Centralized key generation and precomputation.
    - **`math`**: Mathematical operations and utilities.
    - **`paillier`**: Paillier cryptosystem implementation.
    - **`pedersen`**: Pedersen commitment management.
    - **`sign`**: Signing process management.
      - **`keygen`**: Keygen process management.
      - **`aux`**: Aux-Info process management.
      - **`presign`**: Presigning process management. 
    - **`zero_knowledge`**: Zero-knowledge proof implementations.
    
  - **`test`**: Contains functionality test.
    - **`ecdsa`**: Contains unit test for the Secp256k1 ECDSA signatures. 
    - **`math`**: Contains unit test for the `math` classes.
    - **`paillier`**: Contains unit test for the Paillier encryption scheme.
    - **`precomp`**: Contains unit test for the `precomputation` classes.
    - **`sign`**: Contains unit test for the signing of Threshold ECDSA.
    - **`zk`**: Contains unit test for zero-knowledge implementations.

