# ILOS (Immutable Loan Origination System) 🚀

> [!info]+ Welcome to the ILOS Knowledge Vault! **This document leverages advanced Obsidian features for maximum clarity and engagement**  
> 📋 Interactive checklists, 🎨 visual callouts, 📊 dynamic tables, and 🔗 smart linking  
> _See individual callouts for plugin usage tips throughout the document_

## 📑 Table of Contents

- [[#🏛️ system-overview|System Overview]]
- [[#⚙️ workflow-stages|Workflow Stages]]
- [[#🏗️ network-architecture|Network Architecture]]
- [[#💾 data-architecture|Data Architecture]]
- [[#🛠️ technical-stack-bts|Technical Stack (BTS)]]
- [[#📖 complete-user-story|Complete User Story Example]]
- [[#🔧 fabric-features|Fabric Features Utilized]]
- [[#🔒 security--compliance|Security & Compliance]]
- [[#✅ data-verification|Data Verification Strategy]]
- [[#🎯 implementation-practices|Implementation Best Practices]]
- [[#📋 end-to-end-scenario|End-to-End Process Scenario]]

---

## 🏛️ System Overview

> [!abstract]+ Enterprise Blockchain Solution **ILOS** is a comprehensive loan origination system built on **Hyperledger Fabric**  
> 🎯 **Purpose:** Immutable, auditable loan processing across multiple banking divisions  
> 🏢 **Architecture:** Multi-organizational blockchain network with clear separation of duties

### 👥 System Actors

```dataview
TABLE icon, role, responsibility
FROM "actors"
WHERE type = "ILOS-Actor"
```

|Icon|Actor|Role|Primary Function|
|---|---|---|---|
|🏦|**PB**|Personal Banker|Application Submission & Customer Interface|
|📋|**SPU**|Sector Processing Unit|Initial Review & Validation|
|🔍|**COPS**|Central Operations|Verification & Risk Assessment|
|🕵️|**CIU**|Central Investigation Unit|Compliance & Anti-Money Laundering|
|✅|**RRU**|Review & Recommendation Unit|Final Approval Authority|
|💸|**Disbursement**|Disbursement Officer|Fund Release & Payment Processing|
|📊|**Auditor**|Audit Officer|Transaction Monitoring & Compliance|

> [!tip]+ Obsidian Plugin Tip **Enable the Dataview plugin** to auto-generate actor tables from tagged notes  
> Create individual actor pages with `type: ILOS-Actor` frontmatter for dynamic updates

---

## ⚙️ Workflow Stages

> [!workflow]+ Sequential Processing Pipeline Each stage requires specific actor authorization and maintains immutable audit trail

```mermaid
graph LR
    A[🏦 PB<br/>Application] --> B[📋 SPU<br/>Review]
    B --> C[🔍 COPS<br/>Verification]
    C --> D[🕵️ CIU<br/>Compliance]
    D --> E[✅ RRU<br/>Approval]
    E --> F[💸 Disbursement<br/>Release]
    
    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style C fill:#fff3e0
    style D fill:#ffebee
    style E fill:#e8f5e8
    style F fill:#fff8e1
```

### 📈 Process Status Indicators

> [!progress]+ Workflow Progress Tracking
> 
> **Stage 1: Submission** 🏦  
> ░░░░░░░░░░ 0% → **PB submits application**
> 
> **Stage 2: Initial Review** 📋  
> ██░░░░░░░░ 20% → **SPU validates documents**
> 
> **Stage 3: Central Verification** 🔍  
> ████░░░░░░ 40% → **COPS performs risk assessment**
> 
> **Stage 4: Compliance Check** 🕵️  
> ██████░░░░ 60% → **CIU ensures regulatory compliance**
> 
> **Stage 5: Final Approval** ✅  
> ████████░░ 80% → **RRU grants final authorization**
> 
> **Stage 6: Disbursement** 💸  
> ██████████ 100% → **Funds released to customer**

<details> <summary><strong>🔧 Interactive Canvas View</strong></summary>

> [!canvas]+ Visual Workflow Explorer **Open the Canvas plugin and create `ILOS-Workflow.canvas`**
> 
> ```
> Canvas Elements:
> - Node: PB (color: #2196F3, position: 0,0)
> - Node: SPU (color: #9C27B0, position: 200,0)  
> - Node: COPS (color: #FF9800, position: 400,0)
> - Node: CIU (color: #F44336, position: 600,0)
> - Node: RRU (color: #4CAF50, position: 800,0)
> - Node: Disbursement (color: #FFC107, position: 1000,0)
> - Arrows connecting each node sequentially
> ```

</details>

---

## 🏗️ Network Architecture

### 🏢 Organizations Structure

> [!architecture]+ Multi-Org Blockchain Network **7 Organizations** working in concert for secure loan processing

```dataview
TABLE WITHOUT ID
  "🏢 " + organization AS "Organization",
  "👥 " + peers AS "Peers", 
  "🔐 " + ca AS "Certificate Authority",
  role AS "Primary Role"
WHERE type = "ILOS-Org"
```

| 🏢 Organization     | 👥 Peers | 🔐 CA      | Primary Role                      |
| ------------------- | -------- | ---------- | --------------------------------- |
| **OrgPB**           | 2 peers  | CA-PB      | Personal Banking Division         |
| **OrgSPU**          | 2 peers  | CA-SPU     | Sector Processing Unit            |
| **OrgCOPS**         | 2 peers  | CA-COPS    | Central Operations                |
| **OrgCIU**          | 2 peers  | CA-CIU     | Central Investigation Unit        |
| **OrgRRU**          | 2 peers  | CA-RRU     | Review & Recommendation Unit      |
| **OrgDisbursement** | 2 peers  | CA-DISB    | Disbursement Division             |
| **OrgOrderer**      | 3 nodes  | CA-ORDERER | Ordering Service (Raft Consensus) |
|                     |          |            |                                   |

### 🔗 Network Components

<details> <summary><strong>📊 Detailed Component Breakdown</strong></summary>

> [!components]+ Infrastructure Elements
> 
> **🗄️ Consensus Mechanism**
> 
> - **Raft Ordering Service** for Byzantine Fault Tolerance
> - **3 Orderer Nodes** for high availability
> - **Leader Election** for optimal performance
> 
> **💾 State Database Options**
> 
> - **LevelDB**: Default key-value store
> - **CouchDB**: Rich queries and JSON document support
> 
> **📡 Channel Configuration**
> 
> - **Single Channel**: Unified workflow visibility
> - **Multiple Channels**: Enhanced privacy between orgs
> - **Private Data Collections**: Sensitive data sharing

</details>

---

## 💾 Data Architecture

### 🔗 On-Chain Storage (Ledger)

> [!example]+ Minimal On-Chain Data Structure **Only essential workflow data stored on immutable ledger**

```json
{
  "loanId": "LOAN-2024-001",
  "applicantId": "PB001-CUSTOMER-12345", 
  "status": "REVIEWED_BY_SPU",
  "amount": 100000,
  "loanType": "BUSINESS",
  "submissionDate": "2024-01-15T10:30:00Z",
  "lastModified": "2024-01-16T14:20:00Z",
  "currentStage": "SPU_REVIEW",
  "offChainDataHash": "sha256:abc123...",
  "workflow": {
    "submitted": {
      "timestamp": "2024-01-15T10:30:00Z",
      "by": "PB001", 
      "action": "SUBMITTED"
    },
    "spu_reviewed": {
      "timestamp": "2024-01-16T14:20:00Z",
      "by": "SPU001",
      "action": "REVIEWED",
      "decision": "APPROVED"
    }
  },
  "endorsements": ["OrgPB", "OrgSPU"],
  "version": 2
}
```

### 🗃️ Off-Chain Storage (PostgreSQL)

> [!database]+ Secure Relational Data Storage **Comprehensive customer data with privacy protection**

- **🔒 Complete Customer Data** (PII, financial details)
- **📄 Full Application Forms** (detailed loan information)
- **📎 Supporting Documents** (ID proofs, financial statements)
- **📝 Detailed Review Notes** (officer comments and analysis)
- **💬 Internal Communications** (inter-departmental discussions)

### 🔄 API Data Structures

<details> <summary><strong>📋 Go Struct Definitions</strong></summary>

```go
// NTB/ETB Customer Data
type NTBCustomer struct {
    CustomerId      string `json:"customerId"`
    Cnic            string `json:"cnic"`
    Status          string `json:"status"`
    Fullname        string `json:"fullname"`
    DateOfBirth     string `json:"dateOfBirth"`
    Address         string `json:"address"`
    PhoneNumber     string `json:"phoneNumber"`
    Email           string `json:"email"`
    EmploymentInfo  string `json:"employmentInfo"`
    IncomeDetails   string `json:"incomeDetails"`
}

// CIF Data Structure
type CustomerIdType struct {
    CustomerId   string `json:"customer_id"`
    Position     string `json:"position"`
    AccountType  string `json:"account_type"`
    Branch       string `json:"branch"`
    OpeningDate  string `json:"opening_date"`
    Status       string `json:"status"`
}

// Loan Application
type LoanApplication struct {
    LoanId       string  `json:"loanId"`
    CustomerId   string  `json:"customerId"`
    Amount       float64 `json:"amount"`
    Term         int     `json:"term"`
    Purpose      string  `json:"purpose"`
    LoanType     string  `json:"loanType"`
    Status       string  `json:"status"`
    Hash         string  `json:"dataHash"`
}
```

</details>

---

## 🛠️ Technical Stack (BTS)

### 🖥️ Frontend Architecture

> [!frontend]+ Modern Web Application Stack **Role-based interfaces with real-time updates**

**🔐 Authentication & Authorization**

- **Client Certificates** for blockchain identity
- **JWT Tokens** for session management
- **Role-Based Access Control** (RBAC)

**🎨 User Interface Features**

- **📝 Application Submission Forms** (dynamic validation)
- **📁 Document Upload System** (drag-and-drop, progress tracking)
- **📊 Status Tracking Dashboard** (real-time updates)
- **⚡ Review Workflows** (step-by-step guided processes)
- **✅ Approval Dashboards** (batch processing capabilities)
- **📋 Comprehensive Audit Trails** (filterable, searchable history)

### ⚙️ Backend Services

> [!backend]+ Enterprise Service Architecture **Scalable, secure, and maintainable backend systems**

**🔧 Core Technologies**

- **Fabric SDK**: Go/Node.js/Java for blockchain interaction
- **PostgreSQL**: Robust relational database for off-chain data
- **REST API Gateway**: RESTful endpoints for frontend communication
- **SHA-256 Hashing**: Data integrity verification
- **Business Logic Engine**: Validation, transitions, notifications

### 🔗 Blockchain Layer

> [!blockchain]+ Hyperledger Fabric Implementation **Enterprise-grade distributed ledger technology**

**📜 Smart Contracts (Chaincode)**

- **Languages**: Go, Node.js, Java support
- **Lifecycle Management**: Package → Install → Approve → Commit
- **Version Control**: Seamless upgrades and rollbacks

**🤝 Consensus & Ordering**

- **Raft Consensus**: Byzantine Fault Tolerant ordering
- **High Availability**: Multiple orderer nodes
- **Performance Optimization**: Efficient block creation

**💾 State Management**

- **LevelDB**: High-performance key-value storage
- **CouchDB**: Rich query capabilities for complex searches
- **Private Data Collections**: Confidential information sharing

---

## 📖 Complete User Story Example

### 📋 User Story 1: Loan Application Submission

> [!user-story]+ Personal Banker Workflow **Actor**: 🏦 Personal Banker (PB)  
> **Goal**: Submit a new loan application for customer processing

#### 🖥️ Frontend User Experience

> [!steps]+ Step-by-Step Process
> 
> - [ ] **🔐 Secure Login** - PB authenticates with client certificate
> - [ ] **➕ New Application** - Selects "New Loan Application" from dashboard
> - [ ] **📝 Form Completion** - Fills comprehensive application form
> - [ ] **📁 Document Upload** - Attaches required supporting documents
> - [ ] **👀 Review & Validation** - Reviews entered data for accuracy
> - [ ] **🚀 Application Submission** - Submits application to blockchain

#### 🔧 Backend Processing Flow

```go
// Backend validation and blockchain submission
func SubmitApplication(ctx context.Context, loanData LoanApplication) error {
    // 1. Input validation and business rules
    if err := validateLoanApplication(loanData); err != nil {
        return fmt.Errorf("validation failed: %w", err)
    }
    
    // 2. Generate cryptographic hash of complete application
    dataHash := generateSHA256Hash(loanData)
    
    // 3. Create minimal on-chain record
    onChainData := OnChainLoanData{
        LoanId:           loanData.LoanId,
        ApplicantId:      loanData.ApplicantId, 
        Amount:           loanData.Amount,
        Status:           "SUBMITTED",
        OffChainDataHash: dataHash,
        Timestamp:        time.Now().Format(time.RFC3339),
    }
    
    // 4. Submit transaction to Fabric network
    response, err := fabricSDK.InvokeChaincode(
        "ilos-chaincode",
        "SubmitApplication",
        []byte(json.Marshal(onChainData))
    )
    
    if err != nil {
        return fmt.Errorf("blockchain submission failed: %w", err)
    }
    
    // 5. Store complete data off-chain
    return storeOffChainData(loanData)
}
```

#### ⛓️ Smart Contract Logic

<details> <summary><strong>🔗 Chaincode Implementation</strong></summary>

```go
func (s *ILOSContract) SubmitApplication(ctx contractapi.TransactionContextInterface, loanDataJSON string) error {
    // Parse and validate input
    var loanData OnChainLoanData
    if err := json.Unmarshal([]byte(loanDataJSON), &loanData); err != nil {
        return fmt.Errorf("failed to parse loan data: %w", err)
    }
    
    // Business rule validation
    if loanData.Amount <= 0 {
        return fmt.Errorf("loan amount must be positive")
    }
    
    if loanData.LoanId == "" {
        return fmt.Errorf("loan ID is required")
    }
    
    // Check for duplicate loan ID
    existingLoan, err := ctx.GetStub().GetState(loanData.LoanId)
    if err != nil {
        return fmt.Errorf("failed to check existing loan: %w", err)
    }
    if existingLoan != nil {
        return fmt.Errorf("loan ID %s already exists", loanData.LoanId)
    }
    
    // Verify submitter identity
    clientMSPID, err := ctx.GetClientIdentity().GetMSPID()
    if err != nil {
        return fmt.Errorf("failed to get client MSP ID: %w", err)
    }
    if clientMSPID != "OrgPBMSP" {
        return fmt.Errorf("only Personal Bankers can submit applications")
    }
    
    // Set workflow metadata
    loanData.Status = "SUBMITTED"
    loanData.SubmissionDate = time.Now().Format(time.RFC3339)
    loanData.LastModified = loanData.SubmissionDate
    loanData.Version = 1
    
    // Store to ledger
    loanJSON, err := json.Marshal(loanData)
    if err != nil {
        return fmt.Errorf("failed to marshal loan data: %w", err)
    }
    
    return ctx.GetStub().PutState(loanData.LoanId, loanJSON)
}
```

</details>

#### 🔐 Endorsement Policy

> [!policy]+ Transaction Endorsement Requirements **Policy**: `"OR('OrgPB.peer')"`  
> **Requirement**: Only Personal Banking organization peer must endorse submission  
> **Security**: Ensures only authorized PB staff can submit applications

#### 💾 Ledger Storage Result

```json
{
  "loanId": "LOAN-2024-001",
  "applicantId": "PB001-CUSTOMER-12345",
  "amount": 100000,
  "loanType": "BUSINESS", 
  "status": "SUBMITTED",
  "submissionDate": "2024-01-15T10:30:00Z",
  "lastModified": "2024-01-15T10:30:00Z",
  "offChainDataHash": "sha256:abc123...",
  "submittedBy": "pb-user-001",
  "version": 1,
  "workflow": {
    "submitted": {
      "timestamp": "2024-01-15T10:30:00Z",
      "actor": "pb-user-001",
      "action": "SUBMITTED",
      "mspId": "OrgPBMSP"
    }
  }
}
```

---

## 🔧 Fabric Features Utilized

### 🔄 Advanced Blockchain Capabilities

> [!features]+ Enterprise Blockchain Feature Set **Leveraging Hyperledger Fabric's full potential for loan origination**

#### 📦 Chaincode Lifecycle Management

> [!lifecycle]+ Controlled Smart Contract Deployment
> 
> **📋 Deployment Process**
> 
> 1. **Package** → Create chaincode package
> 2. **Install** → Deploy to peer nodes
> 3. **Approve** → Organization-level approval
> 4. **Commit** → Network-wide activation
> 
> **🔄 Version Management**
> 
> - Seamless upgrades without downtime
> - Rollback capabilities for issues
> - Multi-organization approval process

#### 🔒 Private Data Collections

> [!private-data]+ Confidential Information Sharing **Selective data sharing between specific organizations**
> 
> ```json
> {
>   "name": "loan-details-collection",
>   "policy": "OR('OrgPB.member', 'OrgSPU.member', 'OrgCOPS.member')",
>   "requiredPeerCount": 1,
>   "maxPeerCount": 2,
>   "blockToLive": 1000000
> }
> ```

#### 🆔 Identity & Access Management

<details> <summary><strong>🔐 MSP-Based Security Model</strong></summary>

> [!security]+ Multi-Layered Access Control
> 
> **🏛️ Certificate Authority Hierarchy**
> 
> - **Root CA** → **Intermediate CA** → **End-entity Certificates**
> - Each organization maintains independent MSP
> - Role-based certificates (admin, peer, client)
> 
> **🎯 Attribute-Based Access Control (ABAC)**
> 
> - Certificate attributes define user roles
> - Smart contract enforces role-based permissions
> - Fine-grained access control per function

</details>

#### 📡 Event Services & Monitoring

> [!events]+ Real-Time System Monitoring
> 
> **⚡ Chaincode Events**
> 
> - Application status changes
> - Approval notifications
> - Error conditions
> 
> **📊 Block Events**
> 
> - Complete transaction history
> - Audit trail maintenance
> - Compliance monitoring
> 
> **🔍 Filtered Block Events**
> 
> - Lightweight client updates
> - Reduced bandwidth usage
> - Selective event filtering

---

## 🔒 Security & Compliance

### 🆔 Identity Management Framework

> [!security]+ Multi-Layered Security Architecture **Bank-grade security with regulatory compliance**

#### 🔐 Certificate Authority Structure

```mermaid
graph TD
    A[🏛️ Root CA] --> B[🏢 Intermediate CA - OrgPB]
    A --> C[🏢 Intermediate CA - OrgSPU] 
    A --> D[🏢 Intermediate CA - OrgCOPS]
    A --> E[🏢 Intermediate CA - OrgCIU]
    A --> F[🏢 Intermediate CA - OrgRRU]
    A --> G[🏢 Intermediate CA - OrgDISB]
    
    B --> H[👤 End-Entity Certs<br/>PB Users]
    C --> I[👤 End-Entity Certs<br/>SPU Users]
    D --> J[👤 End-Entity Certs<br/>COPS Users]
    
    style A fill:#ff6b6b
    style B fill:#4ecdc4
    style C fill:#45b7d1
    style D fill:#96ceb4
```

#### 🛡️ Privacy Protection Mechanisms

> [!privacy]+ Data Protection Compliance
> 
> **🔒 PII Protection Strategy**
> 
> - **Off-Chain Storage**: Personal data in secure PostgreSQL
> - **Hash Verification**: Maintain integrity without exposure
> - **Private Data Collections**: Sensitive workflow data protection
> - **Right to Erasure**: Compliance with data protection regulations
> 
> **🔐 Encryption Standards**
> 
> - **TLS 1.3**: All network communications
> - **AES-256**: Database encryption at rest
> - **SHA-256**: Data integrity hashing
> - **ECDSA**: Digital signatures for transactions

### 📊 Comprehensive Audit Trail

> [!audit]+ Immutable Transaction History **Complete regulatory compliance and forensic capabilities**

#### 🔍 Audit Capabilities

|Audit Type|Scope|Retention|Access Control|
|---|---|---|---|
|**🔗 Blockchain Audit**|All state changes|Permanent|Multi-org visibility|
|**📊 Transaction Metadata**|Who, what, when|Permanent|Role-based access|
|**🔍 Rich Query Audit**|Complex searches|Configurable|CouchDB integration|
|**📈 Performance Metrics**|System health|90 days|Admin only|

<details> <summary><strong>📋 Sample Audit Query</strong></summary>

```json
{
  "selector": {
    "status": "DISBURSED",
    "amount": {"$gt": 50000},
    "workflow.disbursed.timestamp": {
      "$gte": "2024-01-01T00:00:00Z",
      "$lt": "2024-12-31T23:59:59Z"
    }
  },
  "fields": ["loanId", "amount", "workflow"],
  "sort": [{"workflow.disbursed.timestamp": "desc"}]
}
```

</details>

---

## ✅ Data Verification Strategy

### 🔍 Multi-Layer Validation Framework

> [!verification]+ Comprehensive Data Integrity **Smart contract and backend validation for bulletproof security**

#### ⛓️ Smart Contract Verification

> [!contract-validation]+ Blockchain-Level Security
> 
> **✅ Input Validation Checklist**
> 
> - [ ] **Required Fields**: All mandatory data present
> - [ ] **Data Types**: Correct format and structure
> - [ ] **Value Ranges**: Amounts within acceptable limits
> - [ ] **Business Rules**: Workflow state transitions
> - [ ] **Hash Verification**: Off-chain data integrity
> - [ ] **Access Control**: Caller identity and permissions

#### 🖥️ Backend Verification

> [!backend-validation]+ Application-Level Security
> 
> **🔒 Data Integrity Checks**
> 
> 1. **Hash Generation**: SHA-256 of complete records
> 2. **Hash Verification**: Compare stored vs. computed hashes
> 3. **Business Logic**: Complex validations before blockchain
> 4. **External Integration**: CIF, NTB/ETB system verification
> 5. **Regulatory Compliance**: AML, KYC requirement checks

### 🔄 Verification Flow Example

```mermaid
sequenceDiagram
    participant Frontend
    participant Backend  
    participant Blockchain
    participant Database
    
    Frontend->>Backend: Submit Application
    Backend->>Backend: Validate Input
    Backend->>Database: Check External Systems
    Backend->>Backend: Generate Hash
    Backend->>Blockchain: Submit Transaction
    Blockchain->>Blockchain: Smart Contract Validation
    Blockchain->>Backend: Transaction Response
    Backend->>Database: Store Off-Chain Data
    Backend->>Frontend: Confirmation
```

---

## 🎯 Implementation Best Practices

### 📊 On-Chain vs Off-Chain Decision Matrix

> [!best-practices]+ Optimal Data Distribution Strategy **Maximize blockchain benefits while ensuring performance and privacy**

|Data Category|🔗 On-Chain|🗃️ Off-Chain|🔒 Private Collection|🔐 Hash on Ledger|
|---|---|---|---|---|
|**Loan ID**|✅ Yes|✅ Yes|❌ No|❌ No|
|**Customer ID**|✅ Yes|✅ Yes|⚠️ Maybe|❌ No|
|**Full Customer Data**|❌ No|✅ Yes|⚠️ Maybe|✅ Yes|
|**Loan Details**|⚠️ Minimal|✅ Yes|⚠️ Maybe|✅ Yes|
|**Workflow Status**|✅ Yes|✅ Yes|❌ No|❌ No|
|**Document Hashes**|✅ Yes|✅ Yes|❌ No|❌ No|
|**Document Files**|❌ No|✅ Yes|⚠️ Maybe|✅ Yes|
|**Review Notes**|❌ No|✅ Yes|✅ Yes|✅ Yes|

### ⚡ Performance Optimization Strategies

> [!performance]+ Enterprise-Scale Optimization
> 
> **🚀 Transaction Optimization**
> 
> - **Batch Processing**: Multiple operations in single transaction
> - **Composite Keys**: Efficient range queries and indexing
> - **State Pruning**: Archive historical data for performance
> - **Connection Pooling**: Reuse blockchain connections
> 
> **📈 Query Optimization**
> 
> - **CouchDB Indexing**: Optimize frequent query patterns
> - **Pagination**: Handle large result sets efficiently
> - **Caching**: Redis for frequently accessed data
> - **Async Processing**: Non-blocking operation handling

### 🔄 Error Handling & Recovery

<details> <summary><strong>🛠️ Comprehensive Error Management</strong></summary>

> [!error-handling]+ Robust Failure Recovery
> 
> **⚠️ Transaction Validation**
> 
> - Pre-submission validation to catch errors early
> - Input sanitization and business rule enforcement
> - Clear error messages for user guidance
> 
> **🔄 Retry Mechanisms**
> 
> - Exponential backoff for network failures
> - Circuit breaker pattern for service protection
> - Dead letter queue for failed transactions
> 
> **↩️ Rollback Procedures**
> 
> - Compensating transactions for complex workflows
> - State reconciliation across systems
> - Audit trail for all corrective actions

</details>

---

## 📋 End-to-End Process Scenario

> [!scenario]+ Complete ILOS Workflow Demonstration **From application submission to fund disbursement - every step documented**

### 🎬 Process Overview

```mermaid
gantt
    title ILOS Loan Processing Timeline
    dateFormat YYYY-MM-DD
    section Application
    PB Submission    :active, pb, 2024-01-15, 1d
    section Review
    SPU Review       :spu, after pb, 2d
    COPS Verification :cops, after spu, 1d
    CIU Compliance   :ciu, after cops, 3d
    section Approval
    RRU Final Review :rru, after ciu, 2d
    Disbursement     :disb, after rru, 1d
```

### 📊 Comprehensive Process Summary

|🎭 Stage|👤 Actor|🖥️ Frontend Feature|🔗 API Endpoint|⛓️ SDK Function|📜 Contract Logic|🔐 Endorsement Policy|💾 Ledger Update|
|---|---|---|---|---|---|---|---|
|**📝 Submission**|🏦 PB|Form, Dashboard|`POST /loan-apps`|`SubmitApplication`|PB role, validate|`OrgPB.peer`|Minimal + hash|
|**📋 Review**|📋 SPU|Review, Notes|`POST /loan-apps/:id/review`|`ReviewBySPU`|SPU role, status check|`OrgSPU.peer`|Review details|
|**🔍 Verification**|🔍 COPS|Approve, Notes|`POST /loan-apps/:id/cops-approve`|`ApproveByCOPS`|COPS role, status check|`OrgCOPS.peer`|COPS details|
|**🕵️ Compliance**|🕵️ CIU|Clear, Notes|`POST /loan-apps/:id/ciu-clear`|`ClearByCIU`|CIU role, status check|`OrgCIU.peer`|CIU details|
|**✅ Approval**|✅ RRU|Approve, Notes|`POST /loan-apps/:id/rru-approve`|`ApproveByRRU`|RRU role, status check|`OrgRRU.peer`|RRU details|
|**💸 Disbursement**|💸 DISB|Disburse, Amount|`POST /loan-apps/:id/disburse`|`DisburseFunds`|DISB role, status check|`OrgDISB.peer`||