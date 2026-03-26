# API Repo Documentation Standards (FastAPI / Flask)

## What makes API docs different

In an API repo, the docstring *is* the API documentation. FastAPI renders route docstrings directly into Swagger UI. Flask with apispec does the same. This means undocumented routes aren't just missing internal docs — they're missing user-facing API documentation.

The contract: if a route has no docstring, the API has no documentation for that endpoint.

## Route-level documentation

Every route function needs a docstring. It should cover:
- What this endpoint does (one sentence)
- Non-obvious behavior (idempotency, side effects, async operations)
- Error conditions worth calling out (not just 500s — business logic errors like 402, 409)
- Any rate limiting or auth requirements if not obvious from decorators

**Good example (FastAPI):**
```python
@router.post("/charge", status_code=201)
async def charge_payment(body: ChargeRequest) -> ChargeResponse:
    """Initiate a charge against a saved payment method.

    Idempotent when called with the same idempotency_key — safe to retry
    on network failures. A second call with the same key returns the original
    result without re-charging.

    Returns 402 if the payment method is declined.
    Returns 409 if the idempotency_key was used with different parameters.
    """
```

**Poor example (adds no information):**
```python
@router.post("/charge")
async def charge_payment(body: ChargeRequest) -> ChargeResponse:
    """Charge payment."""  # restates the name, zero value
```

## Schema / model documentation

Pydantic models and marshmallow schemas are the API's data contract. Document them at two levels:

**Class level** — what this model represents:
```python
class ChargeRequest(BaseModel):
    """Request body for initiating a payment charge."""
```

**Field level** — use `Field(description=...)` for anything non-obvious. The description appears in the generated OpenAPI schema:
```python
class ChargeRequest(BaseModel):
    """Request body for initiating a payment charge."""
    amount: Annotated[int, Field(gt=0, description="Charge amount in cents. Minimum 1.")]
    currency: Literal["usd", "eur", "gbp"]
    idempotency_key: Annotated[str, Field(description="Unique key for safe retries. Reusing with different params raises 409.")]
```

## OpenAPI / Swagger artifacts

Recommend committing the generated `openapi.json` to the repo. This makes API contract changes visible as diffs in PRs — a change to a field's type or a new required parameter shows up explicitly rather than being buried in implementation code.

**FastAPI export pattern:**
```python
# scripts/export_openapi.py
import json
from app.main import app

with open("docs/openapi.json", "w") as f:
    json.dump(app.openapi(), f, indent=2)
```

Add to Makefile:
```makefile
.PHONY: openapi
openapi:
	python scripts/export_openapi.py
```

## Directory structure standard

```
src/
├── routers/          (or routes/, api/)
│   ├── __init__.py
│   ├── payments.py   ← routes + route docstrings
│   └── users.py
├── schemas/          (or models/)
│   ├── __init__.py
│   └── payments.py   ← Pydantic/marshmallow models with Field descriptions
├── services/
│   └── payments.py   ← business logic; most docstring effort goes here
└── README.md         ← how to run, key architectural decisions

docs/
├── generated/        ← lazydocs output
└── openapi.json      ← committed, regenerated in CI
```

## Common issues to flag in API repos

1. **Routes with no docstring** — high priority, these are user-facing
2. **Pydantic fields without descriptions on public-facing models** — these are the schema docs
3. **Service layer functions undocumented** — this is where the real business logic lives
4. **`openapi.json` absent from repo** — contract changes are invisible in PRs
5. **`docs/generated/` absent** — lazydocs not configured

## Mermaid for request flows

API routes that involve multiple service calls, webhooks, or async processing are good candidates for mermaid diagrams in the route docstring:

```python
@router.post("/webhook/stripe")
async def handle_stripe_webhook(request: Request):
    """Process incoming Stripe webhook events.

    Handles payment lifecycle events and updates internal order state.

    ```mermaid
    sequenceDiagram
        Stripe->>API: POST /webhook/stripe
        API->>API: Verify signature
        API->>DB: Update order status
        API->>Queue: Emit domain event
        API->>Stripe: 200 OK
    ```

    Returns 400 if signature verification fails (do not return 5xx — Stripe retries on 5xx).
    """
```
