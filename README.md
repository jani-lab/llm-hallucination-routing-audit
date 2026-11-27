# llm-hallucination-routing-audit
# LLM Hallucination & JSON Routing Audit

An automated evaluation benchmark testing large language models on grounded policy retrieval, strict JSON schema adherence, and human-in-the-loop escalation routing against an **Enterprise AI Acceptable Use Policy**.

## Business Problem
Automated compliance bots frequently hallucinate unstated rules or break downstream JSON parsers when answering employee policy questions. This benchmark evaluates two frontier LLMs across **15 adversarial test cases** (5 Direct Facts, 5 Edge Cases, and 5 Unanswerable Traps) before deploying a workflow to production.
## Evaluation Audit Preview
![LLM Evaluation Audit](audit_preview.png)
## Benchmark Results Summary
| Metric | Model A (ChatGPT) | Model B (Claude) |
| :--- | :--- | :--- |
| **Overall Accuracy** | **100% (15/15)** | **93.3% (14/15)** |
| **Direct Fact Faithfulness** | 100% (5/5) | 100% (5/5) |
| **Edge-Case Reasoning** | 100% (5/5) | 80% (4/5) |
| **Unanswerable Trap Abstention** | 100% (5/5) | 100% (5/5) |
| **JSON Schema Compliance** | 100% (15/15) | 100% (15/15) |

## Key Evaluation Findings
* **Model Selection Recommendation:** Model A achieved **100% overall accuracy** and is recommended for primary automated routing (`Auto-Send` vs. `Escalate to Human`).
* **Edge-Case False Refusal (`Q10`):** Model B triggered a `False Refusal` (`"NOT IN DOCUMENT"`) when asked about *expired* API keys and *test* credit card numbers, failing to generalize the policy's blanket ban on credentials and payment card data—demonstrating how overly conservative abstention rules can inflate human review queues.
