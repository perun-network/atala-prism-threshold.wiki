# Atala Prism Threshold
Welcome to the **Atala Prism Threshold ECDSA** project documentation. This repository implements the threshold ECDSA protocol as described by [Canetti et al. (2021)](https://eprint.iacr.org/2021/060). The implementation is written in Kotlin and provides secure and efficient threshold signing.

## Problem Statement
The **Atala PRISM** SSI identity wallet faces significant challenges in recovery, particularly in cases of device loss. These challenges include:
- Inability to access the wallet due to lost credentials or devices.
- The risk of unauthorized access to the wallet.
- The complexity and difficulty of the recovery process.
- The potential for permanent loss of credentials, particularly in scenarios where recovery mechanisms fail.

## Goals and Objectives
- Implement a secure **Threshold ECDSA** signing protocol.
- Ensure **malicious security** and **identifiable aborts**.
- Provide **preprocessing-based signing** with minimal interaction rounds.
- Enable integration with **Apollo's crypto services**.

## Scope
The scope of this project focuses on threshold signature schemes, particularly for **ECDSA**, in order to enable distributed credential issuance to improve the security of **Atala PRISM**.

Consequently, this approach will harden attacks against high-value issuers but also reduce the risk
of accidental key leaks or (temporary) outages.

## Potential use case: Credential Issuance and Verification:
1. **Issuance**: A group of trusted entities (e.g., government agencies, universities, or banks) collaboratively sign verifiable credentials without reconstructing the full private key. A predefined threshold of participants must cooperate to generate a valid signature.

2. **Storage**: The user receives the signed credential in their digital wallet, ensuring self-sovereign control.

3. **Verification**: When presenting credentials (e.g., to an employer or service provider), verifiers authenticate them using standard ECDSA verification without requiring changes to their systems.

4. **Security & Resilience**: The distributed signing process prevents single points of failure, mitigating cyber threats and ensuring continued credential issuance even if some issuers are compromised.

5. **Applications**: Government-issued IDs, academic certifications, and financial or healthcare credentials requiring high trust and long-term verifiability.