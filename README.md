<div align="center">

<img src="assets/NZT-DUBAI.jpg" alt="NZT — Dubai-inspired digital asset emblem" width="800" />


# NZT

**Digital asset initiative · CRYPTO IMPERIAL Ecosystem 💎**

[![Network](https://img.shields.io/badge/Network-Polygon%20PoS-8247E5)](https://polygonscan.com/token/0xFbD410Eb877ABd33eB637f93346351a178100AC3)
![Status](https://img.shields.io/badge/Status-Verification%20pending-0A8CBA)
![Security](https://img.shields.io/badge/Security-Zero%20Trust%20design-123D68)

**Identity • Transparency • Security • Verifiability**

</div>

---

## Overview

NZT is a cryptocurrency project within the CRYPTO IMPERIAL Ecosystem. This repository is the public project reference for token identity, documentation, risk disclosures and read-only verification tooling. It is not a custody service, exchange, investment offer or a claim of production-grade security.

## Token identity

| Field | Value |
|---|---|
| Project / symbol | NZT |
| Declared network | Polygon PoS (chain ID 137; verification pending) |
| Owner-provided contract | `0xFbD410Eb877ABd33eB637f93346351a178100AC3` |
| Explorer | [PolygonScan token page](https://polygonscan.com/token/0xFbD410Eb877ABd33eB637f93346351a178100AC3) |
| On-chain verification | Pending independent RPC evidence |
| Supply, decimals, minting and admin permissions | Not yet independently verified |

Always verify both chain ID and the full contract address before interacting. No new token has been deployed by this repository.

## Repository guide

- [Token identity manifest](token.json)
- [Architecture and ecosystem boundary](docs/ARCHITECTURE.md)
- [Tokenomics and evidence requirements](docs/TOKENOMICS.md)
- [Security policy](SECURITY.md)
- [Risk disclosures](docs/RISK.md)
- [Brand assets](assets/README.md)
- [Read-only verification guide](docs/VERIFICATION.md)
- [Verification evidence — original 8/8 plus strengthened 19/19 offline tests](docs/EVIDENCE.md)
- [Enterprise assurance profile and release gates](docs/ENTERPRISE_ASSURANCE.md)
- [Manual offline assurance workflow](.github/workflows/manual-offline-assurance.yml)

Run the offline verification tests with `python -m unittest discover -s tests -v`.

## Engineering assurance

**Evidence-driven security baseline (20 November 2026):** the read-only NZT verification tool pins the declared Polygon chain and contract, rejects unsafe or malformed RPC results, records a bytecode fingerprint and can demand matching observations from two independent RPC providers. These controls were re-tested with **20/20 passing synthetic/offline tests**, including the unchanged original NZT banner.

A manual-only GitHub Actions workflow is available; no CI run or live two-provider check is claimed here. The deployed contract, ownership privileges, supply, source verification, exchange status and independent security audit **remain unverified**.

[Read the control matrix and blocking release gates](docs/ENTERPRISE_ASSURANCE.md) · [Reproduce the offline tests](docs/VERIFICATION.md) · [Inspect actual test evidence](docs/EVIDENCE.md)

## Governance

NZT belongs to the CRYPTO IMPERIAL Ecosystem boundary. It does not grant authority over IMPERIAL Core, its agents, private infrastructure or internal governance. Future integrations are subject to Zero Trust, explicit approval, audit evidence and separate security review.

## Status and transparency

Public documentation baseline; contract verification, source-code review, supply reconciliation and independent security audit are outstanding. No exchange listing, liquidity, price, market capitalization, official Dubai affiliation or guaranteed return is asserted.

---

<div align="center">

**CRYPTO IMPERIAL Ecosystem**

Founder · Owner · CEO — Alexander Romaskevich

[Founder profile](https://github.com/oromaskevic23-cmd)

</div>

## Official IMPERIAL Core links

[Official IMPERIAL Core website](https://oromaskevic23-cmd.github.io/oromaskevic23-cmd/imperial-core-preview/) · [Founder on GitHub](https://github.com/oromaskevic23-cmd) · [IMPERIAL Core on Hugging Face](https://huggingface.co/IMPERIAL-Core)
