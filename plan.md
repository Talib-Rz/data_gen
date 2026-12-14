# Synthetic Structured Data Generator – Plan

## 1. Goal
Take whatever artifacts a client/enterprise gives us (CSV, Excel with multiple sheets, JSON, TXT, written notes, Word, PowerPoint, PDF…), understand the data, its schema and the relationships between data points, and produce a **synthetic replica** that looks and behaves like the client data but contains **no real records**. The output is structured data only (CSV / Excel, one or many files, any row volume e.g. lakhs) for experiments, agent testing and demos.

## 2. User Flow (human-in-the-loop)
1. **Upload inputs** – any mix of files (and optional free-text description of what they want).
2. **Understand** – parse, profile and infer schema, semantics and relationships.
3. **Propose schema** – tables, columns, types, keys, constraints, distributions.
4. **User reviews/edits schema** – approve or change (chat or editable UI table).
5. **Clarifying questions** – the system asks targeted questions to confirm business logic (e.g. "Is `order_date` always ≤ `ship_date`?", "Can a customer have multiple accounts?").
6. **Propose final generation logic** – rules, correlations, distributions, volumes, formats.
7. **User approves** (or edits again → loop back).
8. **Generate** – build synthetic data at requested scale (e.g. 5 lakh rows) and format.
9. **Validate + deliver** – quality/privacy report, download CSV(s) / Excel file(s) / ZIP.

## 3. Architecture

```
UI (Streamlit first, React later)
        │
FastAPI / Python service  ──  Session store (state, files, approved schema)
        │
LangGraph orchestrator (agents + human approval checkpoints)
   ├─ Ingestion agent        (file → normalized content)
   ├─ Profiling agent        (stats, types, keys, relationships)
   ├─ Schema-proposal agent  (LLM + profiler output → schema JSON)
   ├─ Clarification agent    (generates questions, applies answers)
   ├─ Logic-spec agent       (rules/correlations → generation spec)
   ├─ Generator engine       (deterministic, scalable, no LLM per row)
   └─ Validation/Privacy agent
        │
Output writer (CSV / XLSX / ZIP)
```

**Stack:** Python, LangChain + LangGraph, an LLM (OpenAI/Azure OpenAI/etc., configurable), pandas/Polars, Pydantic, Streamlit (MVP) → React (optional later).

## 4. Components

### 4.1 Ingestion (multi-format)
| Input | Library |
|---|---|
| CSV / TSV | pandas / polars |
| Excel (multi-sheet) | openpyxl, pandas |
| JSON / JSONL | pandas `json_normalize` |
| TXT / notes / MD | plain read → LLM extraction |
| Word (.docx) | python-docx |
| PowerPoint (.pptx) | python-pptx |
| PDF | pdfplumber / pypdf |

Output: a unified `SourceBundle` – tabular sources as DataFrames (sampled if large) + unstructured text chunks. Unstructured text is passed to the LLM to extract entities, fields, business rules and relationships ("knowledge").

### 4.2 Profiling (no LLM, deterministic)
Per column: inferred type, null %, cardinality, min/max, distribution (histogram / top-k categories), regex patterns (email, phone, ID formats), date ranges. Across columns/tables: candidate PKs, FK detection (value overlap), correlation matrix, functional dependencies (e.g. city → state), conditional distributions.
**Privacy:** only aggregates and masked samples are sent to the LLM – never full raw rows.

### 4.3 Schema proposal
LLM combines profile + text knowledge + user's stated goal → `SchemaSpec` (Pydantic/JSON):
```
tables[]: name, description, row_ratio
  columns[]: name, type, semantic_type (name, email, amount, date…), nullable, unique,
             distribution, allowed_values, format/regex
relationships[]: parent.col → child.col, cardinality (1:1, 1:N, M:N)
constraints[]: cross-column rules (a <= b, derived fields, sum checks)
```
Shown to user in an editable form; changes produce a new version.

### 4.3.1 Clarification loop
Agent lists ambiguities/low-confidence inferences and asks concise questions (multiple choice where possible). Answers update the spec. Repeat until no open questions, then render a human-readable **Final Logic Summary** for approval.

### 4.4 Generation engine
- Driven entirely by the approved `GenerationSpec` – **LLM does not generate rows** (cost, speed, privacy).
- Libraries: Faker (names, addresses, etc.), NumPy/SciPy (distributions), SDV / Gaussian copula or CTGAN for statistical fidelity (optional per table), custom rules engine for constraints.
- Order: parent tables first → child tables (FK integrity) → derived columns → constraint enforcement → null injection per profile.
- Scalable: chunked/vectorised generation with Polars/NumPy, seeded for reproducibility; handles lakhs/millions of rows.
- LLM is used only to produce things like realistic categorical vocabularies or domain-specific value lists, and to translate user rules into code-safe rule DSL.

### 4.5 Validation & privacy
- Fidelity: column distribution comparison (KS test / category share), correlation diff, FK integrity, constraint pass-rate.
- Privacy: exact-match check against source rows, nearest-neighbour distance, drop/regenerate leaking rows.
- Produce a short quality report shown with the download.

### 4.6 Output
User picks: number of rows per table, format (CSV / Excel), single or multiple files. Excel = one sheet per table or separate workbooks; large tables split across files/sheets (Excel limit 1,048,576 rows). Bundled as ZIP.

## 5. Repository Layout (proposed)
```
data_gen/
├─ app/                 # Streamlit UI
├─ api/                 # FastAPI (later, for React)
├─ core/
│  ├─ ingestion/        # per-format loaders
│  ├─ profiling/
│  ├─ schema/           # Pydantic models, versioning
│  ├─ agents/           # LangGraph graph, prompts
│  ├─ generation/       # engine, rules, distributions
│  ├─ validation/
│  └─ export/
├─ tests/
├─ examples/            # sample inputs
├─ pyproject.toml
└─ plan.md
```

## 6. Milestones
1. **M1 – Foundations:** repo setup, Pydantic spec models, ingestion for CSV/Excel/JSON/TXT, profiler.
2. **M2 – Schema proposal:** LLM schema agent, Streamlit upload + schema review/edit.
3. **M3 – Clarification & approval:** LangGraph graph with human-in-the-loop checkpoints, Q&A loop, final logic summary.
4. **M4 – Generator:** Faker + distributions + FK/constraint handling, CSV/Excel export, row-count/format options.
5. **M5 – Validation:** fidelity + privacy report.
6. **M6 – More inputs:** DOCX/PPTX/PDF, multi-sheet relationships, large-scale performance.
7. **M7 – Optional:** React frontend + FastAPI, auth, saved projects/templates, SDV/CTGAN models.

## 7. Risks & Mitigations
| Risk | Mitigation |
|---|---|
| Real data leaking to LLM/output | Send only aggregates/masked samples; leakage check; allow local/private LLM |
| LLM hallucinated schema | Always user-confirmed; profile-grounded prompts; confidence scores |
| Poor relationship/correlation fidelity | Statistical profiling + copula models; validation report |
| Huge files | Sampling, chunked reading, Polars |
| Ambiguous business logic | Clarification loop before generation |

## 8. Success Criteria
- Any supported input yields a reviewable schema in one pass.
- Approved spec generates data with FK integrity 100% and constraint pass-rate ≥ 99%.
- Distribution/correlation similarity within agreed thresholds; zero exact real-row matches.
- Generates ≥ 5 lakh rows in minutes and exports to CSV/Excel.

## 9. Open Questions
- Which LLM provider (cloud vs. on-prem for sensitive clients)?
- Typical data volumes and number of tables per client?
- Need for saved/reusable schemas per client?
- Streamlit only, or React UI required for production?
