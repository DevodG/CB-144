<p align="center">
  <img src="https://img.shields.io/badge/Ethereum-Sepolia-6C3FC5?style=for-the-badge&logo=ethereum&logoColor=white" />
  <img src="https://img.shields.io/badge/Solidity-0.8.24-363636?style=for-the-badge&logo=solidity&logoColor=white" />
  <img src="https://img.shields.io/badge/ZKP-Groth16-00D1B2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Tests-198%20Passed-brightgreen?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" />
</p>

<h1 align="center">🏛️ GovChain</h1>
<h3 align="center">Zero-Knowledge Government Procurement on Ethereum</h3>

<p align="center">
  <em>A trustless, ML-audited public procurement system where bids are sealed with commit-reveal,<br/>
  identities are proven with ZKP, and funds are released via multi-signature escrow — all on-chain.</em>
</p>

---

## 🎯 The Problem

Government procurement in India is a **₹30 Lakh Crore/year** ecosystem plagued by:

| Problem | Impact |
|---------|--------|
| **Bid rigging & cartel collusion** | Contractors rotate wins, inflating prices by 15-40% |
| **Identity fraud** | Shell companies win contracts with fake credentials |
| **Fund leakage** | ₹2.4L Cr lost annually to milestone fraud & ghost projects |
| **Zero accountability** | No public audit trail; RTI takes months |

**GovChain eliminates all four** — using cryptography instead of trust.

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     FRONTEND (React + Vite)                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────────┐│
│  │Government│ │Contractor│ │  Auditor │ │  Public/Citizen   ││
│  │  Portal  │ │  Portal  │ │  Portal  │ │     Portal       ││
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────────┬─────────┘│
│       │             │            │                │          │
│       └──────────┬──┴────────────┴────────────┬───┘          │
│                  │      wagmi + ethers         │             │
└──────────────────┼─────────────────────────────┼─────────────┘
                   │                             │
┌──────────────────┼─────────────────────────────┼─────────────┐
│           ETHEREUM SEPOLIA TESTNET             │             │
│  ┌───────────────┴───────────────────┐  ┌──────┴──────────┐ │
│  │         Smart Contracts           │  │   ZKP Layer     │ │
│  │  ┌──────────────────────────────┐ │  │  Groth16Verifier│ │
│  │  │ TenderRegistry │ BidEscrow   │ │  │  ZKPController  │ │
│  │  │ MilestoneEscrow│ BountyHunter│ │  │  kyc_verify     │ │
│  │  │ RatingLedger   │ AnomalyOracle│ │  │  score_integrity│ │
│  │  │ ScoringOracle  │ Timelock    │ │  │  nullifier      │ │
│  │  └──────────────────────────────┘ │  └─────────────────┘ │
│  └───────────────────────────────────┘                      │
└─────────────────────────────────────────────────────────────┘
                   │                             
┌──────────────────┼─────────────────────────────┐
│           BACKEND + ML MICROSERVICE            │
│  ┌─────────────┐  ┌─────────────────────────┐  │
│  │  Node.js    │  │  Python ML Service      │  │
│  │  REST API   │  │  • Bid Scoring (XGBoost) │  │
│  │  WebSocket  │  │  • Fraud Detection (IF)  │  │
│  │  JWT Auth   │  │  • AI Audit Narration    │  │
│  └─────────────┘  └─────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

---

## 🔐 Core Innovation Stack

### 1. Commit-Reveal Sealed Bidding
```
Phase 1: Contractor submits keccak256(bid_amount || salt) → on-chain commit
Phase 2: After deadline, contractor reveals (bid_amount, salt) → verified against commit
Result:  Zero front-running. No one sees any bid amount until ALL are revealed.
```

### 2. Zero-Knowledge Identity (Groth16)
| Circuit | Purpose | Privacy Guarantee |
|---------|---------|-------------------|
| `kyc_verify.circom` | Prove Aadhaar + GST validity | Raw PII never leaves browser |
| `score_integrity.circom` | Prove ML score was computed correctly | Model weights stay private |
| `invoice_nullifier.circom` | Prevent double-invoicing across tenders | Spend history hidden |

### 3. Multi-Signature Milestone Escrow
Funds release requires **3-of-5** signatures:
- ✅ Government official
- ✅ Contractor (milestone submitter)
- ✅ Independent auditor
- ✅ Bounty hunter (citizen validator)
- ✅ ML oracle (automated)

**Dead Man's Switch:** If contractor ghosts, escrow auto-redistributes after 30 days.

### 4. ML-Powered Anomaly Detection
| Engine | Detection | Example |
|--------|-----------|---------|
| **Bid Collusion Detector** | Bids within 2% spread from different contractors | ₹4.32Cr vs ₹4.36Cr from "unrelated" companies |
| **Price Dumping Classifier** | Bid >65% below market median | ₹1.17Cr on a ₹5Cr road project |
| **Stake Ratio Validator** | Stake < 5% of bid amount | Low skin-in-the-game = high flight risk |
| **ZKP Compliance Gate** | High-value tender without ZKP identity | ₹50Cr+ tender, no Groth16 proof |

---

## 📂 Project Structure

```
Gov_Chain/
├── contracts/                    # Solidity smart contracts (Foundry)
│   ├── src/
│   │   ├── core/                 # TenderRegistry, BidEscrow, MilestoneEscrow
│   │   ├── governance/           # BountyHunter, GovChainTimelock, RatingLedger
│   │   ├── oracle/               # ScoringOracle, AnomalyOracle
│   │   ├── zkp/                  # Groth16Verifier, ZKPController
│   │   └── interfaces/           # Contract interfaces
│   └── test/                     # 198 Foundry tests (100% pass rate)
│       ├── unit/                 # Per-contract unit tests
│       └── integration/          # Full lifecycle integration test
│
├── circuits/                     # Circom ZKP circuits
│   ├── kyc/kyc_verify.circom     # Aadhaar + GST identity proof
│   ├── scoring/score_integrity.circom  # ML score verification
│   └── nullifier/invoice_nullifier.circom  # Double-spend prevention
│
├── backend/                      # Node.js REST API + WebSocket
│   ├── src/
│   │   ├── routes/               # Auth, tenders, bids, milestones, auditor, gov
│   │   ├── middleware/           # JWT auth, blockchain bridge, rate limiter
│   │   └── db/                   # Local JSON database (demo) + seeder
│   └── test/
│       └── bid-anomaly.test.cjs  # 10-case anomaly detection test suite
│
├── frontend/                     # React + Vite + TypeScript
│   └── src/
│       ├── pages/
│       │   ├── gov/              # Dashboard, CreateTender, Tenders, Milestones
│       │   ├── contractor/       # BrowseTenders, KYC, MyBids, Reputation
│       │   ├── auditor/          # Dashboard, BidAnalysis, FlagAnomaly, OracleSign
│       │   └── public/           # TenderFeed, FundMap, Contractors, BountyHunter
│       ├── config/               # Wagmi (Sepolia), contract ABIs
│       └── lib/                  # API client, validation, contract helpers
│
├── ml-service/                   # Python ML microservice (FastAPI)
│   └── src/
│       ├── api/routes/           # Scoring, fraud detection, audit narration
│       └── services/             # ModelManager, XGBoost, Isolation Forest
│
└── scripts/                      # Deployment scripts
```

---

## 🚀 Quick Start

### Prerequisites
- Node.js v18+
- MetaMask browser extension (configured for Sepolia)
- Foundry (`curl -L https://foundry.paradigm.xyz | bash && foundryup`)

### 1. Install dependencies
```bash
git clone https://github.com/your-team/Gov_Chain.git
cd Gov_Chain
npm install
cd backend && npm install && cd ..
cd frontend && npm install && cd ..
```

### 2. Start the backend
```bash
cd backend
node src/index.js
# → GovChain Backend API running on port 3000
```

### 3. Start the frontend
```bash
cd frontend
npm run dev
# → http://localhost:5173
```

### 4. Run smart contract tests
```bash
cd contracts
forge test -vvv
# → 198 tests passed, 0 failed
```

### 5. Run anomaly detection demo
```bash
cd backend
node test/bid-anomaly.test.cjs
# → 8 legitimate bids cleared, 2 anomalies detected (collusion + price dumping)
```

---

## 🎮 Demo Walkthrough

### Role-Based Portals

| Portal | Role | Key Features |
|--------|------|-------------|
| 🏛️ **Government** | Tender Authority | Create tenders, review ML-scored bids, approve milestones |
| 🔨 **Contractor** | Bidder | ZKP-verify identity, submit sealed bids with ETH stake |
| 🛡️ **Auditor** | Independent Reviewer | AI anomaly reports, oracle signing, bid forensics |
| 👥 **Public** | Citizen | Live tender feed, fund flow map, become a bounty hunter |

### KYC Flow (Zero-Knowledge)
```
1. Contractor connects MetaMask wallet
2. Enters Aadhaar + GST details (stays in browser)
3. Groth16 circuit generates ZKP proof locally
4. Only the proof is sent to chain → identity verified, PII never exposed
```

### Anomaly Detection Results
```
TC09  🚨 BID COLLUSION — Severity 8/10
      Two contractors bid ₹4.32Cr and ₹4.36Cr (1.1% spread)
      → Cartel ring flagged, both frozen pending audit

TC10  🚨 PRICE DUMPING — Severity 9/10  
      Bid ₹1.17Cr on ₹5Cr tender (72% below market median)
      → Shill bid flagged, contractor stake at risk of slashing
```

---

## 🧪 Test Coverage

| Layer | Framework | Tests | Status |
|-------|-----------|-------|--------|
| Smart Contracts | Foundry | 198 | ✅ All passing |
| Anomaly Detection | Node.js | 10 (8 pass, 2 anomalies) | ✅ 100% accuracy |
| API Integration | REST | Full CRUD lifecycle | ✅ Operational |

### Contract Test Breakdown
| Contract | Tests | Gas (avg) |
|----------|-------|-----------|
| TenderRegistry | 32 | 94ms |
| BidEscrow | 23 | 121ms |
| MilestoneEscrow | 24 | 98ms |
| BountyHunter | 26 | 87ms |
| RatingLedger | 21 | 128ms |
| ScoringOracle | 19 | 56ms |
| AnomalyOracle | 15 | 72ms |
| ZKPController | 15 | 93ms |
| Full Lifecycle | 23 | 161ms |

---

## 🔗 Smart Contract Design

### Security Features
- **ReentrancyGuard** on all fund-moving functions
- **Pausable** emergency stops on every contract
- **AccessControl** role-based permissions (GOVERNMENT, AUDITOR, ORACLE)
- **Timelock** governance with 24h delay on critical parameter changes
- **Slashing** automatic stake forfeiture for proven fraud

### Gas Optimization
- Packed structs in `Types.sol` (saves ~30% storage)
- `calldata` over `memory` for read-only array params
- Bitmap-based milestone tracking (1 slot for 256 milestones)

---

## 🛣️ Roadmap

| Phase | Status | Milestone |
|-------|--------|-----------|
| **Phase 1** | ✅ Done | Core contracts + 198 tests |
| **Phase 2** | ✅ Done | Backend API + wallet auth |
| **Phase 3** | ✅ Done | 4-portal frontend (Gov/Contractor/Auditor/Public) |
| **Phase 4** | ✅ Done | ZKP circuits (kyc, scoring, nullifier) |
| **Phase 5** | ✅ Done | ML anomaly detection engine |
| **Phase 6** | 🔄 Next | Mainnet deployment + DAO governance |

---

## 👥 Team

Built with ❤️ for transparent governance.

---

## 📜 License

MIT License — see [LICENSE](./LICENSE) for details.

<p align="center">
  <sub>Built on Ethereum Sepolia • Verified with Groth16 • Audited by ML</sub>
</p>
