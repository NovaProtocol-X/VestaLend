# VestaLend

> Decentralized money market for collateralized borrowing and lending on Stellar

---

## Overview

VestaLend is a **decentralized money market** protocol on Stellar, enabling users to borrow and lend assets through over-collateralized credit lines. It implements a **Jump Rate Model** for dynamic interest rates and integrates with **Stellar Oracles** for real-time Loan-to-Value (LTV) ratio maintenance, ensuring the protocol stays solvent and responsive to market conditions.

---

## Features

- **Collateralized Lending** — Borrow against on-chain assets with instant credit lines
- **Jump Rate Model** — Dynamic, utilization-based interest rate algorithm
- **Oracle Integration** — Real-time price feeds for accurate LTV monitoring
- **Over-Collateralization** — Protocol-level safety ensuring solvency
- **Soroban Contracts** — Fully on-chain, transparent lending logic

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/)
- [Rust](https://www.rust-lang.org/tools/install)
- [Soroban CLI](https://soroban.stellar.org/docs/getting-started/setup)
- `make`

### Installation

**1. Install dependencies:**
```bash
npm install
```

**2. Run the contract test suite:**
```bash
cargo test --package vestalend-contract
```

**3. Deploy to Testnet:**
```bash
make deploy-testnet
```

---

## Project Structure

```
vestalend/
├── contracts/          # Soroban lending protocol contracts
│   └── vestalend-contract/
├── src/                # Frontend and SDK source
├── tests/              # Integration tests
├── Makefile            # Build and deploy commands
└── CONTRIBUTING.md     # Contribution guidelines
```

---

## How It Works

1. Users **deposit collateral** into the protocol via Soroban smart contracts
2. Oracle price feeds continuously update **LTV ratios** for each position
3. The **Jump Rate Model** dynamically adjusts borrow rates based on pool utilization
4. If a position falls below the minimum LTV, it becomes eligible for liquidation to protect lenders

---

## Community & Bounties

Join the VestaLend community on **Discord** for discussions, support, and bounty-eligible tasks. Bounty details are listed in [CONTRIBUTING.md](./CONTRIBUTING.md).

---

## Contributing

Check [CONTRIBUTING.md](./CONTRIBUTING.md) for open issues and bounty-eligible tasks. All contributions are welcome.

---

## License

This project is licensed under the [MIT License](./LICENSE).
