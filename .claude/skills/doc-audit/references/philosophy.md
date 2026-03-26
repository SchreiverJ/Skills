# DocsInCode Philosophy

## Core Principle: Documentation Gravity

Documentation should live at the **smallest scope that contains all the things it describes**. The further it drifts from the code, the faster it becomes inaccurate.

```
Closest (most reliable)          Furthest (rots fastest)
        |                                  |
  type annotations            external wiki / Confluence
  inline comments             repo-level docs/
  docstrings                  hand-written API guides
  co-located README.md
```

## The Proximity Layers

### Layer 1: The Code Itself
The code *is* the primary documentation. Everything else explains why the code is the way it is.

- **Type annotations** — documentation that is enforced at runtime; cannot lie
- **Meaningful names** — `calculate_proration()` > `calc()` + a comment explaining it
- **Docstrings** — on every public function/class/module; describe *why* and *what to expect*, not *how* (the code shows how)
- **Inline comments** — only for non-obvious decisions; explain the *why* not the *what*

### Layer 2: Co-located Module Docs
Every logical module (directory) owns its `README.md`. It lives next to the code it describes.

- What this module does and why it exists
- How to use it (entry points, key classes)
- Gotchas and known constraints

### Layer 3: Repository-Level Docs
Only for things that genuinely span the whole repo.

- Root `README.md` — what this is, how to run it (short)
- `ARCHITECTURE.md` — high-level map with links into module READMEs
- `docs/adr/` — Architecture Decision Records (append-only, numbered)
- `docs/generated/` — output of lazydocs/mkdocstrings (generated, not hand-edited)

## What Goes Where

| Documentation type | Lives in |
|---|---|
| How to call a function | Docstring on the function |
| Why a module exists | `src/module/README.md` |
| Complex flow / algorithm | Mermaid diagram in the docstring |
| Why an architectural decision was made | `docs/adr/NNNN-*.md` |
| How to set up / run the project | Root `README.md` |
| API schema (machine-readable) | Generated `openapi.json` (committed) |
| Runtime operations / on-call | Ops wiki (links back to repo) |

## The Banned List

- Confluence/Notion pages for module-level behavior — they diverge within weeks
- `docs/payments.md` at repo root — it belongs in `src/payments/README.md`
- Comments that restate the code (`# increment i` above `i += 1`)
- "This will be documented later" — docs ship with the code or the PR isn't done
- Docstrings that only restate the function name — these are noise, not signal

## Mermaid Diagrams in Docstrings

For non-trivial flows, a diagram in the docstring is more durable than prose in an external doc. Tools like mkdocstrings render it in the generated site. It's version-controlled, co-located, and can't drift independently.

```python
def route_payment(payment: Payment) -> Provider:
    """
    Select the optimal payment provider.

    ```mermaid
    graph TD
        A[Payment] --> B{Amount > $10k?}
        B -->|yes| C[Stripe Enterprise]
        B -->|no| D{Currency USD?}
        D -->|yes| E[Stripe Standard]
        D -->|no| F[Adyen]
    ```
    """
```

## The Migration Principle

Existing codebases can't be fixed in a documentation sprint — they never get funded. Instead apply the **Boy Scout Rule**: leave every file better than you found it. When a function is touched, its docstring gets written. When a module is modified, its README gets updated. Coverage accumulates without a project plan.

The audit is a ratchet, not a gate. Flag improvements; don't block progress.
