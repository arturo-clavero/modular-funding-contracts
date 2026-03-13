# Modular Funding Contracts

> A suite of composable Solidity smart contracts implementing on-chain ETH funding workflows with trustless access control, Chainlink oracle integration, and automated campaign lifecycle management.

![Solidity](https://img.shields.io/badge/Solidity-^0.8.4-363636?logo=solidity)
![Foundry](https://img.shields.io/badge/Build-Foundry-orange)

---

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Contract Architecture](#contract-architecture)
- [Execution Flow](#execution-flow)
- [Key Design Decisions](#key-design-decisions)
- [Security Considerations](#security-considerations)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Example Usage](#example-usage)
- [Test Coverage](#test-coverage)
- [Future Improvements](#future-improvements)
- [License](#license)

---

## Overview

The system solves the problem of deploying purpose-specific ETH funding contracts without code duplication. Three distinct funding models — donation box, user vault, and crowdfunding campaign — are derived from a single abstract base contract that handles shared concerns: minimum deposit enforcement via Chainlink price feeds, block-based withdrawal rate limiting, reentrancy protection, and on-chain metadata.

Each module inherits shared logic from `FundBase` and overrides only what differs, resulting in clean separation between base security primitives and module-specific state machines.

---

## System Architecture

The system consists of a factory that deploys specialized funding modules built on a shared base contract. External infrastructure — Chainlink oracles and automation — provide price feeds and campaign lifecycle triggers.

**Contract Architecture** — how contracts relate to each other:

```mermaid
graph TD
    FF[FundFactory] --> DB[DonationBox]
    FF --> VT[Vault]
    FF --> CF[CrowdFunding]

    DB -->|inherits| FB[FundBase]
    VT -->|inherits| FB
    CF -->|inherits| FB
```

**Shared Infrastructure** — what the contracts depend on externally:

```mermaid
graph TD
    FB[FundBase] --> BRL[BlockRateLimiter]
    FB --> PC[PriceConverter]

    PC --> CL[Chainlink AggregatorV3]

    CF[CrowdFunding] --> CA[AutomationCompatibleInterface]
    CA --> CL2[Chainlink Automation]
```

---

## Tech Stack

| Category | Technology | Role |
|---|---|---|
| Language | Solidity ^0.8.4 | Contract logic |
| Build / Test | Foundry (Forge) | Compilation, testing, deployment scripting |
| Oracle | Chainlink AggregatorV3 | Fiat-to-ETH minimum deposit conversion |
| Automation | Chainlink Automation | Deadline-based campaign lifecycle management |
| Access Control | OpenZeppelin `Ownable` | Owner-gated functions |
| Reentrancy | OpenZeppelin `ReentrancyGuard` | ETH transfer protection |
| Rate Limiting | Custom `BlockRateLimiter` lib | Per-address withdrawal throttling |

---

## Contract Architecture

### `FundBase` (abstract base)

Provides shared state and behaviour for all modules:

- **On-chain metadata** — stores `name` and `description` in a `MetaData` struct
- **Minimum deposit** — `minDeposit` stored in wei, computed from a fiat amount via `PriceConverter.getRates()`
- **Withdrawal rate limiting** — delegates to `BlockRateLimiter`, which enforces a per-address block interval
- **ETH transfer** — `_sendEth()` uses a low-level `.call` wrapped in `nonReentrant`
- **Fallback / receive** — both route to `depositFunds()`, enabling plain ETH transfers

### `DonationBox`

Minimal extension of `FundBase`. All deposits pool into the contract balance; only the owner can withdraw. Adds `withdrawAllFunds()` as a convenience wrapper.

### `Vault`

Per-user balance accounting: `mapping(address => uint256) private balances`. Key behaviours:

- `depositFundsTo(recipient)` credits a target address rather than `msg.sender`
- `fallback()` decodes an optional recipient from calldata (32-byte ABI-encoded or 20-byte raw address)
- Withdrawal is guarded by `balances[msg.sender]`, not contract balance — the owner has no access to user funds

### `CrowdFunding`

Campaign state machine with four stages: `active → ended → cancelled` or `active → ended → succeeded`. State variables:

- `target` — immutable funding goal in wei
- `deadline` / `gracePeriod` — timestamp-based window; grace period prevents abrupt deadline cut-off
- `isCancelled`, `ended` — boolean state flags
- `contributions` — per-address wei mapping used for refund accounting
- `whiteList` / `isWhiteListed` — optional address allowlist

Implements `AutomationCompatibleInterface`: `checkUpkeep` returns `true` when `deadline < block.timestamp`; `performUpkeep` calls `endCampaign()`, which cancels if the goal was not met.

### `FundFactory`

Deploys any module via `createDonationBox`, `createVault`, or `createCrowdFundingContract`. Maintains a registry of deployed contract addresses and emits `FundContractCreated` on each deployment.

### `BlockRateLimiter` (library)

Stateful library operating on a `LimitData` storage struct (caller's last-withdrawal block and custom block interval). Default interval is 3 blocks. Reverts with `LimitBreached(currentBlock, lastBlock, limit)` when the interval has not elapsed.

### `PriceConverter` (library)

Wraps Chainlink `AggregatorV3Interface`. Accepts a fiat amount and currency string, fetches `latestRoundData`, and returns the equivalent wei amount. Currently supports `"USD"`. Returns custom errors on zero rate, zero amount, or unsupported currency.

---

## Execution Flow

**CrowdFunding deposit:**
1. Caller sends ETH to `depositFunds()`
2. `active` modifier checks `ended`, `isCancelled`, and `deadline`
3. `whiteListAllowance` modifier checks `whiteList[msg.sender]` if whitelist is enabled
4. `super.depositFunds()` validates against `minDeposit`
5. `contributions[msg.sender] += msg.value` updates the refund ledger

**Owner withdrawal (CrowdFunding):**
1. `withdrawFunds()` checks `target <= address(this).balance`
2. Delegates to `FundBase.withdrawFunds(balance)`
3. `blockRate.secureWithdrawal()` validates block interval
4. `_sendEth()` performs reentrancy-guarded low-level call

**Automated campaign termination:**
1. Chainlink Automation node calls `checkUpkeep()` periodically
2. Returns `true` when `deadline < block.timestamp`
3. `performUpkeep()` triggers `endCampaign()`
4. If `balance < target`, `cancelCampaign()` sets `isCancelled = true` (subject to grace period)
5. Contributors call `claimRefund()` to recover their `contributions[msg.sender]`

---

## Key Design Decisions

**`_sendEth` uses low-level `.call` instead of `.transfer`**
`.transfer` forwards a fixed 2300 gas stipend, which can fail with smart contract recipients. `.call` forwards all available gas; reentrancy is handled at the `nonReentrant` modifier level rather than by gas restriction.

**`BlockRateLimiter` is a library, not a base contract**
Keeping rate-limiting in a library makes it reusable without additional inheritance hierarchy depth. The `LimitData` struct is stored in `FundBase`'s storage, so the library operates directly on persistent state.

**`contributions` mapping is separate from `address(this).balance`**
This decouples refund accounting from actual ETH balance, which can fluctuate (e.g., due to `selfdestruct` or forced-send). Refunds are always bounded by what a user explicitly deposited.

**Grace period prevents rushed cancellations**
After the deadline, `cancelCampaign()` is blocked until `block.timestamp >= gracePeriod`. This gives the owner and contributors a deterministic window before the campaign can be cancelled, reducing front-running risk on the final deposits.

**Whitelist is opt-in and mutable**
Adding addresses via `addWhiteList()` implicitly enables whitelist mode. This avoids a separate enable call in the common case. Owner can disable it mid-campaign via `disableWhiteList()`.

---

## Security Considerations

| Vector | Mitigation |
|---|---|
| Reentrancy | `nonReentrant` on `_sendEth`; effects-before-interactions in refund and vault withdrawal |
| Access control | `onlyOwner` on all privileged state changes; Vault balances are user-isolated from owner |
| Oracle manipulation | Chainlink `latestRoundData` — rate validated `> 0`; stale feed not explicitly checked (improvement area) |
| Block rate limiting | Custom `BlockRateLimiter` prevents rapid sequential owner withdrawals |
| Refund drain | `delete contributions[msg.sender]` before `_sendEth` prevents double-claim |
| Vault cross-user access | `balances` is private; withdrawal checks `balances[msg.sender]` only |
| Campaign state | Boolean flags (`isCancelled`, `ended`) are irreversible; state transitions are one-directional |

---

## Project Structure

```
src/
  base/
    FundBase.sol        # Abstract base: metadata, deposits, withdrawals, rate-limiting
    FundFactory.sol     # Deploys and registers module contracts
  libs/
    BlockRateLimiter.sol  # Block-number-based withdrawal rate limiting library
    PriceConverter.sol    # Chainlink fiat-to-wei conversion library
  modules/
    DonationBox.sol     # Owner-withdraw donation pool
    Vault.sol           # Per-user deposit/withdraw vault
    CrowdFunding.sol    # Crowdfunding campaign with refund and automation support
  utils/
    FundErrors.sol      # Shared custom error definitions

test/
  unit/               # Unit tests for each module and base
  mocks/              # MockV3Aggregator for fork-independent price feed tests

script/               # Foundry deploy scripts (one per module)
```

---

## Getting Started

### Requirements

- [Foundry](https://book.getfoundry.sh/getting-started/installation)

### Build

```bash
forge build
```

### Test

```bash
forge test -vvv
```

### Deploy (example: Vault)

```bash
forge script script/VaultDeploy.s.sol --rpc-url <RPC_URL> --broadcast
```

---

## Example Usage

```solidity
// Deploy a CrowdFunding campaign via FundFactory
factory.createCrowdFundingContract(
    10 ether,       // target
    0, 0, 24, 0, 0, // deadline: 24 hours
    300,            // grace period: 5 minutes
    whitelistedAddrs,
    "My Campaign",
    "Raise funds for X",
    chainlinkPriceFeedAddress
);

// Contributor deposits
crowdFunding.depositFunds{value: 1 ether}();

// Owner withdraws when goal is reached
crowdFunding.withdrawFunds();

// If cancelled, contributor claims refund
crowdFunding.claimRefund();
```

---

## Test Coverage

66 tests across 6 suites — all passing.

| Suite | Tests |
|---|---|
| `FundBaseTest` | 16 |
| `FundBaseTestFork` | 8 (live Chainlink feed via fork) |
| `CrowdFundingTest` | 22 |
| `VaultTest` | 12 |
| `DonationBoxTest` | 5 |
| `FundFactoryTest` | 3 |

Fork tests (`FundBaseTestFork`) use a live network fork to validate actual Chainlink price feed integration, ensuring `setMinDeposit` correctly converts fiat amounts to wei.

---

## Future Improvements

- Stale price feed detection (validate `updatedAt` from `latestRoundData`)
- Multi-currency support in `PriceConverter` (EUR, GBP via additional Chainlink feeds)
- Campaign pause mechanism without full cancellation
- ERC-20 funding support alongside ETH
- Event indexing strategy documentation for off-chain UIs

---

## License

MIT

---

[↑ Back to top](#modular-funding-contracts)