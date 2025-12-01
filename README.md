# gzcoin

gzcoin is a simple example project that defines a **GZCoin** fungible token on the
[Stacks](https://www.stacks.co/) blockchain, implemented in the
[Clarity](https://docs.hiro.so/stacks/clarity-language) smart contract language and
managed with [Clarinet](https://github.com/hirosystems/clarinet).

This repository is intended for learning, experimentation, and local development,
not for production use.

## Repository Layout

- `LICENSE` – Project license.
- `README.md` – This document.
- `gzcoin-clarinet/` – Clarinet project containing the Clarity smart contract and tests.

Inside `gzcoin-clarinet/` you will find:

- `Clarinet.toml` – Clarinet project configuration.
- `contracts/gzcoin.clar` – Main GZCoin fungible token contract.
- `settings/` – Network configuration files (Mainnet, Testnet, Devnet).
- `tests/` – TypeScript test scaffolding for the contract.
- `package.json`, `tsconfig.json`, `vitest.config.ts` – Tooling for running tests with Node.js and Vitest.

## Prerequisites

To work with this project you will need:

- **Clarinet** installed and available in your `PATH`.
  - See the official docs: <https://docs.hiro.so/clarinet>
- **Node.js** (optional, for running the generated TypeScript tests).

To verify Clarinet is installed:

```bash
clarinet --version
```

## Getting Started

1. Clone this repository (if you have not already):

   ```bash
   git clone <your-git-url>/gzcoin.git
   cd gzcoin
   ```

2. Change into the Clarinet project directory:

   ```bash
   cd gzcoin-clarinet
   ```

3. Run the Clarinet checks to ensure contracts compile and pass static analysis:

   ```bash
   clarinet check
   ```

If the command finishes successfully, the `gzcoin` contract is syntactically
valid and passes Clarinet’s analysis (aside from potential informational
warnings).

## The GZCoin Contract

The main contract lives at `gzcoin-clarinet/contracts/gzcoin.clar` and implements
a minimal, SIP-010-inspired fungible token.

### Core Features

- **Token metadata**
  - `get-name` → optional token name (e.g. `"GZCoin"`).
  - `get-symbol` → optional token symbol (e.g. `"GZC"`).
  - `get-decimals` → number of decimal places (e.g. `u6`).
  - `get-token-uri` → optional URI for off-chain metadata.

- **Supply and balances**
  - `get-total-supply` → total number of tokens that have been minted.
  - `get-balance (owner principal)` → balance of a specific principal.

- **State-changing functions**
  - `mint (amount uint) (recipient principal)`
    - Mints `amount` tokens to `recipient`.
    - Increases the `total-supply`.
    - In this educational example, `mint` is intentionally unrestricted—anyone
      can call it. For real deployments you should restrict this.
  - `transfer (amount uint) (sender principal) (recipient principal)`
    - Transfers `amount` tokens from `sender` to `recipient`.
    - Enforces:
      - `sender` must equal `tx-sender` (basic authorization).
      - `sender` and `recipient` must be different.
      - `sender` must have at least `amount` tokens.

> **Important:** This contract is not production-ready. It lacks full SIP-010
> compliance and robust access control. It is primarily a learning artifact.

## Using the Contract with Clarinet

From within the `gzcoin-clarinet` directory:

### 1. Type-check contracts

```bash
clarinet check
```

### 2. Start the Clarinet console (REPL)

```bash
clarinet console
```

Within the console, you can interact with the contract, for example:

```clarity
;; Mint 1,000 GZC to the deployer
(contract-call? .gzcoin mint u1000 tx-sender)

;; Check deployer balance
(contract-call? .gzcoin get-balance tx-sender)

;; Transfer 100 GZC to another principal
(contract-call? .gzcoin transfer u100 tx-sender 'ST2J...OTHER)
```

### 3. Run TypeScript Tests (optional)

If you want to use the generated test scaffolding:

```bash
cd gzcoin-clarinet
npm install
npm test
```

Tests live under `gzcoin-clarinet/tests/` and can be extended to cover
additional behaviors.

## Development Workflow

A typical local workflow might look like:

1. Edit the Clarity contract in `gzcoin-clarinet/contracts/gzcoin.clar`.
2. Run `clarinet check` to make sure the contract type-checks.
3. Use `clarinet console` to experiment with contract calls.
4. Update or add tests in `gzcoin-clarinet/tests/` and run `npm test`.

As you harden the contract for more realistic scenarios, consider:

- Restricting `mint` to an admin/owner or DAO.
- Implementing the full SIP-010 trait.
- Adding events and richer error codes.

## License

See the `LICENSE` file at the root of this repository for licensing details.
