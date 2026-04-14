# TOTAL Protocol – Sentinel Lite

**The world's first hardware-verified data integrity standard, based on physical invariants and cross-chain atomic swaps without bridges.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Docker Pulls](https://img.shields.io/docker/pulls/total-protocol/verifier-node)](https://hub.docker.com/r/total-protocol/verifier-node)
[![Sepolia Contract](https://img.shields.io/badge/Sepolia-TUR-blue)](https://sepolia.etherscan.io/address/0x6b68b0e65f785da087d25184e4df96f7979569cb)

---

## 🚀 What is TOTAL Protocol?

TOTAL Protocol is a **hardware-native verification layer** for blockchains and data systems.  
It does **not use tokens, staking, or economic incentives**. Instead, it relies on:

- **Physical Unclonable Functions (PUF)** – each FPGA chip has a unique, unextractable fingerprint.
- **Geometric Invariant** – \( \text{Tr}(M^3) \bmod q \) in the BN254 field, computed by a systolic array.
- **Energy Activation Threshold (EAP)** – fixed 10,000‑cycle minimum, preventing software emulation.
- **Committee of 7 independent Sentinel Nodes** (rotated every 256 blocks, quorum 5/7) attesting invariants.
- **TOTAL Universal Registry (TUR)** – an immutable smart contract that stores device identities and attestations.

No tokens. No staking. No trusted third parties. Only **mathematics and silicon**.

---

## ✨ Why TOTAL is absolutely unique (and better than anything else)

| Feature | Traditional Bridges / Oracles | TOTAL Protocol |
|---------|------------------------------|----------------|
| **Trust model** | Trust in multi‑sig operators or token holders | Trust in physical silicon + math |
| **Security basis** | Economic incentives (can fail if profit > stake) | Physical unclonability + energy barrier |
| **Token required?** | Almost always yes | **No** – pure infrastructure |
| **Cross‑chain swaps** | Wrapped tokens (WBTC) or vulnerable bridges | **Native atomic swaps** via invariant attestation |
| **Validator punishment** | Slashing tokens (can be circumvented) | **Permanent PUF ban** – chip dies forever |
| **Emulation resistance** | None (anyone can run a validator) | EAP + TDM + thermal profile – impossible to fake |
| **Speed** | Minutes to hours | **Microseconds** (FPGA systolic array) |
| **Open source?** | Often full code | Lite version open, **armored bitstream** closed (commercial license) |

### 🔬 What makes TOTAL invincible?

1. **No financial attack surface** – there are no tokens to manipulate, no liquidity to drain, no staking to bribe.
2. **Physical identity** – each FPGA has a PUF fingerprint. If a node equivocates (signs two different invariants for the same data), its PUF is blacklisted **forever**. You cannot re‑register the same silicon.
3. **Mathematical guarantee** – the invariant \( \text{Tr}(M^3) \) has a proven avalanche effect and a collision probability < \(10^{-77}\). Changing one bit of input flips ~128 bits of output.
4. **Energy barrier** – the EAP (10,000 cycles) makes software emulation **orders of magnitude slower** than real FPGA, and it cannot reproduce the thermal profile required for attestation.
5. **Cross‑chain without bridges** – TOTAL does not move assets; it **synchronizes realities** by attesting that a transaction occurred on Bitcoin (via SPV + invariant of the block header). The Ethereum smart contract then unlocks funds atomically. No wrapped tokens, no bridge hacks.

---

## 📦 What's inside this repository (Sentinel Lite)

- **Public RTL (Verilog)** – obfuscated, functional but **slow** (sequential multiplier, no EAP, no PUF). Suitable for testing and integration, but **not** production‑grade.
- **FastAPI server** – REST interface for requesting data verification and cross‑chain attestations.
- **Smart contracts (Solidity)** – TOTAL Universal Registry (TUR) on Sepolia testnet.
- **Docker image** – ready‑to‑run node in simulator mode (no FPGA required for testing).

> **Note:** The high‑performance, armored bitstream (systolic array, EAP, Thermal Guard, PUF integration) is distributed **separately** under a commercial license. Contact `core@totalprotocol.org` for production deployments.

---

## 🧠 How it works (simplified)

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Any data  │────▶│  Sentinel Node   │────▶│  Invariant      │
│ (file, tx,  │     │  (FPGA or sim)   │     │  Tr(M³) mod q   │
│  block)     │     └──────────────────┘     └─────────────────┘
└─────────────┘                                       │
                                                      ▼
┌─────────────────────────────────────────────────────────────┐
│  TOTAL Universal Registry (TUR) – smart contract            │
│  • Stores device PUF fingerprints                           │
│  • Collects attestations from committee (5 of 7 nodes)     │
│  • Provides immutable proof for cross‑chain swaps          │
└─────────────────────────────────────────────────────────────┘
```

For **cross‑chain swaps (BTC ↔ ETH)** :

1. User locks BTC in an HTLC script.
2. Sentinel Committee computes invariant of the Bitcoin block header containing that transaction.
3. Attestation is published to TUR.
4. Ethereum smart contract releases ETH atomically.

No bridge, no wrapped tokens, no trusted third party.

---

## 🚀 Quick start (simulator mode)

```bash
docker pull total-protocol/verifier-node:v11.0-lite
docker run -d -p 8000:8000 \
  -e BACKEND_MODE=SIMULATOR \
  -e DEVICE_ID=0x0000000000000000000000000000000000000000 \
  total-protocol/verifier-node:v11.0-lite
```

Request verification:

```bash
curl -X POST http://localhost:8000/verify \
  -H "Content-Type: application/json" \
  -d '{"data_hash": "0x5f9c4a5c2e4b8f1d3e9a7b6c0d2f4e8a1c3b5d7f9e2a4c6b8d0f1e3a5c7b9d2f4"}'
```

Response:

```json
{
  "invariant": "0x12a4f3e5c7b8d9a0f1e2d3c4b5a6f7e8d9c0b1a2f3e4d5c6b7a8f9e0d1c2b3a4",
  "deviceId": "0x0000000000000000000000000000000000000000"
}
```

---

## 🔗 TOTAL Universal Registry (Sepolia)

**Address:** `0x6b68b0e65f785da087d25184e4df96f7979569cb`

Key functions:
- `registerDevice(bytes32 pufKey)` – register a hardware node (requires armored bitstream)
- `requestAttestation(bytes32 txid, bytes calldata btcHeader, bytes calldata merkleProof)` – request cross‑chain attestation
- `submitAttestation(uint256 requestId, uint256 invariant, bytes[] calldata signatures)` – committee submits attestation
- `getAttestation(bytes32 txid)` – retrieve stored attestation

---

## 🧪 Testnet cross‑chain swaps (BTC testnet ↔ Sepolia)

We have successfully executed the first **geometric atomic swap** – a trustless exchange of tBTC for Sepolia ETH using TOTAL as the hardware referee.  
Full guide: [docs.totalprotocol.org/swap-testnet](https://docs.totalprotocol.org/swap-testnet)

---

## 🛡️ Security & Anti‑tampering (armored version only)

The production bitstream includes:
- **Systolic array 16×16** – fully pipelined, 36 µs per invariant.
- **Energy Activation Threshold (EAP)** – 10,000 cycles, prevents software emulation.
- **Thermal Guard** – monitors die temperature and voltage; deviation >1.5% aborts computation.
- **PUF integration** – device ID derived from silicon randomness, impossible to clone.
- **Bitstream encryption (AES‑256)** – even if flash is dumped, the logic remains secret.
- **Bus integrity monitor** – JTAG / scan attempts trigger **Zombie Mode** (starts emitting fake invariants).

---

## 📄 License

- **Open components** (API, smart contracts, documentation): MIT.
- **RTL and armored bitstream**: Commercial license. Contact `core@totalprotocol.org`.

---

## 🤝 Join the network

Organizations can run Sentinel Nodes (require FPGA) and become part of the rotating committee.  
**Benefits:**  
- Be a trust anchor for cross‑chain swaps and data verification.
- No financial risk (no staking).
- Protect your own assets by attesting truth.

Contact us to obtain the armored bitstream and registration instructions.

---

## 📚 Documentation

- [Whitepaper v.11.0 (Engineering Edition)](https://docs.totalprotocol.org/whitepaper-v11)
- [API Reference](https://docs.totalprotocol.org/api)
- [TUR Contract on Sepolia](https://sepolia.etherscan.io/address/0x6b68b0e65f785da087d25184e4df96f7979569cb)

---

**TOTAL Protocol – truth backed by physics, not by trust.**  
