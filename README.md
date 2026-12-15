# Loan Early-Warning: Business Analysis Case

A business analysis case for a **fictional** retail bank, Southern Savings Bank. It builds on a separate analysis of a real, public Czech bank dataset (see the sql-practise repo).

Status: first version complete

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
    C -->|No| B
    C -->|Yes| D["Account marked in arrears"]
    D --> E["Collections contacts customer"]
    E --> F["Credit risk analyst reviews manually"]
    F --> G["Loan classed as in debt"]
    G --> H["Recovery process"]
```

**Pain points**
- Risk is seen only after a payment is missed.
- Analysts review loans one at a time, without a ranked list.
- Loan size is not used as a warning sign.

## 4. Requirements (MoSCoW)

| ID | Requirement | Priority |
|---|---|---|
| FR1 | Calculate a monthly risk score for every active loan, using loan size, duration and repayment history | Must |
| FR2 | Put loans above a set score on a review list, ranked from highest risk down | Must |
| FR3 | Show the reason each loan was flagged | Must |
| FR4 | Let the analyst record a decision (contact, restructure, no action) with notes | Should |
| FR5 | Keep a history of flags and decisions for audit | Must |
| FR6 | Send the credit risk manager a weekly summary | Could |
| NFR1 | Score is explainable and does not rely on loan size alone | Must |
| NFR2 | Customer data is protected and used in line with POPIA | Must |

**Reasoning:** FR1 to FR3 are the core of an early warning that analysts can trust. FR5 and NFR2 are needed because the bank is regulated. FR4 starts in the existing case system, and FR6 can wait because the manager can open the review list directly.

## 5. User stories

**US1 (FR1, FR2): Ranked review list**
As a credit risk analyst, I want a ranked list of high-risk loans each month, so that I review the riskiest ones first.
- Given the monthly loan data has loaded, when the scores are calculated, then every active loan has a score.
- Given loans above the set score, when I open the review list, then they appear from highest risk down.

**US2 (FR3, NFR1): Reasons for a flag**
As a credit risk analyst, I want to see why a loan was flagged, so that I can trust the score and explain my decision.
- Given a flagged loan, when I open it, then I see the factors behind its score.
- Given any flagged loan, then loan size is never the only reason shown.

**US3 (FR5): Audit history**
As a compliance officer, I want a history of every flag and decision, so that the bank can show how each loan was handled.
- Given a loan that was flagged, when I search its history, then I see the date, the score, the reasons and any decision.

## 6. Improved process (to-be)

```mermaid
flowchart TD
    A["Loan approved"] --> B["Monthly data load"]
    B --> C["Risk score calculated"]
    C --> D{"Score above threshold?"}
    D -->|No| E["Normal monitoring"]
    E --> B
    D -->|Yes| F["Loan added to ranked review list"]
    F --> G["Analyst reviews reasons for flag"]
    G --> H{"Action needed?"}
    H -->|No| I["Record decision: no action"]
    H -->|Yes| J["Contact customer or restructure payments"]
    J --> K["Record decision and notes"]
    I --> B
    K --> B
```

**What changes:** risk is found from the monthly data, before a payment is missed. Analysts see a ranked list with reasons, and every decision is recorded for audit.

## 7. Data model

```mermaid
erDiagram
    CUSTOMER ||--o{ ACCOUNT : holds
    ACCOUNT ||--o{ LOAN : has
    LOAN ||--o{ RISK_SCORE : "scored monthly"
    RISK_SCORE ||--o| FLAG : "may trigger"
    FLAG ||--o{ DECISION : "leads to"
    LOAN {
        int loan_id PK
        int account_id FK
        decimal amount
        int duration_months
        string status
    }
    RISK_SCORE {
        int score_id PK
        int loan_id FK
        date score_date
        decimal score
        string reasons
    }
    FLAG {
        int flag_id PK
        int score_id FK
        date flagged_on
        string review_status
    }
    DECISION {
        int decision_id PK
        int flag_id FK
        string action
        string notes
        string decided_by
        date decided_on
    }
```

**Note:** the loan and account tables mirror the real Berka dataset from the sql-practise project. The score, flag and decision tables are new and would be built for this system.

## 8. Success measures

| Measure | Baseline | Example target |
|---|---|---|
| Share of loans reaching "bad" status (B or D) | 11.1% (76 of 682 loans in the sample analysis) | Reduce by one fifth within 12 months |
| Time from first warning sign to analyst review | After a missed payment | Within one month of the monthly score |
| Flagged loans that analysts judge worth acting on | Not measured | At least half |

The targets are examples for this fictional bank. A real bank would agree them with the credit risk manager.

## 9. Risks and assumptions

| Risk | Effect | Response |
|---|---|---|
| Score leans too heavily on loan size | Unfair or inaccurate flags (the analysis showed size is a weak signal on its own) | Keep NFR1, test other factors, and review results regularly |
| Too many loans flagged | Analysts are overloaded and stop trusting the list | Set the threshold with analysts and review it each quarter |
| Poor or missing data | Scores are unreliable | Check data quality before each monthly run |
| Customer data misused | Legal and reputational harm | Follow POPIA (NFR2), limit access and keep an audit history |
| Analysts do not adopt the tool | The project does not deliver value | Involve analysts early and show reasons for every flag |

**Assumptions:** monthly loan and repayment data is available; the credit risk manager sets the threshold; analysts decide the action.

## 10. Open questions
- Which repayment-history factors are available and reliable?
- Who owns the threshold and how often is it reviewed?
- Does the bank's existing case system already record decisions (FR4)?

## About this project
This is a portfolio case for a fictional bank, written to practise business analysis. It builds on a separate data analysis of a real, public Czech bank dataset in the sql-practise repo.

**Related project:** [Loan risk analysis and Power BI dashboard (sql-practise)](https://github.com/WarmHigh01/sql-practise), the data analysis this case builds on.

**Built version:** [Loan early-warning app](https://github.com/WarmHigh01/loan-early-warning-app), a working Python and Flask app that implements the core of these requirements.