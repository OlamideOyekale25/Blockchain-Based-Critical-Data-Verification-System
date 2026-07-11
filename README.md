# Blockchain-Based Critical Data Verification System

A decentralized document verification platform that combines **Ethereum smart contracts**, **IPFS**, and **client-side hashing** to provide tamper-proof storage and authenticity verification for critical documents (e.g. certificates, records).

---

## Overview

Traditional document verification relies on centralized authorities that can be compromised, corrupted, or become unavailable. This system removes that single point of failure by anchoring document integrity on-chain:

- Documents are hashed client-side and uploaded to **IPFS** (InterPlanetary File System) for decentralized storage.
- The resulting hash is recorded immutably on the **Ethereum blockchain** via a custom smart contract.
- Anyone can independently re-hash a document and compare it against the on-chain record to confirm authenticity — no intermediary required.
- An **exporter/authorization model** restricts who can add or manage document records, while verification remains open to all.

---

## Architecture

```
Browser (Web3.js + MetaMask)
        │
        ├── Uploads document → IPFS (via Infura API)
        │
        ├── Computes document hash (Keccak256 / SHA3)
        │
        └── Submits hash + IPFS reference → Ethereum Smart Contract
                    │
                    └── Verification.sol (on-chain record store)
```

**Verification flow:** a user provides a document → the app recomputes its hash client-side → the hash is looked up on-chain → the contract returns the original block number, timestamp, exporter info, and IPFS reference for comparison.

---

## Smart Contract — `Verification.sol`

Solidity contract (`^0.7.0 – <0.9.0`) that manages authorized document issuers ("Exporters") and stores document hash records on-chain.

### Core Data Structures

| Struct | Fields | Purpose |
|--------|--------|---------|
| `Record` | `blockNumber`, `minetime`, `info`, `ipfs_hash` | Stores a verified document's metadata |
| `Exporter_Record` | `blockNumber`, `info` | Stores authorized issuer metadata |

### Key Functions

| Function | Access | Description |
|----------|--------|--------------|
| `add_Exporter(address, info)` | Owner only | Authorizes a new document issuer |
| `delete_Exporter(address)` | Owner only | Revokes an issuer's authorization |
| `alter_Exporter(address, info)` | Owner only | Updates an issuer's metadata |
| `changeOwner(address)` | Owner only | Transfers contract ownership |
| `addDocHash(hash, ipfs)` | Authorized exporters | Records a new document hash + IPFS pointer |
| `findDocHash(hash)` | Public | Retrieves a record for verification |
| `deleteHash(hash)` | Authorized exporter (own docs only) | Removes a document record |
| `getExporterInfo(address)` | Public | Returns metadata for a given exporter |

### Access Control

Implemented via Solidity modifiers:
- `onlyOwner` — restricts admin actions (adding/removing exporters) to the contract deployer
- `canAddHash` — ensures only registered exporters can add document hashes
- `authorised_Exporter` — ensures an exporter can only modify/delete their own records
- `validAddress` — rejects zero-address input

---

## Frontend Pages

| Page | Purpose |
|------|---------|
| `index.html` | Landing page (CertiChain) |
| `about.html` | Project information |
| `upload.html` | Upload and register a new document on IPFS + blockchain |
| `verify.html` | Verify a document's authenticity against the on-chain hash |
| `admin.html` | Admin dashboard — manage exporters, view stats |
| `delete.html` | Remove a document record (authorized exporters only) |

---

## Core Client-Side Logic (`js/App.js`)

| Function | Purpose |
|----------|---------|
| `connect()` | Connects MetaMask wallet to the dApp |
| `uploadFileToIpfs()` | Uploads a document to IPFS via Infura |
| `get_Sha3()` | Computes the Keccak256/SHA3 hash of a document |
| `sendHash()` | Submits the document hash + IPFS reference to the smart contract |
| `verify_Hash()` | Looks up a document hash on-chain and returns verification result |
| `deleteHash()` | Removes a document record (authorized exporters only) |
| `addExporter()` / `editExporter()` / `deleteExporter()` | Admin-side exporter management |
| `getCounters()` | Retrieves on-chain counts of exporters and stored hashes |
| `generateQRCode()` | Generates a QR code for quick verification access |
| `get_ethBalance()` / `get_ChainID()` | Wallet/network diagnostics |
| `listen()` | Subscribes to on-chain events (e.g. `addHash`) |

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Smart Contract | Solidity |
| Blockchain Interaction | Web3.js |
| Decentralized Storage | IPFS (via `ipfs-http-client`, Infura) |
| Wallet | MetaMask |
| Frontend | HTML, CSS, vanilla JavaScript |
| QR Codes | `qrcode.min.js` |
| Animation | AOS (Animate On Scroll) |

---

## Requirements

- Node.js and npm
- MetaMask browser extension
- An IPFS API key and secret (available from [infura.io](https://infura.io))
- A Remix IDE account (or similar) for contract deployment

---

## Setup & Installation

```bash
git clone https://github.com/OlamideOyekale25/Blockchain-Based-Critical-Data-Verification-System.git
cd Blockchain-Based-Critical-Data-Verification-System
npm install
```

### Deploy the Contract
1. Deploy `Contract/Verfication.sol` using [Remix IDE](https://remix.ethereum.org).
2. Copy the deployed contract address into `js/App.js` (`window.CONTRACT.address`).
3. Set the `network` and `explore` fields in `js/App.js` to your target network's RPC URL and block explorer (available from your MetaMask network settings).

### Configure IPFS
4. Create an [Infura](https://infura.io) account and obtain your IPFS API key/secret.
5. Paste them into `js/App.js` (`projectId` / `projectSecret`).

### Run the App
6. Open `index.html` using a local development server (e.g. VS Code Live Server extension).

---

## Usage

1. **Authorize an Exporter** — the contract owner adds authorized document issuers via the Admin Dashboard.
2. **Upload a Document** — an authorized exporter uploads a file; it's encrypted and stored on IPFS, and its hash is recorded on-chain.
3. **Verify a Document** — any user selects a document to verify; the app recomputes its hash, retrieves the IPFS-stored copy, and compares it against the on-chain record.
4. **Result** — the system confirms whether the document is authentic and untampered.

---

## Security Notes

- ⚠️ This is a lab/educational project. The included `js/App.js` contains **placeholder IPFS credentials and a contract address** — replace these with your own before deployment.
- Never commit real API keys, secrets, or private keys to a public repository.
- The `authorised_Exporter` modifier compares hashed `info` strings rather than addresses directly — review this logic carefully before production use.

---

## Acknowledgments

- MetaMask documentation
- Solidity and Web3.js documentation
- IPFS documentation
- Truffle documentation

---

> ⚠️ **Disclaimer:** Built for educational and portfolio purposes to demonstrate blockchain-based data integrity concepts. Not audited for production use.
