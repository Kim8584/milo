# Aptos Foundation Grant Application: Milo (Proof-to-Move Toolkit)

---

## 1. General & Project Information

- **Project Name:** Milo
- **Tagline:** Automated Proof-to-Move Compiler for Gas-Optimized Zero-Knowledge Verification on Aptos
- **Target Grant Track:** Developer Tooling & Infrastructure (Ecosystem Grant)
- **Open Source Repository:** [https://github.com/Kim8584/milo](https://github.com/Kim8584/milo)
- **License:** Apache-2.0
- **Primary Contact:** Kimani (GitHub: `@Kim8584`)
- **Project Stage:** Functional MVP (Core Groth16 generator working, benchmarked, and verified on Aptos Move VM with 14/14 test cases passing).

---

## 2. Project Description & Problem Statement

### The Problem
Zero-Knowledge Proofs (ZKPs) are critical for privacy-preserving DeFi, compliance identity (DID), off-chain compute scaling, and verifiable gaming. While developers widely write circuits in **Circom / snarkjs** (and increasingly **Noir**), deploying these verifiers on Aptos requires:
1. Manually translating complex cryptographic verification equations into Move.
2. Handling low-level point decompression, coordinate endianness, and field constraints without native standard templates.
3. Managing excessive gas costs: a naive Groth16 verifier executing 4 individual pairings burns over **1,540 gas units** on pairings alone.

### The Solution: Milo
**Milo** is a developer-first CLI and compiler that takes standard snarkjs artifacts (`verification_key.json`, `proof.json`, `public.json`) and outputs:
1. A **ready-to-deploy, gas-optimized Move module**.
2. Serialized **`call_args.json`** for direct transaction submission.
3. Precomputed cryptographic constants that eliminate redundant computations.

---

## 3. Technical Innovation & Aptos Architecture

### How Milo Cuts Verification Cost by >58%
Groth16 verification checks the equation:
$$e(A, B) = e(\alpha, \beta) \cdot e(L, \gamma) \cdot e(C, \delta)$$

Instead of issuing 4 separate pairing calls (which incurs 4 separate Miller loops and 4 expensive Final Exponentiations), Milo employs a **two-fold optimization**:
1. **Off-Chain Precomputation (4 pairs → 3 pairs):**  
   The pairing $e(\alpha, \beta) \in F_{q^{12}}$ is invariant for a circuit. Milo computes it once during generation and embeds it as a 384-byte constant in Move bytecode, alongside negated points $-\gamma, -\delta \in G_2$.
2. **Batched Pairing via `crypto_algebra::multi_pairing` (4 Final Exponentiations → 1):**  
   Milo batches the remaining three pairs ($[A, L, C]$ against $[B, -\gamma, -\delta]$) into a single call. This shares the Miller loop and runs **only one Final Exponentiation**, reducing pairing gas on Aptos from **1,541.74** to **607.77 gas units**.

### Verified Benchmarks (Aptos Move VM, BN254)

| Circuit | Public Inputs | Naive Gas | Milo Prepared Gas | Gas Savings | Bytecode Size | Limit Margin |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| `multiplier2` | 1 | 1,595 units | **661.38 units** (~0.000066 APT) | **58.6%** | 4.58 KB | 7.0% of 64 KB limit |
| `poly4` | 4 | 1,643 units | **708.68 units** (~0.000071 APT) | **56.9%** | 4.77 KB | 7.3% of 64 KB limit |

- **Security Suite:** 14/14 automated Move unit tests passing, verifying valid proofs, bit-flipped proofs, perturbed public inputs, malformed point lengths, and non-residue quadratic off-curve point attacks ($x=4$ on BN254).

---

## 4. Value Proposition to the Aptos Ecosystem

1. **Frictionless Onboarding for ZK Devs:** Thousands of existing Circom circuits can deploy to Aptos in seconds using one CLI command (`milo generate`).
2. **Sub-Cent On-Chain Verification:** At ~660 gas units (~0.000066 APT / \$0.00066 USD), Aptos becomes one of the cheapest and fastest chains in Web3 for ZK proof verification.
3. **Foundation for Next-Gen Proving Systems:** Milo's architecture lays the groundwork for compiling **Noir (Barretenberg UltraHonk)** verifiers directly into Move, utilizing native Keccak-256 and prover inversion hints (demonstrating an **116x gas reduction** on field inversions).

---

## 5. Roadmap, Milestones & Requested Budget

**Total Grant Request:** \$35,000 USD (Paid in APT / USDC upon milestone delivery)

### Milestone 1: Productionization of Circom/Groth16 Toolkit & NPM Package (Month 1) — \$12,000
- **Deliverables:**
  - Package Milo as an easy-to-install CLI binary (`cargo install milo-cli` and `npx @milo-zk/cli`).
  - Provide a TypeScript / Aptos TS SDK wrapper (`@milo-zk/sdk`) to generate proofs and submit on-chain transactions programmatically from client frontends.
  - Comprehensive documentation, video walkthrough, and template starter repo for Aptos ZK dApps.
- **Success Metric:** Published npm/cargo packages with CI testing and a 1-command `npx milo-zk generate` flow tested on Aptos Testnet.

### Milestone 2: On-Chain Dynamic Verifier Registry & Gas Optimization (Month 2) — \$10,000
- **Deliverables:**
  - Create a universal on-chain Groth16 Verifier Module on Aptos where projects can register verification keys as resources without deploying separate contract bytecodes per circuit.
  - Implement dynamic multi-scalar multiplication (MSM) chunking for large public input circuits (>100 inputs).
  - Integration with Movement and Aptos testnet explorer examples.
- **Success Metric:** Deployed and verified on Aptos Testnet with interactive frontend demo.

### Milestone 3: Noir / UltraHonk Proof-to-Move Prototype (Month 3) — \$13,000
- **Deliverables:**
  - Transpose Barretenberg’s 31 subrelations into modular Move libraries.
  - Automated transcript generator matching Noir EVM Keccak-256 challenge generation.
  - Shplemini batch inversion hint verification and 2-pair KZG pairing verifier in Move.
  - End-to-end demo: Noir circuit compile → witness solve → proof generate → verify on Aptos Move.
- **Success Metric:** Working Noir proof verified in an Aptos Move smart contract.

---

## 6. Team & Background

- **Kimani (`@Kim8584`)**: Core Developer & ZK Researcher.
  - Built the initial Milo Groth16 compiler, Arkworks BN254 pipeline, and Aptos Move verifier architecture.
  - Deep experience with Move language, cryptography primitives, and low-level gas schedules.

---

## 7. Short-Form Responses for Portal Submission

> **Project One-Liner (100 characters max):**  
> Milo: Compiler turning Circom & Noir ZK proofs into gas-optimized Aptos Move verifiers.

> **Why Aptos?**  
> Aptos natively supports BN254 pairings and multi-scalar multiplication in compiled Rust (`aptos_std::crypto_algebra`). Milo leverages this native capability to deliver sub-cent (~$0.00066), 4.6 KB verifiers that are >58% cheaper than naive implementations.

> **Current Traction & Code:**  
> GitHub repo: [https://github.com/Kim8584/milo](https://github.com/Kim8584/milo) (Rust CLI, sample Circom circuits, passing 14/14 Move test suite, automated CI pipeline).
