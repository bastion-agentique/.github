<p align="center">
  <a href="https://github.com/bastion-agentique">
    <img alt="Bastion" src="https://avatars.githubusercontent.com/u/282698352?s=200" width="100">
  </a>
</p>
<p align="center">
  <strong>Bastion Agentique</strong><br>
  AI Agent Firewall · Security Middleware for Autonomous Agents
</p>
<p align="center">
  <a href="https://bastion-agentique.fly.dev"><img src="https://img.shields.io/badge/deployed-bastion--agentique.fly.dev-000?style=flat" alt="Deployed"></a>
  <a href="https://github.com/bastion-agentique/bastion/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-000?style=flat" alt="License"></a>
  <img src="https://img.shields.io/badge/Solana-000?style=flat&logo=solana" alt="Solana">
  <img src="https://img.shields.io/badge/EVM-000?style=flat&logo=ethereum" alt="EVM">
  <img src="https://img.shields.io/badge/Rust-000?style=flat&logo=rust" alt="Rust">
  <img src="https://img.shields.io/badge/TypeScript-000?style=flat&logo=typescript" alt="TypeScript">
  <a href="https://github.com/daemon-blockint-technologies"><img src="https://img.shields.io/badge/built_on-Daemon_Blockint_Tech-000?style=flat" alt="Daemon Blockint Tech"></a>
</p>

---

## What Bastion Does

AI agents control wallets. That is terrifying. Bastion is the deterministic barrier between agent logic and the chain. Every transaction gets simulated, verified against policy, and permanently audited on Solana before a single lamport moves.

| Threat | Bastion's Response |
|---|---|
| Prompt injection tricks agent into draining wallet | Simulation predicts balance change and blocks it |
| Agent tries calling an unknown program | Program whitelist rejects it |
| Gas budget blows through your SOL | Rate limits and SOL caps enforced per-agent |
| No idea what your agent did yesterday | On-chain audit record on Solana Explorer |
| Agent uses malicious API endpoint | Web2 proxy firewall inspects URL and payload |

## Built On Daemon Blockint Technologies

Bastion's **GrondOSINT Oracle** is the risk scoring engine that powers address and API endpoint reputation. It is built on **[Daemon Blockint Technologies](https://github.com/daemon-blockint-technologies)**. Daemon Protocol provides the investigation graph, sanctions screening, and case management infrastructure that Bastion uses to score every transaction and API call before it reaches the chain.

| Daemon Component | Bastion Integration |
|---|---|
| Investigation Graph (Neo4j) | Correlates wallet addresses with known threat actors |
| Sanctions Screening Engine | Checks every transaction destination against OFAC/UN/EU lists |
| Case Management | Every flagged transaction becomes a Daemon case with full audit trail |
| Ontology Service | Maps agent identities, policies, and delegation hierarchies as graph entities |

## Repositories

<p align="center">
  <a href="https://github.com/bastion-agentique/bastion">
    <img src="https://img.shields.io/badge/bastion-Active-10B981?style=for-the-badge" alt="bastion">
  </a>
  &nbsp;
  <a href="https://github.com/bastion-agentique/bastion-og">
    <img src="https://img.shields.io/badge/bastion--og-Legacy-6B7280?style=for-the-badge" alt="bastion-og">
  </a>
</p>

### [bastion](https://github.com/bastion-agentique/bastion) — The Core Firewall

The monorepo. Rust sidecar (Axum), Solana Anchor audit program, EVM Foundry contracts, React dashboard, TypeScript SDK, MCP server with 15 security tools, Web2 API proxy firewall, SIEM correlation engine, and x402 payment gateway. Deployed at `bastion-agentique.fly.dev`. **This is the one you want.**

### [bastion-og](https://github.com/bastion-agentique/bastion-og)

Original Solidity contracts. Legacy reference implementation. Superseded by the monorepo.

### [bastion-evm](https://github.com/bastion-agentique/bastion-evm) (archived)

EVM-specific contracts extracted during the monorepo consolidation.

### [midnight-bastion](https://github.com/bastion-agentique/midnight-bastion) (archived)

ZK-privacy security middleware for AI agents on Midnight Network. Experimental prototype.

## Architecture

```
Agent (LLM) ──tx────▶ Bastion Sidecar (Rust/Axum)
                           │
                    ┌──────┼──────┐
                    ▼      ▼      ▼
              Simulation  Policy  Audit
              (Helius API │ Celo)  (Anchor Program)
                    │      │      │
                    ▼      ▼      ▼
              Decision: ALLOW / BLOCK / FLAG
                           │
                    ┌──────┼──────┐
                    ▼      ▼      ▼
              On-Chain   Dashboard  MCP Server
              (Solana)   (React)    (15 tools)
```

## Running

```bash
git clone https://github.com/bastion-agentique/bastion
cd bastion
cargo run --bin bastion-sidecar
# Sidecar on :3000, Dashboard on :5173, MCP on :3001
```

## Status

**Alpha.** Actively developed for the Solana Frontier Hackathon (Infrastructure track). On-chain audit program deployed on Solana devnet. Not production-hardened yet. Contributions welcome.

---

<p align="center">
  <sub>Built on <a href="https://github.com/daemon-blockint-technologies">Daemon Blockint Technologies</a> · Singapore · <a href="https://bastion-agentique.fly.dev">bastion-agentique.fly.dev</a></sub>
</p>
