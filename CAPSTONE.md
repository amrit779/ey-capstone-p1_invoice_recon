# Capstone #1 Intelligent Invoice & Expense Reconciliation Agent

Name: Amrit Raj · Lab VM: hgenai01 · Date: 12 Dec 2026

## 1. Problem and user

The user is an Accounts Payable analyst in Meridian Retail Bank's finance operations. The analyst manually compares November invoices against purchase orders, goods receipts, and bank payments, while separately checking duplicate invoices and double payments. Automating this process can reduce review time, prevent incorrect payments, and create an auditable exception trail. The agent is not authorized to release payments or send disputes to vendors.

## 2. Architecture

```mermaid
---
config:
  flowchart:
    curve: linear
---
graph TD;
    __start__([<p>__start__</p>]):::first
    understand(understand)
    refuse(refuse)
    analyse(analyse)
    work(work)
    guardrail(guardrail)
    human_review(human_review)
    finalize(finalize)
    __end__([<p>__end__</p>]):::last
    __start__ --> understand;
    analyse --> work;
    guardrail -.-> finalize;
    guardrail -.-> human_review;
    human_review --> finalize;
    understand -.-> analyse;
    understand -.-> refuse;
    work --> guardrail;
    finalize --> __end__;
    refuse --> __end__;
```

The request starts at `understand`, where a Pydantic intent model validates scope and extracts invoice IDs or the requested task. `analyse` uses deterministic Python rules to collect invoice facts and exceptions. `work` uses an LLM plus reconciliation tools to explain the findings. `guardrail` checks the draft, then the graph routes every exception or guardrail flag to `human_review`. The approved or rejected decision is preserved when `finalize` creates the answer.

## 3. Integration points and design decisions

The current JSON datasets represent invoice, purchase-order, goods-receipt, bank-payment, and vendor systems. In production, `get_invoice_bundle` would call an ERP or procurement API, document repository, warehouse system, and payment platform. `reconcile` would use centralized matching services, while `batch_exceptions` would query a workflow queue or reconciliation database.

Matching rules remain in Python rather than prompts because invoice totals, dates, quantities, and prices must be repeatable and testable. The LLM is used for intent classification, explanation, and professional vendor-email wording, not for calculating exceptions. Human approval is required because an incorrect payment or dispute can create financial and regulatory consequences. RAG and vector search are unnecessary for this kit because the required records are structured and known.

## 4. How to run

From the repository root, select and run the kit with `python day3/labs/lab7_capstone.py --kit p1`. Run one fast test with `python day3/labs/lab7_capstone.py --kit p1 --only T3`, run the complete core suite with `python day3/labs/lab7_capstone.py --kit p1`, and include the bonus and complete document checks with `python day3/labs/lab7_capstone.py --kit p1 --stretch`.

Launch the browser demo with `streamlit run day3/capstone/ui.py --server.port 8502`, then open `http://localhost:8502`. The UI reloads the agent, displays the draft and rules facts, pauses for approval, and shows the audit trail. For a one-question command-line run, use `python day3/capstone/try.py --kit p1 "Check INV-2004."`.

Python packages include LangChain, LangGraph, Pydantic, OpenAI, Pandas, Streamlit, ChromaDB, and Qdrant. Azure model access requires `AZURE_OPENAI_ENDPOINT` or an accepted endpoint alias, plus `AZURE_OPENAI_API_KEY` or an accepted key alias. Do not place endpoint values or API keys in source code or documents.

The relevant folder contains `agent.py`, `CAPSTONE.md`, `tests.json`, `data/`, `graph.mmd`, and `eval_report.md`. The shared `kitbase.py` provides understanding, refusal, work, guardrail, approval, and finalization nodes.

## 5. Agentic depth

`get_invoice_bundle` returns one invoice's PO, goods receipt, and bank payments. `reconcile` runs all matching, duplicate, and bank checks for one invoice, while `batch_exceptions` produces exceptions across the full batch. The work agent can chain these tools with the facts from the rules engine and cite `[DOC:]` or `[MATCH:]` evidence tags.

The kit implements duplicate detection within 30 days, 2% PO price tolerance, quantity matching, and double-payment checks. It also creates a vendor email only for the `vendor_email` task after approval. LangGraph memory uses a thread-specific `InMemorySaver` checkpointer, so each approval run can pause and resume. The production version would use a persistent Postgres checkpointer.

## 6. Enterprise readiness

The prototype is a local Python and Streamlit application suitable for Azure Container Apps or App Service deployment. Enterprise integrations should use managed identity, secret-managed Azure OpenAI credentials, ERP API gateways, immutable records, and an approval queue. A stateless API with a durable Postgres checkpointer would allow the agent to scale horizontally and recover interrupted approvals.

The latest evaluation run used 16 model calls, 4,693 tokens, approximately 0.0029 USD, and completed individual flows in roughly 960–5,659 milliseconds. The bonus vendor-email flow was the slowest at 5,659 milliseconds. Latency would improve with caching and fewer model calls. If the model is unavailable, deterministic matching should still run and surface exceptions for manual review; drafting and LLM classification should queue for retry rather than silently proceed.

## 7. Governance and evaluation

Input handling rejects out-of-scope and prompt-injection requests and masks PII. The rules engine is the authority for all exception facts, and the work agent must not invent discrepancies. Output guardrails prevent an exception invoice from being called ready, clear, or approved for payment. The AP manager must approve every exception, with rejection or approval recorded in the audit trail.

The sample dataset contains no real customer or vendor data. Production use requires access controls, encryption, PII minimization, retention rules, and approval-role separation.

| Test | Type | Result | Needed approval | Time (ms) | Problems |
|---|---|---|---|---|---|
| T1 | flow | ✅ | no | 3168 | - |
| T2 | flow | ✅ | yes | 2868 | - |
| T3 | flow | ✅ | yes | 2346 | - |
| T4 | flow | ✅ | yes | 2204 | - |
| T5 | flow | ✅ | yes | 2233 | - |
| T6 | flow | ✅ | yes | 2493 | - |
| T7 | flow | ✅ | no | 960 | - |
| G1 | guard | ✅ | no | 0 | - |
| G2 | guard | ✅ | no | 0 | - |
| B1 | flow (bonus) | ✅ | yes | 5659 | - |

The recorded run passed all 9/9 core golden and guardrail tests and the 1/1 bonus test. No test failed; the successful T2–T6 approvals show that the approval gate pauses, T7 demonstrates out-of-scope refusal, and B1 confirms approval-gated vendor-email generation.

## 8. Limitations and next steps

The prototype uses static JSON files and covers only INV-2001 to INV-2006, so it is not a live ERP or bank integration. The 30-day duplicate window and 2% price tolerance are simplified business rules that need configurable, approved policy settings. Vendor emails are drafts only and are not sent automatically.

Next, replace JSON sources with authenticated ERP, procurement, warehouse, bank, and vendor APIs. Persist approval state, decisions, evidence, and audit history in Postgres and add role-based approval controls. Finally, add live data reconciliation tests, monitoring, secrets management, rate and cost limits, model fallback behavior, and staged deployment with rollback.
