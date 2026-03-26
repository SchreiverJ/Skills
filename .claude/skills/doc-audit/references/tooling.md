# Python Documentation Tooling

## Primary Recommendation: lazydocs

[lazydocs](https://github.com/ml-tooling/lazydocs) generates Markdown documentation from Google-style docstrings. It's simple, produces clean output, and integrates easily into any build pipeline.

**Why lazydocs over alternatives:**
- Zero config for basic use — `lazydocs src/` just works
- Outputs Markdown, not HTML — version-controllable, readable in GitHub
- Works with Google, NumPy, and reStructuredText docstring styles
- Lightweight dependency

### Standard setup

Generated docs always go to `docs/generated/`. This is the convention — recommend it every time lazydocs is absent.

**Makefile target (recommend this pattern):**
```makefile
.PHONY: docs
docs:
	lazydocs \
		--output-path="./docs/generated" \
		--overview-file="README.md" \
		--src-base-url="../../" \
		src/
```

**Or as a script** (`scripts/generate_docs.sh`):
```bash
#!/bin/bash
set -e
lazydocs \
  --output-path="./docs/generated" \
  --overview-file="README.md" \
  src/
echo "Docs generated at docs/generated/"
```

See `examples/lazydocs-setup.md` for full setup including CI integration.

---

## Docstring Format: Google Style

Recommend Google-style docstrings — they're the most readable in source and lazydocs renders them cleanly.

```python
def calculate_proration(current_plan: Plan, new_plan: Plan, days_remaining: int) -> Money:
    """Calculate the prorated credit when switching plans mid-cycle.

    The credit equals the unused portion of the current plan's cost,
    not the new plan's cost. This avoids the "upgrade cliff" where
    timing affects total out-of-pocket cost.

    Args:
        current_plan: The plan being cancelled.
        new_plan: The plan being activated (used for context only).
        days_remaining: Days left in the current billing cycle.

    Returns:
        Credit amount to apply to the next invoice.

    Raises:
        ValueError: If days_remaining is negative.

    Example:
        >>> calculate_proration(Plan.PRO, Plan.ENTERPRISE, days_remaining=15)
        Money(amount=2500, currency='usd')
    """
```

---

## Supporting Tools

### mkdocs + mkdocstrings
For teams that want an HTML docs site rather than Markdown files. Renders docstrings (including mermaid diagrams) into a browsable site.

```yaml
# mkdocs.yml
site_name: My Project
plugins:
  - mkdocstrings:
      handlers:
        python:
          options:
            docstring_style: google
```

**Recommend when:** the team wants a hosted/searchable docs site, not just Markdown in the repo.

### FastAPI / auto-generated OpenAPI
FastAPI generates `openapi.json` automatically from type hints and docstrings. No extra tooling needed — the docs are a runtime artifact.

Recommend committing `openapi.json` to the repo so API contract changes are visible in PR diffs.

### apispec + marshmallow (Flask)
For Flask APIs, `apispec` with `marshmallow` generates OpenAPI from schema classes and docstrings. Closes the gap with FastAPI's built-in generation.

---

## Standard Folder Convention

```
repo/
├── src/                    ← source code with docstrings
├── docs/
│   ├── generated/          ← lazydocs output (generated, committed)
│   ├── adr/                ← Architecture Decision Records (hand-written)
│   └── openapi.json        ← API contract (generated, committed)
└── Makefile                ← `make docs` regenerates docs/generated/
```

`docs/generated/` should be committed — it makes doc changes visible in PRs and ensures generated docs are always available without a build step.
