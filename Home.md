# Atala Prism Threshold
Welcome to the **Atala Prism Threshold ECDSA** project documentation. This repository implements the threshold ECDSA protocol as described by [Canetti et al. (2021)](https://eprint.iacr.org/2021/060). The implementation is written in Kotlin and provides secure and efficient threshold signing.

## Problem Statement
The Atala PRISM SSI identity wallet faces significant challenges in recovery, particularly in cases of device loss. These challenges include:
- Inability to access the wallet due to lost credentials or devices.
- The risk of unauthorized access to the wallet.
- The complexity and difficulty of the recovery process.
- The potential for permanent loss of credentials, particularly in scenarios where recovery mechanisms fail.

## Goals and Objectives
- Implement a secure **Threshold ECDSA** signing protocol.
- Ensure **malicious security** and **identifiable aborts**.
- Provide **preprocessing-based signing** with minimal interaction rounds.
- Enable integration with **Apollo's crypto services**.

## Scope & Use Cases
- [Define project scope]
- Potential use cases:
  - [Use case 1]
  - [Use case 2]