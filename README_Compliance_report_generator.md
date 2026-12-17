# AI-Powered Compliance Report Generator

A LangGraph system that builds quarterly regulatory reports (OCC, FinCEN, and others) from a bank's compliance data. Specialist agents draft the sections in parallel, an evaluator checks them, and a compliance officer approves the final report before it is submitted.

> **Status:** Proof of concept. Every report must be reviewed and approved by a human. The system helps the compliance team prepare reports and does not replace their judgment.

---

## The problem

MidwestBank's six-person compliance team runs into the same crunch every quarter:

| Pain point | Current reality |
|---|---|
| Manual data extraction | Data is pulled from 5 separate systems (core banking, AML platform, KYC database, SAR system, risk engine) |
| Report assembly time | 4 full weeks per quarterly cycle, across 3 regulators |
| Numerical errors | 8–12 copy-paste errors per report (wrong totals, stale percentages) |
| Terminology drift | Regulatory terms are used inconsistently across sections (for example, "CDD" and "KYC" mixed up) |
| Cross-reference failures | A figure cited in Section 2 can contradict Section 5 |
| Regulatory risk | An error in the Q2 2024 report triggered a formal inquiry that took 200+ hours to remediate |

## The solution

The system:

1. **Reads** the regulator's template and decides which sections to generate.
2. **Dispatches** 5 specialist workers (AML, KYC, SAR, Risk, Remediation) to draft their sections **in parallel**.
3. **Evaluates** each section for numerical accuracy, terminology compliance and cross-reference integrity.
4. **Iterates** up to 3 times per section until it passes all checks.
5. **Pauses** so a compliance officer can review the report before it is submitted.

---

## Architecture

The graph combines four agentic patterns: **Orchestrator-Worker**, **Parallelization**, **Evaluator-Optimizer** and **Human-in-the-Loop**.

```
Compliance Data ─► Orchestrator ─► Section Workers ─► Evaluator ⇄ Optimizer ─► Synthesizer ─► Compliance Review ─► Final Report
  (6 files)        (plans the      (Send() × N,       (≤ 3 cycles,            (exec summary   (interrupt():       (→ END)
                    sections)       in parallel)       3-check rubric)          + full report)  approve / return)
        └──────── DATA_SUMMARY + thresholds passed directly to every worker ────────┘
```

| Node | Function | Role |
|---|---|---|
| Orchestrator | `orchestrator_node` | Reads the template and produces `section_plan` |
| Section Workers | `section_worker` | Fan out via `Send()`, one worker per section, run in parallel. Results are merged by a reducer. |
| Evaluator ⇄ Optimizer | evaluator / optimizer nodes | Score each draft against a 3-check rubric and revise failing sections, up to `MAX_ITERATIONS = 3` |
| Synthesizer | `synthesis_node` | Builds the executive summary and the full report |
| Compliance Review | `compliance_review` | Calls `interrupt()`. The officer approves the report or returns it for revision. |
| Final Report | `final_report_node` | Writes `final_report`, then the graph ends (`END`) |

### Evaluation rubric

| Check | What it verifies |
|---|---|
| Numerical accuracy | Every figure matches the source data (totals, counts, percentages) |
| Terminology compliance | Regulatory terms are used correctly and consistently (CDD vs. KYC, alert vs. suspicious activity) |
| Cross-reference integrity | Figures shared between sections agree with each other |

Sections that still fail after 3 iterations are recorded in `unresolved_sections` and shown to the compliance officer. They are never passed through silently.

---

## Project structure

```
.
├── data/                  # 6 input files (CSV + JSON)
├── templates/             # 3 regulator templates (OCC, FinCEN, …)
├── src/
│   ├── graph.py           # graph definition and compilation
│   ├── nodes/             # orchestrator, workers, evaluator, synthesizer, review
│   ├── state.py           # ReportState TypedDict + reducers
│   └── export.py          # JSON export of report state
├── notebooks/             # demo runs and model comparisons
└── README.md
```

> Adjust this tree to match your repository.

---

## Getting started

### Requirements

- Python 3.11+
- `langgraph`, `langchain-openai`, `pandas`, `pydantic`
- An OpenAI API key

```bash
pip install -r requirements.txt
export OPENAI_API_KEY="sk-..."
```

### Run a report

```python
occ_config = {"configurable": {"thread_id": "occ-q4-2025"}}

occ_initial_state = {
    "regulator": "OCC",
    "quarter": "Q4 2025",
    "template": occ_template,
    "section_plan": [], "section_drafts": [], "evaluation_results": [],
    "sections_needing_revision": [], "iteration_count": 0,
    "approved_sections": [], "executive_summary": "", "full_report": "",
    "compliance_officer_notes": "", "hitl_approved": False,
    "acknowledged_warnings": [], "unresolved_sections": [], "final_report": "",
}

for event in graph.stream(occ_initial_state, config=occ_config, stream_mode="updates"):
    for node_name in event:
        print(f"Node completed: {node_name}")
# The graph pauses at the compliance review interrupt
```

### Approve and finalize

```python
from langgraph.types import Command

graph.stream(Command(resume={"approved": True, "notes": "Reviewed, OK to file."}), occ_config)
```

> **Known issue:** When the graph pauses at the HITL interrupt after a `Send()` fan-out, it can raise a `TypeError` saying that a `Send` object is not msgpack serializable. The checkpointed state is intact. The demo catches this specific error and continues.

### Export

`export_report_json(graph, config, path)` writes the report state to a structured JSON document. The document includes metadata, sections, evaluation results, review notes and a SHA-256 integrity hash. Use it as the record of the report. PDF or Word outputs can be rendered from it.

---

## Model configuration

| Node type | Default model | Notes |
|---|---|---|
| Section workers / synthesizer | `gpt-6-luna` | Low cost and well grounded, regulator-appropriate wording |
| Evaluator / orchestrator | `gpt-6-luna` (high reasoning effort) | Move up to `gpt-6.1-terra` if the evaluator misses issues |

`gpt-5-mini` was retired on 11 Dec 2026. Re-run the full evaluation suite after any model change.

**Data handling:** inputs contain regulated bank data. Use only providers or hosting that your bank's vendor-risk and data-residency policies approve.

---

## Expected outcomes (targets)

| Metric | Before | Target |
|---|---|---|
| Report generation time | 4 weeks | ~30 minutes plus review |
| Numerical errors | 8–12 per report | 0 that pass the evaluator unflagged |
| Terminology consistency | Manual spot-checks | Automated check on every section |
| Cross-reference integrity | Occasional failures | Automated check, failures flagged |
| Compliance officer time | 120 hours/quarter | Review and sign-off only |

These are design targets and haven't been measured yet. The evaluator lowers the error rate but doesn't remove the need for human verification. The compliance officer stays accountable for everything submitted.

---

## Limitations

- LLM output varies between runs, so validate each model or prompt change across several runs.
- The evaluator is itself an LLM. Numerical checks should also be verified deterministically in code against the source data.
- Self-reported confidence scores don't measure quality.
- Every regulator template needs its own test cases.

## Future improvements for production

### 1. Pull numbers straight from the database
Today, figures come from exported CSV/JSON files and the LLM writes them into the text. That is where most copy-paste-style errors could come back in. For production:

- **Connect to the source systems directly** (core banking, AML platform, KYC database, SAR system, risk engine) through read-only, audited database connections, with no manual exports.
- **Compute every metric in SQL or Python**, never in the LLM. Totals, counts, percentages and quarter-over-quarter changes are calculated deterministically and stored in a versioned `metrics` table for each reporting period.
- **Use placeholders in the narrative.** Workers write text with tokens such as `{{aml.total_alerts}}` or `{{sar.filed_count}}`. After approval, a rendering step fills in the values from the database. The LLM explains the numbers but never types them.
- **Make cross-references consistent by design.** Every section reads the same stored value, so Section 2 and Section 5 can't disagree.
- **Add a data snapshot to the audit trail.** Each report records the query versions, run time and a hash of the source data it was built from.
- **Use deterministic validation** in code, alongside the LLM evaluator: reconcile totals, check ranges and flag any number in the text that has no placeholder.

### 2. Web UI for compliance review
A browser-based review screen (for example Streamlit or an internal web app) for the compliance officer:

- Read sections, see evaluator scores and unresolved warnings.
- Add notes, acknowledge warnings, then approve the report or return it for revision, which resumes the graph through `Command(resume=...)`.
- Download the approved JSON, PDF or Word report.
- Requires a persistent checkpointer (`PostgresSaver`), single sign-on and role-based access. Only authorized officers can approve.

### 3. Other production hardening
- Persistent checkpointing and run history in Postgres
- Monitoring of cost, latency and evaluator pass rates per run
- A regression test suite per regulator template, run on every model or prompt change
- Secrets management and vendor-approved, data-residency-compliant model hosting

## License

Internal use. Add your organization's license here.
