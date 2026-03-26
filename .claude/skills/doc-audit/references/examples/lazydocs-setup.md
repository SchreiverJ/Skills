# lazydocs Setup Examples

## Installation

```bash
pip install lazydocs
# or add to dev dependencies:
# pyproject.toml: lazydocs = {version = ">=0.4", optional = true}
```

## Basic Makefile setup

The standard convention: generated docs always go to `docs/generated/`.

```makefile
.PHONY: docs docs-clean

docs:
	lazydocs \
		--output-path="./docs/generated" \
		--overview-file="README.md" \
		--src-base-url="../../" \
		src/

docs-clean:
	rm -rf docs/generated/
```

Run with: `make docs`

## pyproject.toml dependency setup

```toml
[tool.poetry.dependencies]
python = "^3.9"

[tool.poetry.group.dev.dependencies]
lazydocs = ">=0.4"
```

Or with pip:
```
# requirements-dev.txt
lazydocs>=0.4
```

## CI integration (GitHub Actions)

Regenerate and commit `docs/generated/` on every push to main:

```yaml
# .github/workflows/docs.yml
name: Generate Docs

on:
  push:
    branches: [main]

jobs:
  docs:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install lazydocs
      - run: make docs
      - name: Commit generated docs
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add docs/generated/
          git diff --staged --quiet || git commit -m "docs: regenerate from source"
          git push
```

## PR check — fail if docs are stale

Alternatively, require developers to regenerate docs before merging:

```yaml
# .github/workflows/docs-check.yml
name: Docs Check

on: [pull_request]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
      - run: pip install lazydocs
      - run: make docs
      - name: Check for uncommitted changes
        run: |
          git diff --exit-code docs/generated/ || \
            (echo "docs/generated/ is stale — run 'make docs' and commit" && exit 1)
```

## Expected output structure

After running `make docs`, you'll have:

```
docs/
└── generated/
    ├── README.md          ← overview index
    ├── src.payments.md    ← docs for src/payments/__init__.py
    ├── src.payments.routes.md
    └── src.auth.md
```

These files are committed to the repo. A PR that changes a public function's signature will show a diff in `docs/generated/` — making API changes visible in code review.
