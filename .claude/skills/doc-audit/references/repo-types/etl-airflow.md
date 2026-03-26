# ETL / Airflow Repo Documentation Standards

## What makes ETL docs different

In an Airflow repo, the DAG file *is* the pipeline specification. An undocumented DAG leaves operators, data consumers, and on-call engineers without the context they need to understand what data is moving where and why.

The contract: every DAG and every non-trivial task should be readable as a narrative — someone new to the codebase should be able to understand the pipeline's purpose and data lineage without running it.

## DAG-level documentation

Every DAG needs a module-level docstring. This is particularly important because Airflow renders it in the UI under the DAG's description.

The docstring should cover:
- What data this pipeline processes and produces
- Schedule and expected runtime
- Upstream dependencies (what data it needs to exist first)
- Downstream consumers (what breaks if this DAG fails)
- On-call notes — what to check first if it fails

**Good example:**
```python
"""
Customer Enrichment Pipeline

Joins raw customer events (from `customer_events` table) with CRM data
(Salesforce API) to produce the `enriched_customers` table used by
the marketing attribution model.

Schedule: Daily at 02:00 UTC (after `customer_events_ingestion` completes)
Runtime: ~25 minutes
SLA: Must complete before 04:00 UTC

Upstream: customer_events_ingestion DAG (wait_for_upstream task)
Downstream: marketing_attribution_model, customer_health_score

On-call: If Salesforce API returns 429, the DAG retries 3x with exponential
backoff. Persistent failures usually mean a Salesforce API key rotation
is needed — see runbook in ops wiki.
"""
```

**Poor example:**
```python
"""Customer ETL"""  # tells nothing useful
```

## Task-level documentation

Document tasks that contain non-obvious logic. Use the `doc_md` parameter for inline Markdown documentation that renders in the Airflow UI — this is the ETL equivalent of co-located docs:

```python
enrich_task = PythonOperator(
    task_id="enrich_with_crm",
    python_callable=enrich_customers,
    doc_md="""
    ## Enrich with CRM data

    Calls Salesforce bulk API to fetch account details for all customers
    updated in the last 24h. Uses cursor-based pagination to handle
    large result sets.

    **Idempotent**: yes — upserts on `customer_id`
    **Expected rows**: 5k-50k depending on activity
    """,
)
```

## Transform function documentation

Python functions called by PythonOperators are where most ETL logic lives. These need docstrings covering:
- What transformation is applied
- Input schema expectations (what columns/fields it expects)
- Output schema (what it produces)
- Data quality assumptions (nullability, expected ranges)

```python
def calculate_customer_ltv(df: pd.DataFrame) -> pd.DataFrame:
    """Calculate lifetime value for each customer.

    Args:
        df: Customer transactions. Must contain columns:
            - customer_id (str): unique identifier
            - transaction_amount (float): in USD, non-negative
            - transaction_date (datetime): UTC

    Returns:
        DataFrame with original columns plus:
            - ltv_90d (float): sum of transactions in last 90 days
            - ltv_365d (float): sum of transactions in last 365 days
            - ltv_all_time (float): sum of all transactions

    Note:
        Customers with no transactions return 0.0 for all LTV fields,
        not NaN. Downstream models depend on this — do not change.
    """
```

## Data lineage diagrams

For multi-step pipelines, a mermaid diagram in the DAG docstring makes lineage explicit and visible in generated docs:

```python
"""
Orders Processing Pipeline

```mermaid
graph LR
    A[(raw_orders)] --> B[validate_orders]
    B --> C[enrich_with_products]
    D[(product_catalog)] --> C
    C --> E[calculate_revenue]
    E --> F[(orders_fact)]
    E --> G[(revenue_summary)]
```
"""
```

## Directory structure standard

```
dags/
├── customer_etl.py       ← DAG definition with module docstring
├── reporting_pipeline.py
└── README.md             ← overview of all pipelines, dependencies

plugins/
├── operators/
│   ├── __init__.py
│   └── salesforce.py     ← custom operators with docstrings
└── hooks/
    └── salesforce.py

transforms/               (or utils/, lib/)
├── __init__.py
├── customer.py           ← transform functions with full docstrings
└── README.md             ← what transforms live here and their contracts

docs/
├── generated/            ← lazydocs output
└── data-lineage.md       ← high-level lineage (hand-written, links to DAG docstrings)
```

## Common issues to flag in Airflow repos

1. **DAG with no module-level docstring** — highest priority; Airflow renders this in the UI
2. **Transform functions with no input/output schema documentation** — these are data contracts
3. **No data lineage diagram** — even a simple mermaid in the DAG docstring helps enormously
4. **No `doc_md` on complex tasks** — missed opportunity for co-located task documentation
5. **`transforms/` or `utils/` with no README.md** — these directories often grow into large undocumented libraries
6. **On-call/failure behavior not documented** — what should an engineer do at 3am when this fails?
