# 🏛️ DAO & Proposal System (Consentra)

Consentra empowers communities to create, manage, and govern decentralized autonomous organizations (DAOs) across Flow EVM and other EVM-compatible networks. This document outlines how DAO creation, proposal lifecycle, and voting mechanisms work inside the platform.

---

## 🧱 DAO Creation

Consentra allows users to create DAOs through a simple, guided interface or smart contract interaction.

### ✅ Features:
- **Cross-chain support**: Flow EVM, Soneium, Rootstock, and more
- **Token-based or standard governance**: Select voting model
- **Custom metadata**: DAO name, description, category
- **Smart contract-backed**: Each DAO is deployed with an on-chain governance module

### 🧾 Requirements:
- MetaMask authentication
- Basic DAO configuration (name, voting rules, token or non-token model)

---

## 📜 Proposal Lifecycle

Proposals are the core of DAO governance. They can be created, discussed, and voted on through the Consentra interface or directly on-chain.

### 🔄 Lifecycle Stages:
1. **Drafting**: Proposal is composed with title, description, and optional parameters
2. **Submission**: Uploaded to the DAO and indexed
3. **Summarization**: Ethra (AI agent) generates a human-readable summary
4. **Voting**: Voting begins after a defined start time
5. **Outcome & Execution**: Results are calculated and proposal is finalized

---

## 🧠 AI-Enhanced Governance

### 🤖 Ethra – The AI Assistant
- Summarizes proposals using Mistral AI
- Offers key highlights and impact points
- Enables natural language understanding for all users

### 🤖 Daisy – The AI Voting Agent
- Can vote on proposals based on user-defined preferences
- Uses rules like “Always vote yes if environmental impact is positive”
- Fully controllable and auditable by users

---

## 🗳️ Voting Mechanisms

Consentra supports multiple voting systems:

### ✅ Token-Based Voting
- Weight determined by number of governance tokens held
- Compatible with ERC-20 contracts on supported chains

### ✅ Standard Voting (One-person-one-vote)
- Enabled by **Soulbound NFTs**
- Sybil-resistant identity model: one verified identity = one vote

### 🔐 Voting Transparency
- All votes are publicly viewable on-chain
- AI-voted decisions are logged with rationale

---

## 🔒 Proposal Rules & Controls

- **Proposal types**: Text, executable, funding, and parameter change
- **Quorum**: Set minimum % of participation required
- **Duration**: Define start and end times
- **Override**: Users can override Daisy's vote at any time

---

## 🧾 Example Use Case

> A DAO for an environmental initiative creates a proposal to allocate 10,000 tokens to tree planting efforts.  
> Ethra summarizes the benefits and risks.  
> Daisy votes in favor on behalf of users whose preferences align with environmental priorities.  
> Final result is recorded on Flow EVM, with 86% voting "Yes".

---

## 📎 Related Docs
- [Smart Contract Architecture](https://github.com/Consentra/Consentrta-FlowEVM/wiki/Smart-Contracts)
- [AI Agent Control](https://github.com/Consentra/Consentrta-FlowEVM/wiki/AI-Agent-System)
- [Soulbound Identity System](https://github.com/Consentra/Consentrta-FlowEVM/wiki/Soulbound-NFT-Verification)

---

## 🙌 Contribute

This system is evolving. If you’d like to propose improvements or enhancements to DAO logic, feel free to [open an issue](https://github.com/Consentra/Consentrta-FlowEVM/issues) or submit a pull request.

---

**Made with ❤️ by the Consentra Team**