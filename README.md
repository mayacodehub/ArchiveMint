# ArchiveMint

Data storage protocol tracking next-generation memory technology, non-volatile storage, and advanced persistence architecture through synthetic exposure.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technical Specifications](#technical-specifications)
- [Installation](#installation)
- [Usage Examples](#usage-examples)
- [Contract Functions](#contract-functions)
- [Deployment Guide](#deployment-guide)
- [Security Notes](#security-notes)
- [License](#license)

## Overview

ArchiveMint is a Clarity smart contract deployed on the Stacks blockchain that provides a dual-token system for tracking and investing in next-generation storage technologies. The protocol enables users to create data archive records as NFTs and gain synthetic exposure to a storage technology index through fungible tokens.

The protocol tracks five categories of advanced storage technologies:
- NVMe SSD
- MRAM (Magnetoresistive RAM)
- ReRAM (Resistive RAM)
- Intel Optane
- Holographic Storage

## Features

### Dual Token System
- **archive-token (FT)**: Fungible token providing synthetic exposure to the storage technology index
- **data-archive (NFT)**: Non-fungible token representing individual data archive records

### Data Archive Management
- Create archives with specified storage type and data hash
- Seal archives to make them immutable
- Transfer archive ownership between principals
- Track archive metadata including persistence scores

### Synthetic Exposure
- Mint synthetic tokens to gain exposure to storage technology performance
- Burn tokens to exit positions
- Track position value based on index changes
- Weighted index calculation across multiple storage technologies

### Protocol Governance
- Owner-controlled protocol enable/disable functionality
- Configurable storage technology weights and performance factors
- Operator authorization system for delegated management

## Technical Specifications

| Parameter | Value |
|-----------|-------|
| Blockchain | Stacks |
| Language | Clarity 3 |
| Mint Price | 1 STX (1,000,000 microSTX) |
| Archive Creation Cost | 0.5 STX (500,000 microSTX) |
| Max Archive Size | 1,000,000 bytes |
| Base Index Value | 100,000,000 (100 with 6 decimals) |
| Max Archives Per User | 100 |

### Storage Type Identifiers

| ID | Technology | Weight | Performance Factor |
|----|------------|--------|-------------------|
| 1 | NVMe-SSD | 200 | 150 |
| 2 | MRAM | 250 | 180 |
| 3 | ReRAM | 200 | 160 |
| 4 | Intel-Optane | 180 | 170 |
| 5 | Holographic | 170 | 200 |

### Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| u100 | ERR-NOT-AUTHORIZED | Caller lacks required permissions |
| u101 | ERR-ARCHIVE-NOT-FOUND | Specified archive does not exist |
| u102 | ERR-ARCHIVE-ALREADY-EXISTS | Archive with given ID already exists |
| u103 | ERR-INSUFFICIENT-BALANCE | Insufficient token balance for operation |
| u104 | ERR-INVALID-AMOUNT | Invalid amount specified |
| u105 | ERR-ARCHIVE-SEALED | Archive is already sealed |
| u106 | ERR-INVALID-STORAGE-TYPE | Invalid storage type identifier |
| u107 | ERR-TRANSFER-FAILED | Token transfer operation failed |

## Installation

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) (v1.0.0 or higher)
- [Stacks CLI](https://docs.stacks.co/docs/cli/) (optional, for deployment)

### Setup

1. Clone the repository:
```bash
git clone https://github.com/your-org/ArchiveMint.git
cd ArchiveMint
```

2. Navigate to the contract directory:
```bash
cd ArchiveMint_contract
```

3. Install dependencies and verify setup:
```bash
clarinet check
```

4. Run tests:
```bash
clarinet test
```

5. Launch local development console:
```bash
clarinet console
```

## Usage Examples

### Creating a Data Archive

```clarity
;; Create an archive with NVMe storage type (1), data hash, and size
(contract-call? .ArchiveMint create-archive
    u1
    0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef
    u500000)
```

### Sealing an Archive

```clarity
;; Seal archive ID 1 to make it immutable
(contract-call? .ArchiveMint seal-archive u1)
```

### Transferring an Archive

```clarity
;; Transfer archive ID 1 to another principal
(contract-call? .ArchiveMint transfer-archive u1 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)
```

### Minting Synthetic Tokens

```clarity
;; Mint 100 synthetic tokens (costs 100 STX)
(contract-call? .ArchiveMint mint-synthetic-tokens u100)
```

### Burning Synthetic Tokens

```clarity
;; Burn 50 synthetic tokens to exit position
(contract-call? .ArchiveMint burn-synthetic-tokens u50)
```

### Transferring Synthetic Tokens

```clarity
;; Transfer 25 synthetic tokens to another user
(contract-call? .ArchiveMint transfer-synthetic u25 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)
```

### Querying Protocol Stats

```clarity
;; Get overall protocol statistics
(contract-call? .ArchiveMint get-protocol-stats)

;; Get specific archive details
(contract-call? .ArchiveMint get-archive u1)

;; Get user's synthetic position
(contract-call? .ArchiveMint get-user-position tx-sender)

;; Calculate current position value
(contract-call? .ArchiveMint calculate-position-value tx-sender)
```

## Contract Functions

### Public Functions

#### Archive Management

| Function | Parameters | Description |
|----------|------------|-------------|
| `create-archive` | `storage-type: uint`, `data-hash: (buff 32)`, `size-bytes: uint` | Creates a new data archive NFT with specified metadata |
| `seal-archive` | `archive-id: uint` | Seals an archive making it immutable |
| `transfer-archive` | `archive-id: uint`, `recipient: principal` | Transfers archive ownership to another principal |

#### Token Operations

| Function | Parameters | Description |
|----------|------------|-------------|
| `mint-synthetic-tokens` | `amount: uint` | Mints synthetic exposure tokens (costs amount * 1 STX) |
| `burn-synthetic-tokens` | `amount: uint` | Burns synthetic tokens to exit position |
| `transfer-synthetic` | `amount: uint`, `recipient: principal` | Transfers synthetic tokens to another user |

#### Administration (Owner Only)

| Function | Parameters | Description |
|----------|------------|-------------|
| `initialize-storage-weights` | none | Initializes storage technology weights |
| `update-storage-index` | `new-value: uint` | Updates the storage index value |
| `set-protocol-enabled` | `enabled: bool` | Enables or disables the protocol |

#### Operator Management

| Function | Parameters | Description |
|----------|------------|-------------|
| `set-operator` | `operator: principal`, `authorized: bool` | Authorizes or revokes operator status |

### Read-Only Functions

| Function | Parameters | Returns |
|----------|------------|---------|
| `get-archive` | `archive-id: uint` | Archive metadata or none |
| `get-user-archives` | `user: principal` | List of archive IDs owned by user |
| `get-total-archives` | none | Total number of archives created |
| `get-storage-weight` | `storage-type: uint` | Storage weight configuration |
| `get-storage-index` | none | Current storage index value |
| `get-user-position` | `user: principal` | User's synthetic token position |
| `get-synthetic-balance` | `user: principal` | User's synthetic token balance |
| `get-total-synthetic-supply` | none | Total synthetic tokens in circulation |
| `is-protocol-enabled` | none | Protocol enabled status |
| `is-operator-authorized` | `owner: principal`, `operator: principal` | Operator authorization status |
| `get-archive-owner` | `archive-id: uint` | Owner of specified archive NFT |
| `calculate-position-value` | `user: principal` | Calculated value of user's position |
| `get-protocol-stats` | none | Aggregate protocol statistics |

## Deployment Guide

### Devnet Deployment

1. Start the Devnet environment:
```bash
clarinet devnet start
```

2. Deploy contracts:
```bash
clarinet deployments apply -p deployments/default.devnet-plan.yaml
```

### Testnet Deployment

1. Configure your testnet settings in `settings/Testnet.toml`

2. Generate deployment plan:
```bash
clarinet deployments generate --testnet
```

3. Apply deployment:
```bash
clarinet deployments apply -p deployments/default.testnet-plan.yaml
```

### Mainnet Deployment

1. Configure mainnet settings in `settings/Mainnet.toml`

2. Generate deployment plan:
```bash
clarinet deployments generate --mainnet
```

3. Review the deployment plan carefully before proceeding

4. Apply deployment:
```bash
clarinet deployments apply -p deployments/default.mainnet-plan.yaml
```

### Post-Deployment Setup

After deploying the contract, the contract owner must initialize the storage weights:

```clarity
(contract-call? .ArchiveMint initialize-storage-weights)
```

## Security Notes

### Access Control
- The contract implements owner-only functions for critical operations including index updates and protocol enable/disable
- Archive operations are restricted to archive owners only
- Operator authorization provides delegated access control

### Immutability
- Sealed archives cannot be modified after sealing
- Archive sealing is irreversible

### Financial Considerations
- All STX transfers are handled through native `stx-transfer?` function
- Token minting requires proportional STX payment
- Users should verify current index values before minting synthetic tokens

### Recommendations
- Always verify transaction parameters before signing
- Monitor index value changes when holding synthetic positions
- Keep private keys secure and never share them
- Test all operations on devnet/testnet before mainnet deployment
- Review all authorization grants periodically

### Known Limitations
- Maximum of 100 archives per user address
- Maximum archive size of 1,000,000 bytes
- Storage index updates are centralized to contract owner

### Audit Status
- This contract should undergo a professional security audit before mainnet deployment with significant value at stake

## License

This project is provided as-is. Please review and comply with all applicable regulations before deployment.
