# Loan Early-Warning: Business Analysis Case

A business analysis case for a **fictional** retail bank, Southern Savings Bank. It builds on a separate analysis of a real, public Czech bank dataset (see the sql-practise repo).

Status: in progress

## 1. Problem statement

Southern Savings Bank reviews loan risk only after a customer misses payments, so action comes late and losses grow. An analysis of 682 loans found that loans of 200k and over defaulted at 18.9%, against 4.0% for loans under 50k.

**Goal:** flag high-risk loans early, so credit risk analysts can act before payments are missed.

**Assumptions:** the analyst reviews each flagged loan and decides on the action. Success means fewer loans reaching "running in debt" status.

## 2. Stakeholders

| Stakeholder | Role | What they need | Influence |
|---|---|---|---|
| Credit risk analysts | Primary users | A short, trusted list of risky loans to review | High |
| Credit risk manager | Sponsor | Lower losses and clear reporting | High |
| Collections team | Acts on flagged loans | Early notice and clear customer contact details | Medium |
| Branch managers | Customer relationship | To know before a customer is contacted | Medium |
| IT and data team | Builds and maintains | Clear requirements and data sources | Medium |
| Compliance | Oversight | Fair, explainable, documented decisions | High |
| Customers | Affected | Fair treatment and early, respectful contact | Low |

## 3. Current process (as-is)

```mermaid
flowchart TD
    A["Loan approved"] --> B["Monthly repayment due"]
    B --> C{"Payment missed?"}
    C -- "No" --> B
    C -- "Yes" --> D["Account marked in arrears"]
    D --> E["Collections contacts customer"]
    E --> F["Credit risk analyst reviews manually"]
    F --> G["Loan classed as in debt"]
    G --> H["Recovery process"]
```

**Pain points**
- Risk is seen only after a payment is missed.
- Analysts review loans one at a time, without a ranked list.
- Loan size is not used as a warning sign.