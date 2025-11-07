# Styxy Exchange Backend - Flow Diagrams Documentation

This document provides comprehensive Mermaid diagrams for the Styxy Exchange Backend project, illustrating all major flows, architecture, and interactions.

## Project Overview

Styxy Exchange Backend is a comprehensive blockchain integration platform that provides:
- User profile management with social and Web3 authentication
- Multi-chain wallet creation (Solana & Ethereum) using image-based key generation
- Solana token swaps via Jupiter DEX aggregator
- EVM smart contract interactions (Staking, Governance, Token Vesting)
- Secure private key management using Docker Vault

## Diagram Index

1. **System Architecture** - Overall system design and component relationships
2. **Profile Flow** - User registration, authentication, and profile management
3. **Wallet Flow** - Wallet creation and retrieval with encrypted key storage
4. **Swap Flow** - Solana token swap execution via Jupiter
5. **Staking Flow** - EVM staking contract interactions
6. **Governance Flow** - DAO governance proposal and voting system
7. **Vesting Flow** - Token vesting contract management
8. **Database Schema** - Data models and relationships
9. **Auth & Security Flow** - JWT authentication and encryption mechanisms
10. **API Endpoints Map** - Complete API reference with all endpoints
11. **Deployment Infrastructure** - System deployment and infrastructure
12. **Error Handling Flow** - Request validation and error management

---

## 1. System Architecture Diagram

**File:** `01-system-architecture.mermaid`

### Description
This diagram shows the high-level architecture of the entire backend system, illustrating:
- Client layer (Web & Mobile applications)
- API Gateway (Express Server on port 3000)
- Route handlers for different modules
- Controller layer managing business logic
- Service layer for complex operations
- Authentication middleware (JWT)
- Data storage (MongoDB Atlas & Docker Vault)
- Blockchain integration (Solana & EVM networks)
- Smart contracts (Staking, Governance, Vesting, Token)
- Utility functions

### Key Components
- **Routes**: `/profiles`, `/wallet`, `/swap`, `/staking`, `/governance`, `/vesting`
- **Storage**: MongoDB for user data, Docker Vault for encrypted keys
- **Blockchain**: Solana for swaps, EVM for smart contracts

---

## 2. Profile Flow Diagram

**File:** `02-profile-flow.mermaid`

### Description
Sequence diagram showing three main profile operations:

#### A. Create Profile (POST /profiles)
- Validates request body (email, fullname, speciality, loginType)
- Checks for existing user
- Saves new user profile to MongoDB
- Generates JWT access token (15-minute expiry)
- Returns profile and token

#### B. Get Profile (GET /profiles/:userID)
- Requires Bearer token authentication
- Validates JWT token
- Fetches user profile from MongoDB
- Returns profile data

#### C. Update Profile (PUT /profiles/:userID)
- Requires Bearer token authentication
- Validates all input fields
- Updates profile in MongoDB
- Handles duplicate email errors
- Returns updated profile

### Error Scenarios
- 400: Missing fields, duplicate email
- 401: Missing or invalid token
- 404: Profile not found

---

## 3. Wallet Flow Diagram

**File:** `03-wallet-flow.mermaid`

### Description
Detailed wallet creation and retrieval process:

#### A. Create Wallet (POST /wallet/create)
- Validates 3 uploaded images
- Validates network (Solana/Ethereum)
- Generates seed from image buffers
- Creates wallet keypair based on network
- Encrypts private key using AES-256-CBC
- Stores encrypted key in Docker Vault
- Saves wallet metadata to MongoDB
- Returns wallet address and private key to user

#### B. Get Wallet (GET /wallet/:userID)
- Requires Bearer token authentication
- Retrieves wallet from MongoDB
- Fetches encrypted key from Vault
- Decrypts private key
- Returns wallet and private key

### Security Features
- Image-based seed generation
- AES-256-CBC encryption
- Docker Vault storage
- JWT authentication

---

## 4. Swap Flow Diagram

**File:** `04-swap-flow.mermaid`

### Description
Solana token swap execution via Jupiter DEX:

#### A. Execute Swap (POST /swap)
- Accepts: inputMint, outputMint, amount, action, network, walletAddress
- Retrieves wallet from MongoDB
- Fetches encrypted private key from Vault
- Decrypts private key
- Calls Jupiter Swap service:
  - Gets quote from Jupiter API
  - Retrieves swap instructions
  - Builds transaction
  - Signs transaction
  - Sends to Solana network
- Stores transaction record in MongoDB
- Returns transaction signature

#### B. Fetch Transactions (GET /swap/:walletAddress)
- Requires Bearer token authentication
- Retrieves all transactions for wallet
- Returns transaction array

### Integration
- Jupiter DEX Aggregator for best swap rates
- Solana blockchain for execution
- MongoDB for transaction history

---

## 5. Staking Flow Diagram

**File:** `05-staking-flow.mermaid`

### Description
EVM smart contract interactions for staking:

#### Read Operations
- **Get User Stake Info**: Returns staked amount, rewards, lockup status
- **Get Reward Rate**: Current APR percentage
- **Get Lockup Period**: Minimum staking duration in seconds
- **Get Total Staked**: Total amount staked in contract
- **Get Reward Pool**: Available rewards for distribution

#### User Operations
- **Stake**: Lock tokens in staking contract
  - Validates token balance
  - Returns transaction data for signing
- **Unstake**: Withdraw staked tokens
  - Validates stake amount
  - Checks lockup period
- **Claim Rewards**: Collect earned rewards
  - Validates pending rewards exist

#### Admin Operations (Owner Only)
- **Update APR**: Change reward rate
- **Add Rewards**: Fund reward pool
- **Set Lockup Period**: Change minimum lock duration
- **Emergency Withdraw**: Admin recovery function

### Contract Interaction
- Uses ethers.js for contract calls
- populateTransaction for user-signed txs
- BigInt sanitization for response data

---

## 6. Governance Flow Diagram

**File:** `06-governance-flow.mermaid`

### Description
DAO governance system for proposal creation and voting:

#### Read Operations
- **Get Proposal**: Retrieve proposal details by ID
- **Proposals Count**: Total number of proposals
- **State**: Check proposal status (Pending/Active/Defeated/Succeeded/Executed)
- **Has Voted**: Check if address has voted on proposal
- **Voting Period**: Duration of voting in blocks
- **Proposal Threshold**: Minimum tokens to create proposal
- **Quorum Votes**: Minimum votes for proposal validity

#### Write Operations
- **Propose**: Create new proposal
  - Requires: target, value, data (ABI + function), description
  - Encodes function data
  - Returns transaction data
- **Cast Vote**: Vote on proposal (For/Against/Abstain)
  - Requires: proposalId, support
- **Execute**: Execute passed proposal
  - Only after voting period ends
  - Requires quorum met

### Governance Process
1. User creates proposal with encoded function call
2. Voting period starts (defined by voting blocks)
3. Token holders vote
4. If quorum met and majority approves, proposal can be executed
5. Execute function triggers the encoded action

---

## 7. Vesting Flow Diagram

**File:** `07-vesting-flow.mermaid`

### Description
Token vesting contract for scheduled token releases:

#### Read Operations
- **Get Vesting Info**: Complete vesting details for beneficiary
  - Allocation, released amount, releasable amount, cliff end, revoke status
- **Releasable Amount**: Tokens currently available to claim
- **Get Contract Status**: Overall contract state
  - Paused, configured, balance, total allocation
- **Allocations**: Total allocation for address
- **Released**: Already released tokens
- **Is Cliff Passed**: Check if cliff period ended
- **Get Beneficiaries**: List all beneficiaries

#### Beneficiary Operations
- **Release**: Claim vested tokens
  - Checks cliff period
  - Calculates releasable amount
  - Transfers tokens

#### Admin Operations (Owner Only)
- **Set Beneficiaries**: Configure vesting schedules
  - Arrays of addresses and allocations
- **Fund**: Add tokens to contract
- **Pause/Unpause**: Emergency controls
- **Revoke Beneficiary**: Cancel vesting
- **Unrevoke Beneficiary**: Restore vesting

### Vesting Mechanics
- Cliff period: Initial lock period
- Linear vesting: Gradual release over time
- Admin controls for emergency situations

---

## 8. Database Schema Diagram

**File:** `08-database-schema.mermaid`

### Description
Entity-Relationship diagram showing data models:

#### UserProfile
- **Primary Key**: userID (UUID)
- **Unique**: email
- **Fields**: fullname, speciality, loginType
- **Timestamps**: createdAt, updatedAt

#### Wallet
- **Primary Key**: walletID (UUID)
- **Foreign Key**: userID → UserProfile
- **Unique**: walletAddress
- **Fields**: network, publicKey, isActive
- **Relationship**: One user → Many wallets

#### Transaction
- **Primary Key**: transactionID (UUID)
- **Foreign Key**: walletAddress → Wallet
- **Unique**: signature (blockchain tx hash)
- **Fields**: mintAddress, action, network, status
- **Relationship**: One wallet → Many transactions

#### EncryptedKeys
- **Primary Key**: keyID (UUID)
- **Foreign Key**: userID → UserProfile
- **Fields**: network, encryptedPrivateKey, iv
- **Storage**: Docker Vault (separate from MongoDB)
- **Relationship**: One user → Many keys

### Data Flow
1. User creates profile → UserProfile
2. User creates wallet → Wallet + EncryptedKeys (Vault)
3. User performs swap → Transaction

---

## 9. Authentication & Security Flow

**File:** `09-auth-security-flow.mermaid`

### Description
Comprehensive security mechanisms:

#### JWT Token Generation
- User registers/logs in
- Backend generates JWT with user data
- Token signed with ACCESS_TOKEN_SECRET
- 15-minute expiration
- Returned to client

#### JWT Token Verification
- Client sends token in Authorization header
- Middleware extracts Bearer token
- Verifies signature and expiration
- Returns user data if valid
- Returns 401 if invalid/expired

#### Private Key Encryption
- Generated private key from images
- Create random IV (initialization vector)
- Encrypt with AES-256-CBC
- Use ENCRYPTION_KEY from environment
- Store {iv, encryptedKey} in Vault

#### Private Key Decryption
- Retrieve {iv, encryptedKey} from Vault
- Decrypt with AES-256-CBC using same key
- Return plaintext private key
- Only after JWT authentication

### Security Layers
1. **JWT Authentication**: API access control
2. **AES-256-CBC Encryption**: Private key protection
3. **Docker Vault**: Secure key storage
4. **Environment Variables**: Secret management
5. **Token Expiration**: Automatic timeout

---

## 10. API Endpoints Map

**File:** `10-api-endpoints-map.mermaid`

### Description
Complete API reference organized by module:

#### Profile Management (3 endpoints)
- POST /profiles - Create profile
- GET /profiles/:userID - Get profile
- PUT /profiles/:userID - Update profile

#### Wallet Management (2 endpoints)
- POST /wallet/create - Create wallet
- GET /wallet/:userID - Get wallet

#### Swap/Exchange - Solana (2 endpoints)
- POST /swap - Execute swap
- GET /swap/:walletAddress - Get transactions

#### Staking - EVM (12 endpoints)
**Read (5)**:
- getUserStakeInfo, getRewardRate, getLockupPeriod, getTotalStaked, getRewardPoolBalance

**Write (3)**:
- stake, unstake, claimRewards

**Admin (4)**:
- updateAPR, addRewards, setLockupPeriod, emergencyWithdraw

#### Governance - EVM (10 endpoints)
**Read (7)**:
- getProposal, proposalsCount, state, hasVoted, votingPeriod, proposalThreshold, quorumVotes

**Write (3)**:
- propose, castVote, execute

#### Vesting - EVM (15 endpoints)
**Read (8)**:
- getVestingInfo, releasableAmount, getContractStatus, getBeneficiaries, allocations, released, isCliffPassed, paused

**Write (7)**:
- setBeneficiaries, release, fund, pause, unpause, revokeBeneficiary, unrevokeBeneficiary

**Total**: 44 API endpoints

---

## 11. Deployment Infrastructure

**File:** `11-deployment-infrastructure.mermaid`

### Description
System deployment architecture:

#### External Services
- **MongoDB Atlas**: Cloud database
- **Solana Blockchain**: Mainnet/Devnet
- **EVM Networks**: Ethereum, Polygon, BSC
- **Jupiter Aggregator**: Solana DEX

#### Express Server (Port 3000)
- app.js: Entry point
- Routes → Middleware → Controllers → Services → Utils

#### Docker Environment
- HashiCorp Vault container
- Vault API for key storage
- Orchestrated by docker-compose

#### Environment Variables
- DB_URI: MongoDB connection
- ENCRYPTION_KEY: AES encryption
- ACCESS_TOKEN_SECRET: JWT secret
- RPC_URL: EVM RPC endpoint

#### Smart Contracts
- Staking, Governance, Vesting, Token contracts
- Deployed on EVM networks

#### Deployment Modes
- **Development**: `npm run dev` with Nodemon
- **Production**: `npm start` with Node.js
- **Container**: Docker Compose for Vault

---

## 12. Error Handling Flow

**File:** `12-error-handling-flow.mermaid`

### Description
Request validation and error management:

#### Error Types

**401 Unauthorized**:
- Token missing
- Invalid or expired token

**400 Bad Request**:
- Missing required parameters
- Invalid data types
- Duplicate entries (e.g., email)
- Validation errors
- Transaction failures

**404 Not Found**:
- Resource does not exist
- Private key not found in Vault

**500 Internal Server Error**:
- Database connection failures
- Unexpected errors

#### Error Flow
1. Request received
2. Authentication check (if required)
3. Parameter validation
4. Data type verification
5. Business logic execution
6. Database operations
7. Blockchain interactions
8. Success or error response
9. Error logging to console

#### Validation Checks
- Required parameters present
- Correct data types
- Token validity
- Database availability
- Record existence
- Data uniqueness
- Transaction success

---

## Technology Stack

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB (Mongoose ODM)
- **Authentication**: JWT (jsonwebtoken)

### Blockchain
- **Solana**: @solana/web3.js, Jupiter SDK
- **EVM**: ethers.js v6
- **Networks**: Ethereum, Polygon, BSC, Solana

### Security
- **Encryption**: crypto (AES-256-CBC)
- **Key Storage**: HashiCorp Vault (Docker)
- **Secrets**: dotenv

### Development
- **Dev Server**: Nodemon
- **Containerization**: Docker, Docker Compose
- **API Testing**: Postman collections included

---

## Usage in Project Report

These diagrams can be included in your project report to illustrate:

1. **Architecture Section**: Use diagrams 1, 11
2. **Database Design**: Use diagram 8
3. **API Documentation**: Use diagram 10
4. **Security Implementation**: Use diagram 9
5. **Feature Workflows**: Use diagrams 2-7
6. **Error Handling**: Use diagram 12

All diagrams are in Mermaid format and can be:
- Rendered in Markdown viewers
- Converted to images using mermaid-cli
- Embedded in documentation sites
- Included in GitHub READMEs
- Imported into project reports (PDF/DOCX)

---

## File Naming Convention

- `01-` through `12-`: Numbered for logical order
- Descriptive names for easy identification
- `.mermaid` extension for syntax highlighting

---

## Rendering Diagrams

### Online
- [Mermaid Live Editor](https://mermaid.live)
- GitHub/GitLab (automatic rendering)
- VS Code with Mermaid extension

### CLI
```bash
npm install -g @mermaid-js/mermaid-cli
mmdc -i diagram.mermaid -o diagram.png
```

### Markdown
```markdown
```mermaid
graph TD
    A --> B
```
```

---

## Project Statistics

- **Total API Endpoints**: 44
- **Modules**: 6 (Profile, Wallet, Swap, Staking, Governance, Vesting)
- **Blockchain Networks**: 2 (Solana, EVM)
- **Smart Contracts**: 4 (Staking, Governance, Vesting, Token)
- **Authentication**: JWT with 15-minute expiry
- **Encryption**: AES-256-CBC
- **Database**: MongoDB Atlas (cloud-hosted)
- **Key Storage**: Docker Vault

---

## Notes

- All write operations to smart contracts return transaction data for client-side signing
- JWT tokens expire after 15 minutes for security
- Private keys are never stored unencrypted
- All endpoints include proper error handling with appropriate HTTP status codes
- Blockchain transactions require gas fees paid by users
- Admin functions check owner address before execution

---

## Contact & Support

For questions about these diagrams or the backend implementation, refer to:
- README.md in project root
- Postman collections for API examples
- Smart contract documentation
- Environment variable examples (example.env)
