# BR 100 – Business Requirement Document
## Oracle E-Business Suite (EBS) – Purchasing Module Setups

---

| Field | Details |
|---|---|
| **Document Version** | 0.1 (Draft) |
| **Project Name** | |
| **Client / Organization** | |
| **Prepared By** | |
| **Reviewed By** | |
| **Approved By** | |
| **Date Prepared** | |
| **Date Reviewed** | |
| **Date Approved** | |
| **Oracle EBS Release** | R12.x |
| **Module** | Oracle Purchasing (PO) |

---

## Revision History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | | | Initial draft |

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Scope](#2-scope)
3. [Organization Structure](#3-organization-structure)
4. [Purchasing Options and Controls](#4-purchasing-options-and-controls)
5. [Document Numbering](#5-document-numbering)
6. [Approval Hierarchies (AME)](#6-approval-hierarchies-ame)
7. [Buyers Setup](#7-buyers-setup)
8. [Supplier Setups](#8-supplier-setups)
9. [Items and Categories](#9-items-and-categories)
10. [Purchasing Lookup Codes](#10-purchasing-lookup-codes)
11. [Receiving Options](#11-receiving-options)
12. [Accrual Options](#12-accrual-options)
13. [Procurement Cards](#13-procurement-cards)
14. [Sourcing Rules and Approved Supplier Lists](#14-sourcing-rules-and-approved-supplier-lists)
15. [Financial Options](#15-financial-options)
16. [Security and Access Controls](#16-security-and-access-controls)
17. [Reports and Printing](#17-reports-and-printing)
18. [Open Issues](#18-open-issues)
19. [Appendices](#19-appendices)

---

## 1. Introduction

### 1.1 Purpose

This document describes the setup and configuration requirements for the Oracle E-Business Suite Purchasing (PO) module for **[Client / Organization Name]**. It serves as the primary reference for the implementation team to configure the system in alignment with business requirements.

### 1.2 Background

> _Provide a brief overview of the client's business, existing procurement processes, and the drivers for implementing Oracle EBS Purchasing._

### 1.3 Objectives

- Configure Oracle EBS Purchasing to support the organization's procure-to-pay process.
- Ensure compliance with internal policies and external regulatory requirements.
- Enable efficient purchase order creation, approval, and tracking.

### 1.4 Assumptions

- Oracle EBS Release 12.x is already installed.
- General Ledger, Accounts Payable, and Inventory modules are (or will be) configured.
- The Chart of Accounts has been finalized.

### 1.5 Dependencies

| Dependency | Module / Team | Notes |
|---|---|---|
| Chart of Accounts | GL | Required for account distributions |
| Supplier Master | AP | Shared supplier base with AP |
| Inventory Organizations | INV | Required for inventory-based POs |
| HR Organizations | HRMS | Required for operating unit setup |

---

## 2. Scope

### 2.1 In Scope

- Oracle Purchasing module setup and configuration.
- Integration points with Accounts Payable, General Ledger, and Inventory.
- Approval workflow configuration via AME (Approval Management Engine).

### 2.2 Out of Scope

- Oracle iSupplier Portal setup.
- Oracle iProcurement setup.
- Custom development and extensions (covered in MD-series documents).

---

## 3. Organization Structure

### 3.1 Operating Units

| Operating Unit Name | Legal Entity | Set of Books / Ledger | Business Purpose |
|---|---|---|---|
| | | | |
| | | | |

### 3.2 Inventory Organizations (if applicable)

| Inventory Org Name | Short Code | Operating Unit | Type (Item Master / Warehouse) |
|---|---|---|---|
| | | | |

### 3.3 Business Groups

| Business Group Name | Associated Operating Units |
|---|---|
| | |

---

## 4. Purchasing Options and Controls

**Navigation:** _Purchasing > Setup > Organizations > Purchasing Options_

### 4.1 Default Options

| Parameter | Value | Notes |
|---|---|---|
| Default PO Type | Standard Purchase Order | |
| Default Quotation Type | | |
| Enforce Vendor Hold | Yes / No | |
| Enforce Buyer Name | Yes / No | |
| Default Document Access Level | Document / Operating Unit / Public | |
| RFQ Required | Yes / No | |
| Receipt Routing | Standard Receipt / Direct Delivery / Inspection Required | |
| Accrue on Receipt | Yes / No | |
| Allow Item Description Update | Yes / No | |

### 4.2 Control Options

| Parameter | Value | Notes |
|---|---|---|
| Price Tolerance % | | Maximum % price deviation on invoice match |
| Quantity Tolerance % | | |
| Currency Conversion Rate Type | Corporate / Spot / User | |
| Notify if Expected Receipt Date Overdue | Yes / No | |
| Notify if Blanket PO Amount Exceeded | Yes / No | |

---

## 5. Document Numbering

**Navigation:** _Purchasing > Setup > Organizations > Purchasing Options > Document Numbering_

| Document Type | Numbering Method | Prefix | Starting Number | Notes |
|---|---|---|---|---|
| Purchase Order | Automatic / Manual | | | |
| Purchase Agreement (BPA) | Automatic / Manual | | | |
| Contract Purchase Agreement | Automatic / Manual | | | |
| Quotation | Automatic / Manual | | | |
| RFQ | Automatic / Manual | | | |
| Receipt | Automatic / Manual | | | |

---

## 6. Approval Hierarchies (AME)

**Navigation:** _AME > Transaction Types > Oracle Purchasing_

### 6.1 Transaction Types

| Transaction Type | Description |
|---|---|
| Oracle Purchasing (PO) | Standard and blanket purchase orders |
| Oracle Purchasing (Releases) | Blanket PO releases |
| Oracle Purchasing (Requisitions) | Internal and purchase requisitions |

### 6.2 Approval Rules

| Rule Name | Condition | Action (Approver Type) | Notes |
|---|---|---|---|
| | Amount ≥ | Line Manager | |
| | Amount ≥ | Job Level Supervisor | |
| | Category = | Category-specific approver | |

### 6.3 Approval Groups (Position-Based, if applicable)

| Approval Group Name | Document Type | Amount Limit | Account Range | Notes |
|---|---|---|---|---|
| | | | | |

### 6.4 Approval Assignments

| Position / Job | Approval Group | Operating Unit | Notes |
|---|---|---|---|
| | | | |

---

## 7. Buyers Setup

**Navigation:** _Purchasing > Setup > Personnel > Buyers_

| Buyer Name | Employee Name | Default Category | Category Sets | Notes |
|---|---|---|---|---|
| | | | | |

---

## 8. Supplier Setups

### 8.1 Supplier Import / Migration Strategy

> _Describe whether suppliers are being migrated from a legacy system or entered manually. Reference the data migration document (CV.040) as applicable._

### 8.2 Supplier Numbering

| Method | Starting Number | Notes |
|---|---|---|
| Automatic / Manual | | |

### 8.3 Standard Payment Terms

| Terms Name | Description | Days | Discount % | Notes |
|---|---|---|---|---|
| | | | | |

### 8.4 Supplier Hold Reasons

| Hold Name | Description |
|---|---|
| | |

---

## 9. Items and Categories

### 9.1 Category Structure

| Category Set Name | Controlled By | Default Category | Structure / Flexfield | Notes |
|---|---|---|---|---|
| | | | | |

### 9.2 Purchasing Category Codes

| Category Code | Description | Unit of Measure | Notes |
|---|---|---|---|
| | | | |

### 9.3 Unit of Measure Classes

| UOM Class | Base UOM | Description |
|---|---|---|
| | | |

---

## 10. Purchasing Lookup Codes

**Navigation:** _Purchasing > Setup > Lookups_

| Lookup Type | Code | Meaning | Description |
|---|---|---|---|
| FOB | | | |
| FREIGHT TERMS | | | |
| HAZARD CLASS | | | |
| UN NUMBER | | | |
| PRICE TYPE | | | |

---

## 11. Receiving Options

**Navigation:** _Purchasing > Setup > Organizations > Receiving Options_

| Parameter | Value | Notes |
|---|---|---|
| Enforce Ship-to Location | Yes / No / Warning | |
| Enforce Routing | Yes / No / Warning | |
| Allow Substitute Receipts | Yes / No | |
| Allow Unordered Receipts | Yes / No | |
| Allow Express Transactions | Yes / No | |
| Receipt Date Exception | None / Warning / Reject | |
| Days Early Receipt Allowed | | |
| Days Late Receipt Allowed | | |
| Over-Receipt Quantity Tolerance % | | |
| Over-Receipt Action | None / Warning / Reject | |
| QA Inspection Required | Yes / No | |

---

## 12. Accrual Options

**Navigation:** _Purchasing > Setup > Organizations > Purchasing Options > Accrual_

| Parameter | Value | Notes |
|---|---|---|
| Accrue on Receipt | Yes / No | |
| Accrue Expense Items | Always / Period End | |
| Accrue Inventory Items | Always | Typically always for inventory |
| Default Accrual Account | | Chart of Accounts segment values |
| Period-End Accrual Account | | |

---

## 13. Procurement Cards

**Navigation:** _Purchasing > Setup > Procurement Cards_

| Parameter | Value | Notes |
|---|---|---|
| Procurement Card Integration Enabled | Yes / No | |
| Card Issuer (Supplier) | | |
| Transaction Upload Method | | |
| Validation Sets | | |

---

## 14. Sourcing Rules and Approved Supplier Lists

### 14.1 Sourcing Rules

| Sourcing Rule Name | Type (Purchasing / Transfer) | Effective Dates | Notes |
|---|---|---|---|
| | | | |

### 14.2 Approved Supplier List (ASL)

| Item / Category | Supplier Name | Supplier Site | Status (Approved / Restricted / Debarred) | Notes |
|---|---|---|---|---|
| | | | | |

---

## 15. Financial Options

**Navigation:** _Payables > Setup > Options > Financial Options_

| Parameter | Value | Notes |
|---|---|---|
| Liability Account | | Shared with AP |
| Pre-Payment Account | | |
| Future Dated Payment Account | | |
| Discount Taken Account | | |
| Purchase Price Variance Account | | |
| Invoice Price Variance Account | | |
| Inventory AP Accrual Account | | |

---

## 16. Security and Access Controls

### 16.1 Responsibilities and Menu Access

| Responsibility Name | Menu | Data Access Set | Notes |
|---|---|---|---|
| Purchasing Superuser | | All Orgs | |
| Purchasing Manager | | Restricted Org | |
| Buyer | | Restricted Org | |
| Receiving Clerk | | | |

### 16.2 Document Security Levels

| Document Type | Security Level | Notes |
|---|---|---|
| Purchase Order | Document / Operating Unit / Public | |
| Purchase Agreement | | |
| Requisition | | |

### 16.3 Profile Options

| Profile Option | Level (Site/Resp/User) | Value | Notes |
|---|---|---|---|
| PO: Allow Requisition Approval | | Yes / No | |
| PO: Display the Approve Button | | Yes / No | |
| PO: Legal Requirements | | | |
| PO: Default Encumbrance Type | | | |
| MO: Default Operating Unit | | | |
| MO: Security Profile | | | |
| HR: Security Profile | | | |

---

## 17. Reports and Printing

### 17.1 Purchase Order Print Format

| Parameter | Value | Notes |
|---|---|---|
| PO Output Format | PDF / RTF | |
| Fax / Email Enabled | Yes / No | |
| Default Printer | | |
| Buyer Signature Required | Yes / No | |

### 17.2 Standard Reports

| Report Name | Frequency | Distribution | Notes |
|---|---|---|---|
| Purchase Order Detail Report | | | |
| Open Purchase Orders Report | Monthly | | |
| Purchasing Activity Register | | | |
| Receiving Transactions Register | | | |
| Accrual Reconciliation Report | Month-End | | |

---

## 18. Open Issues

| Issue # | Date Raised | Description | Owner | Target Resolution Date | Status | Resolution |
|---|---|---|---|---|---|---|
| 001 | | | | | Open | |
| 002 | | | | | Open | |

---

## 19. Appendices

### Appendix A – Glossary

| Term | Definition |
|---|---|
| AME | Approval Management Engine – Oracle's rules-based approval workflow engine |
| ASL | Approved Supplier List – list of pre-approved suppliers for specific items or categories |
| BPA | Blanket Purchase Agreement – a long-term agreement with a supplier for recurring purchases |
| PO | Purchase Order |
| RFQ | Request for Quotation |
| UOM | Unit of Measure |

### Appendix B – Related Documents

| Document ID | Document Name | Description |
|---|---|---|
| BR.010 | Business Process Inventory | High-level list of business processes in scope |
| RD.020 | Business Process Summary | As-is process documentation |
| RD.050 | Future Business Process Design | To-be process documentation |
| CV.040 | Conversion Data Mapping | Data migration mapping for suppliers, items, etc. |
| MD.050 | Application Extensions | Custom development specifications |
| TE.040 | Unit Test Scripts | Test scripts for setup validation |

### Appendix C – Sign-Off

| Role | Name | Signature | Date |
|---|---|---|---|
| Client Project Manager | | | |
| Functional Lead | | | |
| Technical Lead | | | |
| Oracle Consultant | | | |

---

*End of Document*
