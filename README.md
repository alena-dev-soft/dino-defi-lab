# 🦖 DINO DeFi Lab

> A standalone, full-stack DeFi learning product — built in public as part of **"A .NET Dinosaur in Web3"** challenge series.

[![Status](https://img.shields.io/badge/status-in%20progress-yellow)]()
[![Network](https://img.shields.io/badge/network-testnet%20only-blue)]()

## What this is

DINO is a playful utility token powering a recurring set of Web3 learning experiments: a faucet, staking, an AMM, and (eventually) a small dashboard to interact with all of it.

This is **not** an investment, not a presale, not a real economy. DINO has no value outside this testnet sandbox — it exists purely as a consistent asset to build, break, and learn DeFi mechanics on.

Built by a Senior .NET/Azure backend developer learning Web3 in public, bringing enterprise backend instincts (architecture, integration, idempotency, testing discipline) into Solidity.

## Tech stack

- **Hardhat 3** (TypeScript, Node Test Runner, Viem) — deploy scripts, integration tasks, local dev
- **Foundry** — fast unit/fuzz tests at the contract level
- **Solidity** ^0.8.x
- **Next.js + wagmi + viem + RainbowKit** — frontend dashboard *(coming later in the sprint)*

## Project structure

> Structure grows day by day as the sprint progresses — this section will be updated, not pre-planned.
dino-defi-lab/
├── contracts/        # Solidity contracts
├── test/             # Node Test Runner integration tests (Hardhat)
├── ignition/         # Hardhat Ignition deploy modules
└── hardhat.config.ts

## Sprint progress

Part of a 5-day sprint: *From Solidity Contracts to a DeFi Product*.

- [x] Day 1 — Repo setup, DINO token, faucet
- [ ] Day 2 — Faucet → token → staking flow
- [ ] Day 3 — DINO/MockUSDC liquidity pool (AMM)
- [ ] Day 4 — Next.js dashboard, part 1
- [ ] Day 5 — Dashboard part 2, public testnet demo

## Getting started

```bash
npm install
npx hardhat test
```

*(Deployment instructions will be added once contracts are in place.)*

## Disclaimer

Testnet only. DINO is a learning artifact, not a financial product. Don't send it real money, it won't appreciate it.

## License

MIT