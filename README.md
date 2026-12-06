# StacksBit

**Trust Infrastructure for African Commerce**

*One Escrow. Multiple Blockchains. Safe Transactions for Africa.*

StacksBit is open-source, non-custodial trust infrastructure designed to help African merchants and buyers transact safely using blockchain-based escrow, transparent settlement, risk assessment, and dispute resolution.

> **Status: pre-launch.** Testnet pilots only. Not audited. Not approved for real customer funds.

> **v2 draft:** an improved escrow contract (fee isolation, merchant-set price, delivery deadline and refunds, stablecoin payments) is on the `v2-draft` branch. It is not deployed and not audited.

---

## The Problem

```mermaid
graph TD
    A["African Merchant"] -->|"Will the buyer pay?"| B["Bilateral Trust Problem"]
    C["African Buyer"] -->|"Will I get what I paid for?"| B
    B -->|"Result: transaction doesn't happen"| D["Lost commerce"]
```

- Merchants ask: *How do I know the buyer will actually pay after I send goods?*
- Buyers ask: *How do I know I'll actually receive what I paid for?*

Without trust infrastructure, these transactions don't happen.

## The Solution

```mermaid
graph LR
    A["Buyer pays"] --> B["Smart contract escrow<br/>Funds locked until conditions are met"]
    B --> C["Merchant delivers"]
    C --> D["Buyer confirms"]
    D --> E["Funds released automatically"]
    style B fill:#4CAF50,stroke:#2E7D32,color:#fff
```

StacksBit uses blockchain escrow to solve both risks at once:

- Funds locked in auditable smart contracts
- No company wallet touches merchant money
- Both parties have recourse if a dispute occurs
- Settlement is automatic and final
- On-chain reputation discourages repeat bad actors

## How a Payment Works (v1, deployed)

```mermaid
flowchart LR
    A[Merchant registers] --> B[Merchant creates payment]
    B --> C[Buyer pays BOT into escrow]
    C --> D[Funds locked in contract]
    D --> E{Outcome}
    E -->|Buyer confirms delivery| F[Merchant paid, 2.5% fee kept]
    E -->|Dispute raised| G[Owner resolves: refund or pay merchant]
```

## Architecture: One Protocol, Multiple Blockchains

```mermaid
graph TD
    A["StacksBit Trust Protocol"]
    A -->|"Same escrow engine"| B["Merchant registration<br/>Payment lifecycle<br/>Dispute resolution"]
    A -->|"Deployed on"| C["Stacks (testnet, redeployment needed)"]
    A -->|"Deployed on"| D["BOT Chain mainnet"]
    A -->|"Deployed on"| E["Flare Coston2"]
    C -->|"Planned: USSD and SMS"| F["Nigerian merchants<br/>offline-first"]
    D -->|"MetaMask"| G["African merchants<br/>across the continent"]
    E -->|"Research"| H["Testing and validation"]
    style A fill:#2196F3,stroke:#1565C0,color:#fff
    style G fill:#4CAF50,stroke:#2E7D32,color:#fff
    style F fill:#FF9800,stroke:#E65100,color:#fff
```

**Key principle:** same trust protocol, different reach strategies.

- **Stacks path:** suited to offline Nigerian merchants (USSD, SMS and agent confirmation are planned, not built)
- **BOT Chain path:** reach across Africa through MetaMask, developer APIs and the EVM ecosystem
- **Flare path:** reference implementation and multichain research

## Current Development Status

**BOT Chain mainnet: escrow MVP (Phase 3)**

```mermaid
graph LR
    A["Merchant registration"] -->|"Create"| B["Payment"]
    B -->|"Fund"| C["Escrow"]
    C -->|"Deliver"| D["Confirmation"]
    D -->|"Settle"| E["Released"]
    C -->|"Refund path"| F["Refund"]
    C -->|"Dispute path"| G["Resolution"]
    style C fill:#FF5722,color:#fff
    style E fill:#4CAF50,color:#fff
```

- ✅ Smart contract (v1) deployed and verified on BOT Chain mainnet
- ✅ Wallet integration working (MetaMask)
- ✅ End-to-end escrow flow tested on BOT Chain testnet with test tokens
- ✅ 80 automated tests passing on the `v2-draft` branch
- 🟡 Known issue in v1 (see below), fixed in v2
- 🔴 Not approved for real customer funds
- ⏳ No security audit completed yet

## Deployment Status

| Environment | Chain ID | Contract | Status | Purpose |
|---|---|---|---|---|
| BOT Chain mainnet | 677 | `0x7D4d65AA41dA0e321ad52e46E9120F07D55B5284` | ✅ Deployed and verified / 🔴 Not approved for real funds | Primary EVM deployment (v1) |
| BOT Chain testnet | 968 | `0xd0D794E8ea1B7048a1E0F9afddB188a309EA6F66` | ✅ Testing (test tokens only) | Merchant pilots and integration testing |
| Flare Coston2 | 114 | — | ✅ Historical | Reference deployment |
| Stacks testnet | — | — | 🔁 Redeployment needed | Original Clarity implementation (removed by a testnet reset) |

Explorers: [scan.botchain.ai](https://scan.botchain.ai) (mainnet) and [scan.bohr.life](https://scan.bohr.life) (testnet).

## ⚠️ Security Notice

**Deployment is not the same as production readiness.**

StacksBit is deployed on BOT Chain mainnet but is **not approved for real customer funds**. The v1 contract has a known issue: the owner's `withdrawFees()` function sends the contract's entire balance, not only the platform fees, so escrowed buyer funds could be withdrawn by the owner. No real customer funds have been used with v1. v2 fixes this. Details are on page 9 of the pitch deck, `docs/StacksBit-Pitch-Deck.pdf`.

The contract will not accept intentional customer deposits until:

1. Security review is completed
2. Audit findings are remediated
3. Retest passes
4. Production approval is granted

To report a security issue, email rogersterkaa@gmail.com privately. Please do not open a public issue for a vulnerability.

## Development Roadmap

```mermaid
timeline
    title StacksBit Development Phases
    section Complete
        Phase 1 : Bitcoin and Stacks foundation
        Phase 2 : Multichain and EVM expansion
    section Current
        Phase 3 : BOT Chain escrow MVP
                : Complete lifecycle testing
                : Stabilise mainnet contract
                : Expand unit tests
    section Planned
        Phase 4 : Trust and risk layer
                : Merchant reputation
                : Risk assessment
                : Fraud detection
        Phase 5 : Security and audit
                : Pre-audit remediation
                : Formal security review
                : Remediation and retest
        Phase 6 : Merchant pilot
                : Controlled real transactions
                : Nigerian merchant testing
                : Feedback and iteration
        Phase 7 : Multichain expansion
                : Additional EVM networks
                : Cross-chain infrastructure
        Phase 8 : Developer infrastructure
                : REST API
                : JavaScript SDK
                : Webhooks and integrations
```

## Stacks Implementation: Nigeria-First Path

```mermaid
graph TD
    A["StacksBit on Stacks"]
    A -->|"Planned"| B1["USSD confirmation"]
    A -->|"Planned"| B2["SMS confirmation"]
    A -->|"Planned"| B3["Agent confirmation"]
    A -->|"Planned"| B4["No smartphone required"]
    A -->|"Reach"| C["Nigerian merchants,<br/>especially offline and rural"]
    A -->|"Planned settlement"| D1["Bitcoin"]
    A -->|"Planned settlement"| D2["Naira"]
    A -->|"Status"| E["Testnet contracts need redeployment"]
    style A fill:#FF9800,stroke:#E65100,color:#fff
    style E fill:#FFC107,stroke:#F57F17,color:#000
```

**Target:** Nigerian merchants with intermittent internet who need offline confirmation.

## BOT Chain Implementation: Africa-Scale Path

```mermaid
graph TD
    A["StacksBit on BOT Chain"]
    A -->|"Available"| B1["MetaMask connection"]
    A -->|"Available"| B2["Mobile browser access"]
    A -->|"Available"| B3["EVM compatible"]
    A -->|"Planned"| B4["Fast settlement for everyday commerce"]
    A -->|"Reach"| C["African merchants<br/>across the continent"]
    A -->|"Ecosystem"| D1["Gas rebates (application pending)"]
    A -->|"Ecosystem"| D2["Grant program (application pending)"]
    A -->|"Status"| E["Audit pending, not yet production"]
    style A fill:#4CAF50,stroke:#2E7D32,color:#fff
    style E fill:#FFC107,stroke:#F57F17,color:#000
```

**Target:** African merchants with internet access across the continent.

## Why Multichain?

```mermaid
graph LR
    A["One trust protocol"]
    A -->|"Stacks: offline-first"| B["Nigerian merchants<br/>intermittent internet"]
    A -->|"BOT Chain: scalable"| C["Africa-wide merchants<br/>internet-connected"]
    A -->|"Flare: research"| D["Proof-of-concept<br/>testing"]
    style A fill:#2196F3,stroke:#1565C0,color:#fff
```

We deploy strategically to reach different African markets at different blockchain adoption levels. We are not deploying to a list of chains for its own sake.

## Repository Structure

```
stacksbit-flare/
├── contracts/
│   ├── StacksBitEscrow.sol           # v1, deployed on BOT Chain (on main)
│   ├── StacksBitEscrowV2.sol         # v2 draft (on v2-draft branch)
│   └── mocks/TestTokens.sol          # test-only tokens (v2-draft)
├── docs/
│   ├── StacksBit-Pitch-Deck.pdf
│   └── PILOT_EVIDENCE.md
├── test/
│   ├── StacksBitEscrowV2.test.ts     # v2-draft
│   └── StacksBitEscrowV2Tokens.test.ts  # v2-draft
├── hardhat.config.ts
└── README.md
```

## Development

### Prerequisites
- Node.js 18 or newer
- npm
- Hardhat

### Install and compile
```bash
git clone https://github.com/rogersterkaa/stacksbit-flare.git
cd stacksbit-flare
git checkout v2-draft
npm install
npx hardhat compile
```

### Test
```bash
npx hardhat test
```

Expected result on `v2-draft`: **80 passing**.

## Frontend

- **Live demo (testnet):** https://stacksbit-react.vercel.app. On mobile, open it in MetaMask's built-in browser.
- **Source:** https://github.com/rogersterkaa/stacksbit-react

The frontend supports:
- EVM wallet integration (MetaMask)
- BOT Chain interaction
- Buyer and merchant workflows
- Stacks wallet integration (Leather, Xverse), for the earlier Stacks version

## Security and Audit

- **Audit status:** no audit has been completed.
- **Auditor:** none engaged yet. An audit of v2 is planned once the design is final.
- **Current work:** pre-audit remediation, with v2 as the fix for the known v1 issue.
- **Formal audit:** timing depends on funding.

Principle: **security is a prerequisite for real customer funds.**

## Support This Project

If you believe in trust infrastructure for African commerce, you can sponsor development: [Sponsor on GitHub](https://github.com/sponsors/rogersterkaa)

Sponsorship helps with:
- ✅ Security audits
- ✅ Escrow infrastructure
- ✅ Risk assessment
- ✅ Merchant onboarding
- ✅ Full-time development

## Related Repositories

- **Main (BOT Chain):** https://github.com/rogersterkaa/stacksbit-flare
- **Frontend:** https://github.com/rogersterkaa/stacksbit-react
- **Original (Stacks):** https://github.com/rogersterkaa/StacksBit
- **Stacks MCP:** https://github.com/rogersterkaa/stacks-mcp-server

## Developer

**Rogers Terkaa** (Terkaa Tarkighir), Jos, Nigeria. Blockchain developer building trust infrastructure for African commerce.

Email: rogersterkaa@gmail.com · GitHub: https://github.com/rogersterkaa

---

*Mission: safe commerce for Africa. One escrow. Multiple blockchains.*

*Last updated: December 2026*
