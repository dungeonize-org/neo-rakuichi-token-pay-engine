Neo Rakuichi Token Pay Engine

Concept:
A Decentralized Bazaar for Knowledge and Art — turning creativity into an adventure.

------------------------------------------------------------

Mission
- Empower creators to sell their worlds directly.
- Use tokens to make trust and value visible.
- Provide an exploratory shopping experience inspired by Dungeonize philosophy.

------------------------------------------------------------

Core Features
1. Walletless Payment Flow
   - Pay with ETH or Polygon (future).
   - No memo or signature required. Works even from exchange wallets.

2. Deterministic Purchase ID Encoding
   - Order IDs are encoded in the last 3 digits of the payment amount.
   - Multiple purchases from the same wallet are supported.

3. NFT as Receipt / Badge
   - Every purchase issues a collectible NFT (example: Dungeonize Token #23).
   - Acts as proof of ownership or an entry pass to special content.

4. Decentralized Delivery
   - Content delivered via Cloudflare R2 or IPFS with encryption.
   - Temporary signed URLs ensure secure access.

------------------------------------------------------------

System Overview
User → Shop Frontend (Vite + Web3.js)
Frontend → Payment Contract / Ethereum Network
Contract → Cloud Run API (Order Check + Webhook)
API → Cloudflare R2 or IPFS Delivery

------------------------------------------------------------

Tech Stack
Frontend: Vite + TypeScript + Ethers.js
Backend: Cloud Run (Node.js / Express + Firebase Optional)
Payment: Ethereum Mainnet / Sepolia Testnet
Storage: Cloudflare R2 / IPFS
Identity: Wallet Signature / Dungeonize Account (optional)

------------------------------------------------------------

Next Steps
- MVP: Order Encoding + ETH Payment Detection
- NFT Receipt Issuance
- DeepDive Messenger Integration
- TCP Tunnel Integration for self-hosted delivery

------------------------------------------------------------

Dungeonize Relation
Dungeonize Bazaar: The economic core.
DeepDive Messenger: Subsurface communication layer.
Dungeon Gate (TCP Tunnel): Secure and sovereign network transport.

------------------------------------------------------------

License / Philosophy
Dungeonize Eth Shop is an experiment in turning knowledge and creation into a dungeon.
A place where anyone can dig into their world, connect through tokens, and meet fellow explorers.
