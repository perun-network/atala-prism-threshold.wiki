The current implementation is currently lacking some intended features:

- **Precomputed Secret Primes**: The system currently uses precomputed secret primes to generate precomputations. This is done to speed up the signing process. However, an optimized prime generator will be incorporated in the precomputation phase to enhance security and efficiency.

- **Parallelization of Broadcast Communication**: At present, the communication between participants follows a sequential approach. Future versions will incorporate parallelization strategies to reduce latency and improve scalability.

- **Advanced Fault Tolerance Mechanisms**: The current system does not yet implement automated fault recovery for node failures. Future improvements will introduce mechanisms for fault tolerance and recovery.
