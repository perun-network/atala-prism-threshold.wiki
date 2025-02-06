## System Design

### Architectural Decisions

* **Option 1: Extend Apollo Library with New Modules**
   * Description: Add a separate module for threshold ECDSA inside Apollo, making it an extension to the already existing cryptographic operations. Cloud agents can call this module when required.
   * Advantages: Separation of concerns; minimal disruption to existing components.
   * Challenges: Integration testing for seamless compatibility with ECDSA in Apollo.

* **Option 2: Fork Apollo and Implement the Scheme in Core**
   * Description: Implement the threshold ECDSA functionality directly into the core of Apollo, replacing some existing ECDSA methods.
   * Advantages: Unified cryptographic operations, less overhead when switching between schemes.
   * Challenges: Higher risk of introducing bugs or breaking existing implementations using Apollo.

Our implementation is a mix of both options with the initial step of building an external library and later integrate this into a fork of Apollo. We believes this helps utilize the advantages and leverage the disadvantages of both options.

### Algorithm Decision
We choose the threshold ECDSA scheme by **Canetti et al. [CMP20]** due to its efficiency and security. It requires only **4 communication rounds**, with just the last one being online, allowing **the first 3 rounds to be preprocessed independently**. The scheme relies solely on **Paillier encryption with zero-knowledge proofs**, avoiding complex cryptographic primitives like PCGs or OTs. It also supports **proactive key refreshing** for resilience against adaptive corruption and provides **malicious security**, making it well-suited for our use case. Additionally, existing **public implementations** offer valuable references for integration. 

Reference: [Milestone 1 Report](Milestone-1-‐-Threshold-ECDSA-Signatures-for-Atala-PRISM-Report)

## Architecture
![Architecture Diagram](https://github.com/user-attachments/assets/f0a39843-7c25-4345-a95b-59210ad461cf)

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

