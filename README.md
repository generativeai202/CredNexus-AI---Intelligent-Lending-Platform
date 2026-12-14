# CredNexus AI

CredNexus AI is an early-warning and early-intervention system for retail loans, built as a bootcamp team project. It finds loans showing signs of stress before the next EMI is due, explains why, matches each case to the bank rule that applies, and drafts the officer's call script and customer message.

A person reviews every case. The officer submits it, and the approver decides. The system never contacts a customer.

> **Data:** All data is synthetic. Bank rules COL-01 to COL-06 are illustrative and are not the policy of any real bank.

## The problem

- Missed EMIs are usually noticed only after the debit fails, when the borrower has fewer options.
- Warning signs such as failed debits, late salary, falling balances, credit bureau changes, and call notes sit in different places.
- Officers spend time finding the cause and writing messages, and must follow RBI rules on fair practices and recovery conduct.

## How it works

| Step | What happens |
|---|---|
| 1. Start a run | The Run Operator starts a run from the web app. The run is recorded in Notion. |
| 2. Demo reset | For the demonstration, case C091 is reset to New so it is analysed again. |
| 3. Rule score and priority | Each case is scored against the bank rules and given a priority: Urgent, Review, or Watch. |
| 4. Prediction model | A logistic regression model estimates each case's probability of default and its top three reasons. |
| 5. Policy search (RAG) | The bank rules and 28 short passages from RBI directions and the DPDP Act 2023 are searched for those relevant to the case. |
| 6. AI drafting | Google Gemini suggests the cause and applicable rule, then drafts a risk brief, call script, and customer message. Each draft cites its policy ("Policy:") and regulation ("Regulation:"). |
| 7. Checks | The AI's output is checked before it is saved. The priority can be raised with a reason but never lowered. |
| 8. Write-back and audit | Results are written to Notion, and every step is recorded in the Audit Log. |
| 9. Maker-checker | The Early Intervention Officer reviews, edits, and submits. The Operations Approver approves, rejects, or sends the case back. |

## Architecture

| Part | Tool |
|---|---|
| Web app (user screens) | CredNexus web app: worklist, case page, approver queue, and run results |
| Workflow | n8n cloud: Risk Calculator v17 and a "Run failed" error workflow |
| Data, rules, and audit | Notion: Runs, Cases, Bank Events, Model Inputs, Officers, Policy Rules, Policy Library, Actions, and Audit Log |
| Prediction model | Python (scikit-learn, logistic regression with 32 inputs), served by FastAPI on Vercel |
| AI drafting | n8n AI Agent with Google Gemini (main model and a backup model) |
| Policy search (RAG) | Gemini embeddings and an in-memory vector store, loaded from Notion at every run |

All tools run in the cloud on free tiers, so no team member's computer needs to be on for a run.

The architecture diagram is provided separately as "CredNexus Architecture Diagram".

## Responsible AI and control design

- **Rules decide priority.** Priority comes from the bank rules. The AI may raise it with a stated reason but cannot lower it, and the model score does not change the priority.
- **Fairness.** Gender, religion, caste, region, age, and marital status are not used to set priority.
- **Human in the loop.** An officer reviews every draft, and an approver decides (maker-checker). Nothing is sent to a customer by the system.
- **Evidence-based drafts.** The AI must cite the bank policy and RBI regulation it relied on. Customer notes are treated as data, not as instructions.
- **Audit trail.** Every run, reset, flag, draft, and approver decision is written to the Audit Log.
- **Resilience.** If the main AI model fails, a backup model is used. If a run fails, the error workflow marks it Failed and logs the reason.
- **Security.** Keys and tokens are held only in n8n. Evaluators use only the web app logins.

## Regulatory references (Policy Library)

- RBI (Commercial Banks – Responsible Business Conduct) Directions, 2025, and Fourth Amendment Directions, 2026
- RBI (Commercial Banks – Income Recognition, Asset Classification and Provisioning) Directions, 2025
- RBI (Commercial Banks – Resolution of Stressed Assets) Directions, 2025
- RBI (Commercial Banks – Credit Information Reporting) Amendment Directions, 2025
- RBI Framework for Responsible and Ethical Enablement of Artificial Intelligence (FREE-AI)
- RBI Guidance on Regulatory Principles for Model Risk Management, 2026 (draft)
- The Digital Personal Data Protection Act, 2023

## How to test

The evaluator steps are in the separate "CredNexus AI – Evaluator Test Note". In short:

1. Log in as the **Run Operator** and start a run.
2. Log in as the **Early Intervention Officer**, review case **C091**, and submit it.
3. Log in as the **Operations Approver** and make a decision.
4. Review the audit trail.

Only the web app link and the three web app logins are needed.

## Team and contributions

| Role | Contribution |
|---|---|
| Functional lead and banking domain expert | Defined the business problem and bank rules COL-01 to COL-06, designed the maker-checker process and end-to-end workflow logic, and selected the RBI and DPDP policy passages. |
| Model owner | Built the logistic regression model with top-reason explanations, developed the first policy search (RAG) prototype, and deployed the model service on Vercel. |
| UI developer | Designed and built the web app for the Run Operator, Early Intervention Officer, and Operations Approver: worklist, case page, approver queue, case reopen, and run results. |
| Data integration | Connected the Notion tables (cases, bank events, model inputs, and runs) with the n8n workflow, so each run reads case data and writes results back. |

*AI assistance (Claude, Anthropic) was used to help write workflow code and draft documents, under the team's direction and review.*

## Known limitations

- Pilot on synthetic data, using free tiers with usage limits (n8n trial, Gemini free tier).
- The model probability is calculated and saved with each case, but it is not yet shown on the web app case page. This will be addressed in a future phase.
- The web app keeps its own status for each case. After a run resets case C091, the approver may need to use **Reopen** to return it to the officer queue.
- The officer's submission appears in the web app but is not yet written to the Notion Audit Log. The approver's decisions are written.

## Future enhancements

**Components (all team members)**
- Prediction model: a stronger model that stays explainable, richer training data, and drift and fairness checks.
- RAG: versioned policies with exact clause citations.
- Data ingestion: validation before scoring, incremental loading, and a production database.
- UI: a portfolio health dashboard and an automated escalation matrix.

**Control, reporting, and policy**
- **Maker-checker control:** every action is prepared by one person and authorised by another, with approve, reject, and send-back options.
- **Full audit trail:** every step (system scoring, AI drafting, officer review, and approver decision) is recorded with who, what, and when.
- **Monthly management dashboard:** cases by priority and cause, bank rules triggered, actions taken, and outcomes.
- **Irregularity pattern analysis:** monthly data analysed to find recurring reasons loans turn irregular, to guide mitigation and policy refinement.

Together, these aim to move CredNexus from a case-handling tool to a system that helps keep the loan book healthy by acting on stress early and fixing its causes at policy level.
