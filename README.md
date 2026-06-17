# Summit Building Products | Enterprise Salesforce Implementation

This repository outlines the architectural implementation and custom API integrations for the Summit Building Products enterprise ecosystem. 

*(Note: Proprietary business logic, client data, and raw Apex code have been omitted to comply with NDAs. This repository serves as an architectural overview of the systems engineered.)*

## 🏢 System Overview

Summit Building Products required a complete digital transformation of their B2B contractor interactions. The goal was to unify fragmented loyalty programs, streamline rebate claim processing, and manage the complete warranty lifecycle through a single, secure contractor portal.

I led the technical architecture and development of this ecosystem, leveraging Salesforce **Experience Cloud**, **Apex**, and **Lightning Web Components (LWC)**, heavily integrated with custom Python microservices.

---

## 🏗️ Architecture & Data Flow

### 1. The Contractor Portal (Experience Cloud)
- Engineered a role-based access control (RBAC) frontend using **Lightning Web Components (LWC)**.
- Contractors can securely log in to submit warranty claims, view real-time rebate accruals, and manage their loyalty tier status.
- Implemented **DocuSign API** directly within the LWC flows to allow instant digital signatures on warranty and rebate agreements.

### 2. The Transaction Engine (Salesforce Apex)
- **Loyalty & Rebate Management:** Designed complex **Apex Triggers** and Batch jobs to calculate high-volume tier progressions and rebate payouts based on continuous purchase data.
- **Data Processing Engine (DPE):** Utilized Salesforce DPE to handle massive data transformations without hitting governor limits.

### 3. External Integrations (Python/Node.js)
- Built a secure **Python REST API** middleware to ingest massive daily CSV/JSON purchase logs from external ERP systems (e.g., SAP/Oracle) and feed them directly into Salesforce bulk APIs.
- This automated ingestion saved the enterprise an estimated 20+ hours of manual data entry per week and eliminated human error in rebate calculations.

---

## 🛠️ Technical Stack

- **Salesforce:** Apex, Lightning Web Components (LWC), Experience Cloud, SOQL/SOSL, Data Processing Engine (DPE)
- **Backend/Middleware:** Python (FastAPI/Flask), Node.js
- **Integrations:** REST APIs, DocuSign API, Salesforce Bulk API 2.0
- **Infrastructure:** CI/CD via Salesforce SFDX & GitHub Actions

## 🔐 Security & Scale
- Implemented strictly enforced OWD (Organization-Wide Defaults) and Sharing Rules to ensure that contractors can only access their specific company's transactional data.
- Optimized SOQL queries and batch processing to securely handle millions of transaction records per month without triggering CPU timeout limits.
