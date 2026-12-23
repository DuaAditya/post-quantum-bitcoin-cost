# The Cost of Post-Quantum Bitcoin

A course paper by Aditya Dua (8 pages, 2026).

**Paper:** [The-Cost-of-Post-Quantum-Bitcoin.pdf](./The-Cost-of-Post-Quantum-Bitcoin.pdf)
**On my site:** https://duaaditya.me/projects/post-quantum-bitcoin/

## Question

What would it cost Bitcoin to migrate to post-quantum signatures, and can the migration finish before a cryptographically relevant quantum computer (CRQC) appears?

## What the paper covers

- **Threat model.** Long-exposure attacks (public key already visible on-chain) versus short-exposure attacks (key revealed while a transaction waits to confirm). BIP-361 reports that over 34% of all bitcoin sits in outputs with a visible public key.
- **Candidate schemes.** Schnorr (today) compared with FN-DSA-512, ML-DSA-44, SLH-DSA-SHA2-128s and SLH-DSA-SHA2-128f.
- **Cost model.** A 1-input, 2-output transaction for each scheme. Transactions come out 3.5x to 28.7x larger than today's, cutting a block from about 6,500 transactions to between 1,900 and 230.
- **Migration cost.** Every 100 million outputs moved takes about 47 days of block space devoted to nothing else.
- **Unmoved coins.** Freezing them (BIP-361) compared with a delayed rescue protocol. Rescue cannot work for early P2PK coins.
- **Conclusion.** The migration is feasible but takes roughly seven to nine years, so Bitcoin should start now with a hash-committed output type such as P2MR, add a post-quantum signature scheme later, and prefer rescue over a freeze.

## Notes

The paper was written for a course and has not been peer reviewed. The cost figures come from my own model of a standard transaction, so absolute throughput is higher than Bitcoin's real average. The ratios are the point.
