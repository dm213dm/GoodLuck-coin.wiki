Whitepaper: Proof‑of‑Fortune (PoF) in the GoodLuckCoin (GLC) Network
Author: Dmitry Andreevich Moryganov
Version: 1.3
Publication Date: December 22, 2025

1. Introduction
GoodLuckCoin (GLC) is a decentralized blockchain network implementing an innovative consensus mechanism called Proof‑of‑Fortune (PoF). PoF combines cryptographic reliability, economic efficiency, and ease of participation for users.

Key idea:

Blocks are formed based on VRF proofs (Verifiable Random Function), ensuring randomness and non‑repudiability of results.

All data is stored in TON Storage, ensuring transparency and auditability.

Participation requires minimal interaction from the user.

2. Goals and Objectives
Main goals:

Ensure fair and unpredictable selection of the block validator.

Minimize participants’ costs (no deposit locking).

Guarantee full automation of the block formation process.

Prevent spam and attacks via an economic model (balance checks).

Objectives:

Implement a VRF mechanism for generating random values.

Integrate TON Storage as a reliable block repository.

Develop a smart contract for automatic verification and block assembly.

3. System Architecture
3.1. Core Components
Participant’s Wallet

Supports VRF proof generation.

Sends transactions to the GLC network.

GLC Smart Contract

Validates participants’ balances.

Verifies VRF packets.

Forms and signs blocks.

TON Storage

Stores the GLC blockchain.

Provides access to seed and block history.

TON Storage API

Allows participants to retrieve the latest blocks and seed.

4. Proof‑of‑Fortune (PoF) Mechanism
4.1. Step 1: Submitting Participation Request
The participant sends a transaction containing:

public_key (for verification);

balance confirmation (≥ 10 GLC);

room_id (event identifier).

Outcome:

The transaction is recorded in a block.

The participant receives the status “awaiting VRF”.

4.2. Step 2: Retrieving seed
The participant requests the latest block via getLastBlockFromStorage() and extracts seed.
Integrity check: compares prev_block_hash with the previous block.

4.3. Step 3: Local VRF Calculation
On the participant’s device:

vrf_output = VRF(seed, private_key) (32‑byte hash).

proof = VRF_Proof(seed, private_key) (signature and algorithm parameters).

Guarantees:

The private key never leaves the device.

VRF prevents result tampering.

4.4. Step 4: Sending VRF Packet
JSON format:

json
{
  "participant_id": "user123",
  "room_id": "lottery-2025",
  "vrf_output": "0xa1b2c3...",
  "proof": "0xd4e5f6...",
  "timestamp": 1735678901
}
The packet is sent via the smart contract’s submitVRF() method.

4.5. Step 5: Smart Contract Verification
The smart contract performs:

Re‑check of balance (≥ 10 GLC).

Verification of proof using public_key.

Recalculation of vrf_output to confirm consistency.

Outcome:

Valid applications are added to participants_list.

Invalid applications are discarded.

4.6. Step 6: Block Formation
Trigger conditions:

All valid VRF packets are collected or timeout expires (60 seconds).

Steps:

Final balance check for participants.

Validator selection (minimum vrf_output).

Block assembly with fields:

block_hash (SHA‑256 of content);

winners (sorted by vrf_output);

merkle_root (Merkle root for participants_list);

glc_reward (validator reward, e.g., 10 GLC).

4.7. Step 7: Saving Block to TON Storage
The block is signed by the smart contract.

Saved to TON Storage as a new chain element.

prev_block_hash and seed are updated for the next round.

5. Key Guarantees
5.1. Automation
All stages (from balance check to block saving) are executed by the smart contract without human intervention.

5.2. Transparency
Data (VRF packets, blocks) is available in TON Storage for public audit.

5.3. Security
VRF prevents vrf_output tampering.

Hash links (prev_block_hash) protect history integrity.

Seed is retrieved from secure storage (TON Storage).

5.4. Economic Sustainability
Double balance check (at application and before block formation) prevents spam.

Validator reward (10 GLC) incentivizes participation.

6. Advantages of PoF
Minimal participant requirements:

Wallet supporting VRF.

10 GLC balance.

2 transactions (application + VRF packet).

Fairness and randomness:

VRF guarantees unpredictable validator selection.

Decentralization:

Data is stored in TON Storage, accessible to everyone.

Economic efficiency:

No deposit locking.

Low transaction fees.

7. Technical Specifications
7.1. Data Formats
VRF Packet (JSON): see Section 4.4.

Block (JSON):

json
{
  "block_hash": "0xabc123...",
  "winners": ["user123"],
  "merkle_root": "0xl3m4n5...",
  "glc_reward": 50
}
7.2. Algorithms
VRF: Ed25519‑based VRF.

Hashing: SHA‑256.

Merkle Tree: Standard implementation for participant lists.

7.3. Time Parameters
VRF packet collection timeout: 60 seconds.

Block interval: depends on packet collection speed.

8. Conclusion
The Proof‑of‑Fortune (PoF) mechanism in GoodLuckCoin:

Ensures fairness through cryptography (VRF) and decentralization (TON Storage).

Automates all block formation processes.

Minimizes user effort (2 transactions).

To participate, you need:

A wallet supporting VRF.

10 GLC in balance.

Everything else is handled by the network.

9. Contacts
Author: Dmitry Andreevich Moryganov

Email: Dm213@bk.ru

Official GLC Website: goodluckcoin.ru/

Repository: github.com/dm213dm/Go…

© 2025 GoodLuckCoin. All rights reserved.

