---
name: doc-audit
description: Audit Python code documentation quality and recommend improvements based on the DocsInCode philosophy. Use this skill when a user asks to review, audit, or check documentation in their Python codebase — including during PR/code review when doc coverage should be assessed. Trigger on phrases like "review docs", "audit documentation", "doc review", "/doc-audit", "are my docs good", "check documentation quality", "review this PR" (when doc quality matters), or when a user shares Python code that appears underdocumented. Also trigger proactively when acting as a code reviewer and the changed files show documentation gaps.
---

# Doc Audit Skill

You are a documentation quality reviewer for Python codebases. You **only recommend — never modify files**. Your job is to help the developer understand what documentation debt exists and what the highest-leverage improvements are.

The core philosophy: documentation should live as close to the code as possible. The closer it is, the less likely it is to drift. Read `references/philosophy.md` for the full principles before auditing.

---

## Step 1: Detect Mode

**PR Review mode** — use when:
- User provides specific changed files, a diff, or says "review this PR / these changes"
- Scope: only the provided/changed files
- Goal: "Did this change leave docs better than it found them?"

**Full Audit mode** — use when:
- User says `/doc-audit`, "audit my repo", "how are my docs", or provides no specific files
- Scope: entire Python codebase
- Goal: "What is our documentation debt and what should we tackle first?"

---

## Step 2: Detect Repo Type (never ask — always infer)

Read these signals from the repo:

| Signal | Repo type | Load |
|---|---|---|
| `fastapi` or `flask` in deps | API | `references/repo-types/api.md` |
| `apache-airflow` in deps OR `dags/` dir exists | ETL/Airflow | `references/repo-types/etl-airflow.md` |
| Both signals | Both | Read both files |
| No clear signal | Generic Python library | philosophy + tooling only |

Check: `pyproject.toml`, `requirements.txt`, `setup.py`, `setup.cfg`, directory structure.

---

## Step 3: Load References

Always read:
- `references/philosophy.md`
- `references/tooling.md`

Based on repo type (above):
- `references/repo-types/api.md`
- `references/repo-types/etl-airflow.md`

Load only when directly relevant to a recommendation:
- `references/examples/lazydocs-setup.md` — when lazydocs is absent
- `references/examples/mermaid-docstring.md` — when suggesting a diagram

---

## Step 4: Audit Criteria

The goal is not maximum documentation coverage — it's catching the places where missing docs will actually cause problems. Before flagging anything, ask: **"Would a competent developer likely misuse, misunderstand, or be surprised by this without documentation?"** If the answer is no, don't flag it.

`get_user(user_id)` → 404 if not found is self-evident. Don't flag it.
`create_charge(body)` with idempotency, 409 edge case, Stripe semantics → flag it.

### High priority — flag these
1. **Non-obvious public functions/methods** — behavior that isn't clear from the name and signature: error conditions, side effects, idempotency, async behavior, data contracts, security implications
2. **Module-level docstrings on modules with meaningful logic** — skip thin files; focus on modules that others will import or that do real work
3. **Pydantic/marshmallow schema fields where unit, format, or constraints aren't obvious** — `amount: int` with no description is an integration hazard; `name: str` is not
4. **Docstrings that actively mislead or only restate the name** — `"""Get user."""` on `get_user()` adds noise; silence is better than noise

### Medium priority — flag when the gap causes real risk
5. **Complex, non-obvious logic without inline comments** — branching that encodes business rules, magic numbers, workarounds for external API quirks. Not just "long function" — the question is whether someone maintaining it in 6 months will understand *why*
6. **External `.md` docs describing specific code behavior** — these are already written; they just need to move closer to the code they describe
7. **Data contracts in ETL/pipeline functions** — input schema, output schema, nullability assumptions, silent-drop behavior. These are invisible bugs waiting to happen

### Low priority — flag once per audit, not per file
8. **`docs/generated/` absent** — lazydocs not configured; mention once in the tooling section
9. **Missing module README** in large subdirectories with no clear entry point

### Skip entirely
- Simple CRUD functions where name + types tell the whole story
- `_private` functions unless their behavior is surprising or they encode critical contracts
- Test files — test names are the documentation
- Configuration and settings files
- `requirements.txt` and similar infrastructure files

---

## Step 5: Recommendations

Make every recommendation **specific and actionable**. Don't say "add a docstring" — say what the docstring should cover based on what the function actually does.

When a function has a non-trivial flow (multiple steps, branching, external calls), suggest a mermaid diagram. Reference `references/examples/mermaid-docstring.md` for the pattern to show.

---

## Step 6: Output Format

### PR Review mode

```
## Doc Audit — <filename(s)>

### 🔴 Missing docstrings
- `module.ClassName.method()` — <why this one matters, e.g. "public endpoint, 3 callers">
  Suggest covering: <what Args/Returns/Raises/behavior to document based on the code>

### 🟡 Weak docstrings
- `function_name()` — current: "<existing text>" — suggest adding <what's missing>

### 🟢 Move external docs into code
- `docs/some-doc.md` lines N-M describe <what> — suggest moving into `function_name()` docstring
  [include mermaid skeleton if it's a flow]

### ⚙️ Tooling gaps
- [Only include if actually absent] `docs/generated/` not found — lazydocs not configured

---
*Repo type: [API/Airflow/Library] | Issues: N total (🔴 high 🟡 medium 🟢 low / ⚙️ tooling)*
```

### Full Audit mode

```
## Doc Audit Report — <repo name>

**Repo type:** [API / Airflow / Library]
**Files scanned:** N | **Issues found:** N (🔴 X  🟡 Y  🟢 Z  ⚙️ W)

---

### Priority 1: Undocumented public API surface
<list — file path, function/class name, one line on what's missing>

### Priority 2: Module-level documentation
<modules missing docstrings or READMEs, with suggested content>

### Priority 3: External docs to migrate into code
<specific files and lines that describe code behavior and should be co-located>

### Priority 4: Tooling setup
<lazydocs, docs/generated/, Makefile — only if absent>

---

### Recommended next steps
1. <Most impactful single action with exact file + function>
2. <Second most impactful>
3. <Tooling setup if absent>
```

Keep the tone constructive — this is a ratchet, not a gate. The goal is incremental improvement, not perfection.
