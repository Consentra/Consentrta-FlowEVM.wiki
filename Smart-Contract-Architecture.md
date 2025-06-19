# 🧠 Smart Contract Architecture

This page summarizes the key smart contracts powering **Consentra** — a decentralized governance platform built on Flow EVM.

All contracts are located in `/src/contracts`.

---

## 🧱 Core Contracts

### 🏗️ DAOFactory.sol
- Deploys new DAOs
- Tracks DAO ownership per user
- Functions: `createDAO()`, `getDAOs()`

### 📜 DAOProposal.sol
- Allows proposal creation and retrieval
- Stores metadata (title, description)
- Functions: `createProposal()`, `getProposal()`

### 🗳️ DAOVoting.sol
- Enables one-person-one-vote governance
- Tracks votes and results
- Functions: `vote()`, `hasVoted()`, `getVoteResult()`

### 🧾 IdentityNFT.sol
- Issues non-transferable NFTs for verified identity
- Ensures sybil-resistance
- Functions: `mint()`, `hasSoulbound()`

### ⚙️ DaisyAgentController.sol
- Manages AI agent (Daisy) preferences per user
- Allows enabling/disabling agent per DAO
- Functions: `setPreferences()`, `enableAgent()`, `disableAgent()`

---

## 🔐 Security Notes
- Voting is identity-based via Soulbound NFTs
- Agent (Daisy) is fully controlled by users
- Contracts are not upgradeable yet

---

For detailed code, visit:  
🔗 [Consentra Smart Contracts on GitHub](https://github.com/Consentra/Consentrta-FlowEVM/tree/main/src/contracts)