# Invoice Financing Platform

**A Daml sample project demonstrating tokenless real-world invoice financing workflows.**

This project models a complete invoice financing lifecycle using Daml, including invoice creation, financing offers, agreement formation, and repayment closure. It demonstrates how Daml's ledger model provides strong guarantees for financial workflows.

---

## Project Overview

This is a **sample/reference implementation** of an invoice financing platform built with [Daml](https://www.daml.com/). It demonstrates how Daml's ledger model can enforce business rules for real-world finance workflows without requiring tokens or cryptocurrencies.

### What This Project Models

- A **Supplier** issues an invoice to a **Debtor**
- The **Supplier** seeks early financing from a **Financier**
- The **Financier** offers to pay the invoice amount upfront (minus a fee)
- When the **Debtor** pays, the financing lifecycle closes

### What This Project Is Not

- A production financial system
- A token/cryptocurrency project
- A complete banking or compliance solution

---

## Business Problem

Invoice financing (also called factoring or supply chain finance) allows businesses to receive early payment on outstanding invoices. The challenge is ensuring:

1. **Single financing**: An invoice should not be financed by multiple parties simultaneously
2. **Clear obligations**: All parties must understand their rights and obligations
3. **Auditability**: Every state change should be traceable
4. **Authorization**: Only authorized parties can take specific actions

Traditional systems solve these with databases, application logic, and manual processes. This project demonstrates how Daml's ledger model can encode these rules directly.

---

## Why Daml Fits This Use Case

| Requirement | Daml Solution |
|-------------|---------------|
| Single financing per invoice | Contract key uniqueness prevents duplicate agreements |
| Multi-party visibility | Signatory/observer model controls who sees what |
| Auditability | Daml ledger is an immutable record of all actions |
| Authorization | Choice controllers enforce who can do what |
| State transitions | Templates encode valid lifecycle states |

Daml's ledger model naturally captures the **obligations and visibility** that define invoice financing, without requiring a custom database schema or application-layer enforcement of business rules.

---

## Parties and Roles

| Party | Role | Description |
|-------|------|-------------|
| **Supplier** | Invoice Creator | Issues invoices to Debtors, seeks financing, receives early payment |
| **Financier** | Lender | Pays invoices early, charges a fee, receives repayment |
| **Debtor** | Account Debtor | Owes the invoice amount, pays to settle the obligation |

---

## Contract Model

### Core Templates

```
Model/Types.daml       - Shared domain types (InvoiceId, Amount, Status, etc.)
Model/Invoice.daml     - The invoice contract
Model/FinancingOffer.daml  - Financing offer from Financier
Model/FinancingAgreement.daml - Binding financing agreement
Model/RepaymentRecord.daml   - Record of repayment
```

### Invoice

Represents the payment obligation from Debtor to Supplier.

- **Signatory**: Supplier
- **Observer**: Debtor
- **Status**: Draft → OpenForFinancing → Financed → Repaid (or Cancelled)

### FinancingOffer

A Financier's proposal to finance an invoice.

- **Signatory**: Financier
- **Observers**: Supplier, Debtor
- **Key terms**: advanceAmount, repaymentAmount, feeAmount, interestRate, expiresOn
- **Status**: Pending → Accepted/Rejected/Withdrawn/Expired

### FinancingAgreement

Binding contract formed when a Supplier accepts a financing offer.

- **Signatories**: Supplier, Financier
- **Observer**: Debtor
- **Status**: Active → Repaid/Defaulted/Cancelled
- **Key**: (linkedInvoiceId, supplier) — prevents double financing

### RepaymentRecord

Evidence of payment that settles the financing lifecycle.

- **Signatory**: Payer (Debtor)
- **Observers**: Supplier, Payee (Financier)
- **Status**: Initiated → Completed/Partial

---

## Lifecycle Walkthrough

### Happy Path

```
1. SUPPLIER creates Invoice (Draft)
        ↓
2. SUPPLIER issues Invoice (OpenForFinancing)
        ↓
3. FINANCIER makes FinancingOffer (Pending)
        ↓
4. SUPPLIER accepts FinancingOffer
        ↓
   Creates FinancingAgreement (Active)
   Archives FinancingOffer
        ↓
5. SUPPLIER marks Invoice Financed
        ↓
6. DEBTOR pays Invoice to Supplier (off-ledger)
        ↓
7. FINANCIER marks FinancingAgreement Repaid
        ↓
   Creates and confirms RepaymentRecord
   Archives FinancingAgreement
        ↓
8. SUPPLIER marks Invoice Repaid
```

### State Transition Summary

| Contract | Initial State | Terminal States |
|----------|--------------|-----------------|
| Invoice | Draft | OpenForFinancing, Financed, Repaid, Cancelled |
| FinancingOffer | Pending | Accepted, Rejected, Withdrawn, Expired |
| FinancingAgreement | Active | Repaid, Defaulted, Cancelled |
| RepaymentRecord | Initiated | Completed, Partial |

---

## Double Financing Prevention

**Business Rule**: An invoice may only have ONE active financing at any time.

### Protection Layers

This project implements defense-in-depth with multiple layers:

#### Layer 1: Consuming Choice on Acceptance

When `FinancingOffer_Accept` is exercised, the `FinancingOffer` contract is **archived** (consumed). The same offer cannot be accepted twice.

#### Layer 2: Invoice Status Gate

`FinancingOffer_Accept` requires the Invoice's status to be `OpenForFinancing`. This prevents accepting offers for invoices that are already financed, repaid, or cancelled.

```haskell
invoice <- fetch invoiceCid
assertMsg "Invoice must be OpenForFinancing to accept an offer"
  (invoice.status == OpenForFinancing)
```

#### Layer 3: Explicit Agreement Lookup

Before creating a `FinancingAgreement`, the choice explicitly checks:

```haskell
existingAgreement <- lookupByKey @FinancingAgreement (linkedInvoiceId, supplier)
assertMsg "A FinancingAgreement already exists for this invoice."
  (None == existingAgreement)
```

#### Layer 4: Contract Key Uniqueness

The `FinancingAgreement` template defines a contract key:

```haskell
key (linkedInvoiceId, supplier) : (InvoiceId, Party)
maintainer key._2
```

The Daml ledger **rejects** any attempt to create a second `FinancingAgreement` with the same key pair, even if application code has a bug.

### Protection Flow

```
Invoice (OpenForFinancing)
         |
         | Supplier accepts FinancingOffer
         v
   [CHECK] lookupByKey@FinancingAgreement (INV-001, Supplier)
         |
         | None returned → no existing agreement
         v
   [CREATE] FinancingAgreement with key (INV-001, Supplier)
         |
         | First agreement → succeeds
         v
   FinancingAgreement (Active) -- key now occupied
```

If a second offer is accepted:

```
Invoice (OpenForFinancing) + FinancingAgreement (Active) for (INV-001, Supplier)
         |
         | Supplier accepts second FinancingOffer
         v
   [CHECK] lookupByKey@FinancingAgreement (INV-001, Supplier)
         |
         | Some returned → agreement exists!
         v
   ASSERTION FAILS — "Double financing is not allowed"
```

---

## How Visibility Works

Daml's visibility model is based on **signatories** and **observers**.

### Signatories

Signatories are parties who must consent to contract creation. They have full visibility into the contract and its history.

| Template | Signatories |
|----------|-------------|
| Invoice | Supplier |
| FinancingOffer | Financier |
| FinancingAgreement | Supplier, Financier |
| RepaymentRecord | Payer (Debtor) |

### Observers

Observers can see contract details but cannot control choices.

| Template | Observers |
|----------|----------|
| Invoice | Debtor |
| FinancingOffer | Supplier, Debtor |
| FinancingAgreement | Debtor |
| RepaymentRecord | Supplier, Payee |

### Key Design Decisions

1. **Financier is sole signatory on FinancingOffer**: The Financier proposes the offer and is bound by its terms upon Supplier acceptance.

2. **Supplier and Financier are co-signatories on FinancingAgreement**: Both are bound by the financing terms.

3. **Debtor observes but does not sign Invoice**: The Debtor has an obligation but the invoice is between Supplier and Debtor. However, the Debtor observes because they need to know about the payment obligation.

4. **Debtor signs RepaymentRecord**: The Debtor confirms the payment was made.

---

## Running the Demo

### Prerequisites

- [Daml SDK](https://docs.daml.com/getting-started/installation.html) 2.9.0 or compatible
- A terminal with `daml` command available

### Running the Happy-Path Demo

```bash
# Navigate to the project directory
cd invoice-financing-platform

# Build the project
daml build

# Run the happy-path demo
daml script --dar . --script-name Script:Demo:runDemo
```

### Running the Validation Tests

```bash
# Run all negative-path validation tests
daml script --dar . --script-name Script:Validation:runAllTests

# Run a specific test
daml script --dar . --script-name Script:Validation:testDoubleFinancingPrevented
```

### Project Scripts

| Script | Purpose |
|--------|---------|
| `Script:Setup:runSetup` | Allocate parties only |
| `Script:Setup:setupWithInvoice` | Allocate parties and create ready invoice |
| `Script:Demo:runDemo` | Complete happy-path demonstration |
| `Script:Validation:runAllTests` | All negative-path tests |
| `Script:Validation:testDoubleFinancingPrevented` | Single specific test |

### Project Structure

```
invoice-financing-platform/
├── daml.yaml
├── daml/
│   ├── Main.daml              # Re-exports all modules
│   ├── Model/
│   │   ├── Types.daml         # Shared types (InvoiceId, Amount, Status, etc.)
│   │   ├── Invoice.daml        # Invoice template
│   │   ├── FinancingOffer.daml # Financing offer template
│   │   ├── FinancingAgreement.daml  # Financing agreement template
│   │   └── RepaymentRecord.daml     # Repayment record template
│   └── Script/
│       ├── Setup.daml          # Party allocation helpers
│       ├── Demo.daml           # Happy-path demonstration
│       └── Validation.daml     # Negative-path tests
```

---

## Current MVP Limitations

This is a **sample implementation** for educational purposes. Production systems would need additional features:

| Limitation | Description |
|------------|-------------|
| **Off-ledger payments** | Actual money transfers (wire, ACH) happen outside Daml. The ledger models obligations, not actual funds. |
| **Single full repayment** | Only full repayment is modeled. Partial payments and installment schedules require additional tracking. |
| **No time automation** | Offer expiry and maturity enforcement require external triggers (Canton time services or manual action). |
| **Single Financier** | No auction or bidding among multiple financiers. |
| **No disputes** | Invoice disputes are not handled. |
| **No rate negotiation** | The Supplier accepts or rejects; no counter-offers. |
| **Trust-based repayment** | The Financier trusts that the Supplier received payment before claiming repayment. |
| **Single currency** | All amounts use the same currency within a transaction. |

---

## Future Work

Potential enhancements for a production system:

- [ ] **Multi-financier auction**: Allow multiple financiers to bid, Supplier selects best offer
- [ ] **Partial repayment**: Track installment payments and remaining balances
- [ ] **Dispute resolution**: Handle contested invoices or payment failures
- [ ] **Automated triggers**: Time-based expiration of offers and maturity enforcement
- [ ] **Payment gateway integration**: On-ledger confirmation from banking systems
- [ ] **Rate negotiation**: Counter-offers from Supplier to Financier
- [ ] **Escrow contracts**: Third-party holds funds until all parties confirm
- [ ] **Reporting**: Queries and views for regulatory compliance

---

## License

This project is provided as a sample/reference implementation. See the license file for details.

---

## Contributing

Contributions are welcome. Please ensure:

1. New features include negative-path tests
2. Business rules are documented with clear comments
3. Status transition diagrams are updated as needed
