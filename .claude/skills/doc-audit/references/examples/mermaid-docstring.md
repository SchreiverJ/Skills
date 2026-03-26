# Mermaid Diagrams in Python Docstrings

## Why diagrams in docstrings

A flow diagram co-located with the code it describes is more durable than an external doc. It's version-controlled with the function, shows up in PR diffs when the flow changes, and renders in the generated docs site (mkdocstrings + mkdocs supports mermaid natively).

The goal: use a diagram when prose would take a paragraph to describe what a diagram shows in seconds.

## Basic pattern

Wrap mermaid in a fenced code block inside the docstring:

```python
def process_refund(order_id: str, reason: RefundReason) -> RefundResult:
    """Process a full or partial refund for a completed order.

    Refund eligibility is checked before any payment provider calls.
    Partial refunds are only available within 30 days of purchase.

    ```mermaid
    graph TD
        A[order_id] --> B{Order exists?}
        B -->|no| C[raise OrderNotFound]
        B -->|yes| D{Within refund window?}
        D -->|no| E[raise RefundWindowExpired]
        D -->|yes| F{Full or partial?}
        F -->|full| G[Stripe: full refund]
        F -->|partial| H[Stripe: partial refund]
        G --> I[Update order status]
        H --> I
        I --> J[Return RefundResult]
    ```

    Args:
        order_id: The order to refund.
        reason: Reason code used for reporting and Stripe metadata.

    Returns:
        RefundResult with refund_id and amount_refunded.

    Raises:
        OrderNotFound: If order_id doesn't exist.
        RefundWindowExpired: If more than 30 days have passed.
    """
```

## Sequence diagrams for API interactions

Use `sequenceDiagram` when documenting calls between systems:

```python
@router.post("/webhook/stripe")
async def handle_stripe_webhook(request: Request) -> dict:
    """Handle incoming Stripe webhook events.

    ```mermaid
    sequenceDiagram
        Stripe->>API: POST /webhook/stripe
        API->>API: Verify HMAC signature
        API->>DB: Upsert payment record
        API->>Queue: Publish PaymentUpdated event
        API->>Stripe: 200 OK
    ```

    Returns 400 on signature failure. Do not return 5xx — Stripe
    retries on 5xx which would cause duplicate processing.
    """
```

## Data lineage in ETL

Use `graph LR` for data flow in DAG docstrings:

```python
"""
Customer Attribution Pipeline

Attributes marketing spend to customer acquisitions using last-touch model.

```mermaid
graph LR
    A[(raw_events)] --> B[filter_conversion_events]
    C[(ad_spend)] --> D[normalize_spend]
    B --> E[join_attribution]
    D --> E
    E --> F[calculate_roas]
    F --> G[(attribution_report)]
```

Schedule: Daily 03:00 UTC | Runtime: ~15min
"""
```

## When to suggest a diagram

Recommend adding a mermaid diagram when a function/class/DAG has:
- **3+ steps** that execute conditionally or in sequence
- **Multiple external system calls** (DB, API, queue)
- **Branching logic** that determines different outcomes
- **Data flowing through multiple transforms**

Don't suggest diagrams for simple CRUD functions or linear 2-step processes — prose is cleaner there.

## Rendering support

| Tool | Mermaid support |
|---|---|
| mkdocs + mkdocstrings | Yes, with `pymdownx.superfences` |
| GitHub markdown renderer | Yes (native since 2022) |
| lazydocs | Outputs markdown — renders on GitHub |
| VS Code | With Markdown Preview Mermaid extension |

**mkdocs.yml setup for mermaid:**
```yaml
markdown_extensions:
  - pymdownx.superfences:
      custom_fences:
        - name: mermaid
          class: mermaid
          format: !!python/name:pymdownx.superfences.fence_code_format
```
