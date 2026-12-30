<div align="center">
  <h1>Heirloom (WalterSafed)</h1>
  <p><strong>Trust-minimized, non-custodial digital inheritance protocol.</strong><br/>Combines an on-chain dead man's switch (<code>HeirloomVault.sol</code>), M-of-N guardian quorum attestation, browser-native AES-GCM-256 encryption, IPFS ciphertext pinning, and an automated Sentinel scanner.</p>

  <p>
    <img src="https://img.shields.io/badge/Solidity-0.8.20_%C2%B7_Hardhat-363636?style=flat-square&logo=solidity&logoColor=white" alt="Solidity + Hardhat" />
    <img src="https://img.shields.io/badge/Backend-Express_5_%C2%B7_MongoDB-0F766E?style=flat-square&logo=express&logoColor=white" alt="Express 5 + MongoDB" />
    <img src="https://img.shields.io/badge/Client-React_19_%C2%B7_Vite_%C2%B7_Ethers_v6-3178C6?style=flat-square&logo=react&logoColor=white" alt="React 19 + Vite + Ethers v6" />
    <img src="https://img.shields.io/badge/Crypto-Web_Crypto_AES--GCM--256-15803D?style=flat-square" alt="Web Crypto AES-GCM-256" />
    <img src="https://img.shields.io/badge/Hackathon-BitNBuild_Maharashtra-171717?style=flat-square" alt="BitNBuild Hackathon Maharashtra Round" />
  </p>

  <p>
    <a href="#why-heirloom">Why</a> ·
    <a href="#architecture">Architecture</a> ·
    <a href="#vault-lifecycle">Lifecycle</a> ·
    <a href="#quick-start">Quick Start</a> ·
    <a href="#testing">Testing</a> ·
    <a href="#project-layout">Project Layout</a>
  </p>
</div>

---

## Why Heirloom

People hold critical assets digitally — encrypted recovery phrases, private keys, legal records, and confidential archives — yet existing recovery options break down in two ways:

| Approach | Failure Mode |
| :--- | :--- |
| **Simple timer / dead man's switch** | Prematurely exposes secrets if the owner is temporarily offline, hospitalized, or traveling. |
| **Centralized custodian / cloud service** | Creates a single point of compromise and forces you to trust a server with plaintext secrets. |
| **Heirloom (WalterSafed)** | **Zero-knowledge client encryption** (`PBKDF2` + `AES-GCM-256`) + **on-chain heartbeat &amp; grace period** + **M-of-N guardian attestation** before a beneficiary can claim. |

> [!NOTE]
> **Zero-Knowledge Storage Guarantee:** Secrets are encrypted in the browser via `window.crypto.subtle` (AES-GCM-256, PBKDF2 with 100,000 SHA-256 iterations) before leaving the client. The Express backend, MongoDB, and IPFS/Pinata only ever store opaque ciphertext blobs.

---

## Architecture

```mermaid
flowchart LR
  CLIENT["Client (client/)<br/>React 19 · Vite · Tailwind<br/>Web Crypto AES-GCM-256 · Ethers v6"]
  API["API &amp; Storage Proxy (server/)<br/>Express 5 · Pinata / Mock IPFS"]
  CHAIN["Smart Contract (contracts/)<br/>HeirloomVault.sol · OpenZeppelin<br/>Hardhat / Sepolia"]
  SENT["Sentinel Scanner<br/>sentinelService.js"]
  DB["MongoDB<br/>VaultRecord Metadata"]

  CLIENT -->|"1. Pin encrypted envelope"| API
  CLIENT -->|"2. createVault / heartbeat / attest / claim"| CHAIN
  CLIENT -->|"3. Index metadata"| DB
  SENT -->|"Monitors heartbeat &amp; grace deadlines"| CHAIN
  SENT --> DB
  API --> DB
```

### Core Contract Interface ([`HeirloomVault.sol`](contracts/contracts/HeirloomVault.sol))

- `createVault(_beneficiary, _ipfsHash, _interval, _guardians, _threshold)` — registers a vault with encrypted IPFS CID, heartbeat interval, guardian set, and approval threshold.
- `heartbeat(_vaultId)` — owner check-in resetting `lastHeartbeat = block.timestamp`.
- `triggerInactivity(_vaultId)` — transitions an expired vault into `InGracePeriod`.
- `attestVault(_vaultId)` — designated guardian approval toward `guardianThreshold`.
- `claimVault(_vaultId)` — beneficiary claims release metadata once quorum is met.

See [`SPEC.md`](SPEC.md) and [`AGENTS.md`](AGENTS.md) for full protocol specifications.

---

## Vault Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active: createVault()
    Active --> Active: Owner heartbeat()
    Active --> InGracePeriod: Heartbeat interval expires\ntriggerInactivity()
    InGracePeriod --> Active: Owner intervenes / cancels
    InGracePeriod --> Approved: Guardians reach quorum\nattestVault() >= threshold
    Approved --> Claimed: Beneficiary calls claimVault()\n& decrypts payload locally
    Claimed --> [*]
```

---

## Quick Start

### Prerequisites

- **Node.js `>= 18`** and **npm**
- **MongoDB** (local or MongoDB Atlas URI)
- Optional: **Pinata JWT** for live IPFS pinning (falls back to mock IPFS locally) and **Sepolia RPC** for testnet deployment

### 1. Install Dependencies Across All 3 Services

```bash
git clone https://github.com/Rosander0/WalterSafed_maharashtra_round.git
cd WalterSafed_maharashtra_round

npm install --prefix contracts
npm install --prefix server
npm install --prefix client
```

### 2. Configure Environment Files

```bash
cp server/.env.example server/.env
cp contracts/.env.example contracts/.env   # only needed for Sepolia deployment
```

<details>
<summary><strong>Environment Variables Reference</strong> (<code>server/.env</code> &amp; <code>contracts/.env</code>)</summary>

**`server/.env`**

| Variable | Description |
| :--- | :--- |
| `PORT` | Backend API port (default `5000` in `.env.example`) |
| `MONGO_URI` | MongoDB connection string (e.g. `mongodb://localhost:27017/heirloom`) |
| `PINATA_API_KEY`, `PINATA_SECRET_KEY`, `PINATA_JWT` | Optional Pinata credentials for live IPFS pinning |
| `JWT_SECRET` | Secret for backend auth signing |

**`contracts/.env`**

| Variable | Description |
| :--- | :--- |
| `SEPOLIA_RPC_URL` | Sepolia JSON-RPC endpoint (Alchemy / Infura / public RPC) |
| `DEPLOYER_PRIVATE_KEY` | Testnet deployer private key (without `0x` prefix) |
| `ETHERSCAN_API_KEY` | Optional key for contract source verification |

</details>

### 3. Run Locally

```bash
# Terminal 1 — Start Express backend & Sentinel service
npm run dev:server

# Terminal 2 — Start React + Vite frontend (http://localhost:5173)
npm run dev
```

---

## Testing

The root [`package.json`](package.json) exposes all three verification suites:

```bash
npm run test:contracts   # Hardhat smart contract suite (14 tests in contracts/test/HeirloomVault.test.cjs)
npm run test:crypto      # AES-GCM-256 + PBKDF2 crypto verification (4 tests in server/scripts/testCrypto.js)
npm run test:e2e         # 6-stage end-to-end integration suite (server/scripts/testEndToEnd.js)
npm run build            # Production Vite build of client/
```

---

## Project Layout

| Path | Responsibility |
| :--- | :--- |
| `contracts/` | `HeirloomVault.sol` (Solidity `^0.8.20`, OpenZeppelin `ReentrancyGuard`), Hardhat config, Sepolia deploy script, unit tests |
| `server/` | Express 5 REST API, Mongoose `VaultRecord` model, `sentinelService.js` cron scanner, `storageService.js` Pinata/IPFS proxy, `chainService.js`, E2E &amp; crypto test scripts |
| `client/` | React 19 + Vite + Tailwind CSS UI, `WalletContext.jsx`, `useHeirloomVault.js` (Ethers v6), `utils/crypto.js` (Web Crypto API), Owner/Guardian/Beneficiary dashboard components |
| `SPEC.md`, `AGENTS.md`, `DEVSTATE.md` | Protocol specification, architecture guide, and hackathon development log |
