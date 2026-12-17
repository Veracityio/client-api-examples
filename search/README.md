# Search (OpenSearch Query DSL)

Many of the public Veracity endpoints — including loan search — accept a common JSON
request body that lets you express filters, sorting, pagination, and aggregations
against the underlying OpenSearch indexes.

This document describes the shape of that request body and the responses it can return.
The DSL is identical regardless of which resource you're querying; only the URL and the
field names available on the documents change.

## Endpoints covered

| Resource | Method | Path |
| --- | --- | --- |
| Loans | `POST` | `{base_url}/loan-services/loans/search` |

Other tenant-facing endpoints that accept the same DSL include collateral, remittances,
and trades — see the Swagger spec for the full list.

## A loan's records

A loan holds more than one record, told apart by `data_source`:

| Record | `data_source` | What it is |
| --- | --- | --- |
| Current | `current` | The loan's working record. One per loan, kept up to date as files are imported and as the loan is edited or recalculated |
| A source record | the source's name, e.g. `seller` or `servicing_monthly` | What one data source reported for the loan on one as-of date. A loan has one per data source and as-of date |
| A Final | `final` | An approved copy of Current for one as-of date |

**Loan search reads Current.** `POST /loan-services/loans/search` answers one result per
loan, its Current record, so no `data_source` filter is needed.

**A source record or a Final is read by its as-of date:**

```
GET {base_url}/loan-services/loans/{veracity_loan_id}/data-source/{data_source}?as_of_dt=2026-11-30
```

- The response is the loan's record of that data source dated that day, or `404` when
  it has none.
- `as_of_dt` is required for every data source but `current`. Current has no as-of date
  to pick: `GET .../data-source/current` reads it, and sending `as_of_dt` with it is
  refused (`422`).

## Request body

Every search endpoint accepts the same envelope:

```json
{
  "filter_groups": [],
  "sort": null,
  "size": 100,
  "page": 0,
  "fields": null,
  "ids": null,
  "groupby": null,
  "metrics": null,
  "include_hits": true,
  "computed": null
}
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `filter_groups` | `FilterGroup[]` | `[]` | One or more filter groups. Groups are AND-combined |
| `sort` | `string \| null` | `null` | Field name to sort by. Prefix with `-` for descending |
| `size` | `int` | `100` | Page size (max results per page) |
| `page` | `int` | `0` | Zero-indexed page number |
| `fields` | `string[] \| null` | `null` | Return only these fields. `null` returns the full document |
| `ids` | `string[] \| null` | `null` | Restrict to these document IDs |
| `groupby` | `GroupBy[] \| null` | `null` | Group results into buckets |
| `metrics` | `MetricAggregation[] \| null` | `null` | Compute metrics over the result set or per bucket |
| `include_hits` | `bool` | `true` | When `false`, skip returning hits — use this for pure aggregation queries |
| `computed` | `ComputedField[] \| null` | `null` | Values worked out for each result from the rows of one of its lists — see [Computed fields](#computed-fields) |

## Filtering

Filters are organized into groups. Within a group, filters combine using `filter_operator`
(`and` by default, or `or`). Multiple groups always combine with AND logic.

### Operators

| Operator | Meaning |
| --- | --- |
| `equals` (default) | Exact, case-insensitive match |
| `not_equals` | Anything but an exact match |
| `in`, `not_in` | The field holds one of (or none of) a list of values; `value` is a list |
| `contains` | Case-insensitive wildcard match |
| `lt`, `lte`, `gt`, `gte` | Numeric or date range |
| `is_empty`, `is_not_empty` | Field absence / presence |

### Simple AND

```json
{
  "filter_groups": [
    {
      "filters": [
        { "field": "status", "value": "active" },
        { "field": "state", "value": "CA" }
      ]
    }
  ]
}
```

### OR within a group

```json
{
  "filter_groups": [
    {
      "filter_operator": "or",
      "filters": [
        { "field": "status", "value": "active" },
        { "field": "status", "value": "pending" }
      ]
    }
  ]
}
```

### Combined AND/OR

`(status = active OR status = pending) AND amount >= 100000`

```json
{
  "filter_groups": [
    {
      "filter_operator": "or",
      "filters": [
        { "field": "status", "value": "active" },
        { "field": "status", "value": "pending" }
      ]
    },
    {
      "filters": [
        { "field": "amount", "value": "100000", "operator": "gte" }
      ]
    }
  ]
}
```

### Nested fields

Dotted field names automatically resolve against nested documents — no special syntax
required.

```json
{ "field": "subject_property.state", "value": "CA" }
```

### Filtering by document ID

Each document has a unique `document_id`. A loan search result is the loan's Current,
so its id is `{veracity_loan_id}|||current`:

```json
{
  "ids": [
    "019577a5-c8f5-7b9e-8b3a-1c2d3e4f5a6b|||current",
    "019577a5-d712-7c4e-9c2f-8a3b1d7e6f50|||current"
  ]
}
```

The `document_id` value comes back on every search response (and from the
validations record-execution endpoints as `record_document_id`), so you can copy it
straight in.

## Pagination and sorting

```json
{
  "sort": "-created_at",
  "size": 25,
  "page": 2,
  "fields": ["loan_number", "status", "balance"]
}
```

- `sort`: field name; prefix `-` for descending
- `size`: max results per page
- `page`: zero-indexed
- `fields`: source filtering — only these fields are returned per hit

## Aggregations (group by)

Use `groupby` to bucket results. Multiple entries create nested aggregations.

| `data_type` | Buckets by | Key parameters |
| --- | --- | --- |
| `string` | Distinct keyword values | `field`, `size` (default 100) |
| `date` | Date histogram | `field`, `group_type` (`day` / `month` / `year`) |
| `histogram` | Fixed numeric intervals | `field`, `interval` |
| `range` | Custom ranges | `field`, `ranges` |

### Group by string

```json
{
  "groupby": [
    { "data_type": "string", "field": "seller", "size": 500 }
  ],
  "include_hits": false
}
```

### Group by date

```json
{
  "groupby": [
    { "data_type": "date", "field": "created_at", "group_type": "month" }
  ],
  "include_hits": false
}
```

### Group by histogram

```json
{
  "groupby": [
    { "data_type": "histogram", "field": "balance", "interval": 50000 }
  ],
  "include_hits": false
}
```

### Group by range

```json
{
  "groupby": [
    {
      "data_type": "range",
      "field": "balance",
      "ranges": [
        { "to": 100000 },
        { "from": 100000, "to": 500000 },
        { "from": 500000 }
      ]
    }
  ],
  "include_hits": false
}
```

## Metrics

Available metric types: `sum`, `avg`, `min`, `max`, `median`, `value_count` (how many
values the field has) and `weighted_avg` (which also takes a `weight_field`).

`sum`, `avg`, `min`, `max` and `median` are exact and come back as decimal text
(`"125000000.5"`), so no precision is lost on large amounts.

Metrics may be used **with or without** `groupby`:
- Without `groupby` — computed across all matching documents
- With `groupby` — computed per bucket (at every nesting level)

```json
{
  "groupby": [{ "data_type": "string", "field": "seller" }],
  "metrics": [
    { "field": "balance", "metric": "sum", "name": "total_balance" },
    { "field": "balance", "metric": "avg", "name": "avg_balance" },
    { "field": "rate", "metric": "min", "name": "min_rate" }
  ],
  "include_hits": false
}
```

If `name` is omitted, it defaults to `{field}_{metric}` (e.g. `balance_sum`).

## Computed fields

A computed field is a value worked out for each result, at the time of the search, from
the rows of one of its lists — for example how many borrowers a loan has, or the average
FICO across them. Nothing has to be stored for it.

```json
{
  "computed": [
    { "name": "borrower_count", "list": "borrower", "metric": "count" },
    { "name": "avg_fico", "list": "borrower", "field": "fico", "metric": "avg" },
    {
      "name": "weighted_fico",
      "list": "borrower",
      "field": "fico",
      "metric": "weighted_avg",
      "weight_field": "income"
    }
  ],
  "fields": ["loan_number"]
}
```

Every entry takes `name` (the key the value comes back under — lowercase letters, digits
and underscores), `list` (the list to read) and `metric`:

| `metric` | Also takes | Gives, for each result |
| --- | --- | --- |
| `count` | — | The number of rows in the list |
| `sum` | `field` | The total of the field across the rows |
| `avg` | `field` | The average across the rows |
| `min` | `field` | The smallest value |
| `max` | `field` | The largest value |
| `median` | `field` | The middle value |
| `weighted_avg` | `field`, `weight_field` | The field averaged across the rows, weighted by another field on the row |

Each value appears on every result under its `name`:

```json
{
  "response_type": "hits",
  "total": 2,
  "results": [
    { "loan_number": "L-000123", "borrower_count": 2, "avg_fico": "712.5", "weighted_fico": "718.25" },
    { "loan_number": "L-000456", "borrower_count": 0, "avg_fico": null, "weighted_fico": null }
  ]
}
```

- A `count` is a whole number, and `0` when the list is empty.
- Every other value is exact and comes back as decimal text. It is `null` when no row
  holds a number.
- A computed `name` can be used as a metric's `field` (or `weight_field`) and as a
  `groupby` field of type `string`, `histogram` or `range` — for example the total number
  of borrowers across the loans, or loans grouped by how many borrowers they have.
- Only a `count` can be used in a filter, with `equals`, `not_equals`, `lt`, `lte`, `gt`
  or `gte` and a whole number: `{ "field": "borrower_count", "value": "2", "operator": "gte" }`.
- A computed field cannot be used in `sort`.

## Response shapes

Responses are discriminated by `response_type`. There are three shapes.

### `hits` — standard search results

Returned when there is no `groupby` and no top-level `metrics`.

```json
{
  "response_type": "hits",
  "total": 2,
  "results": [
    {
      "document_id": "019577a5-c8f5-7b9e-8b3a-1c2d3e4f5a6b|||current",
      "opensearch_score": 1.0,
      "loan_number": "L-000123",
      "status": "active",
      "balance": 250000,
      "state": "CA"
    },
    {
      "document_id": "019577a5-d712-7c4e-9c2f-8a3b1d7e6f50|||current",
      "opensearch_score": 0.8,
      "loan_number": "L-000456",
      "status": "active",
      "balance": 175000,
      "state": "TX"
    }
  ]
}
```

### `grouped` — bucketed aggregation results

Returned when `groupby` is specified.

```json
{
  "response_type": "grouped",
  "total": 500,
  "group_fields": ["seller"],
  "results": [
    {
      "key": "Acme Lending",
      "doc_count": 312,
      "metrics": {
        "total_balance": { "agg_type": "sum", "value": "78000000" },
        "avg_balance":   { "agg_type": "avg", "value": "250000" }
      },
      "children": []
    }
  ]
}
```

Nested `groupby` populates `children`:

```json
{
  "response_type": "grouped",
  "total": 500,
  "group_fields": ["seller", "created_at"],
  "results": [
    {
      "key": "Acme Lending",
      "doc_count": 312,
      "metrics": { "total_balance": { "agg_type": "sum", "value": "78000000" } },
      "children": [
        { "key": "2024-01", "doc_count": 95,  "metrics": { }, "children": [] },
        { "key": "2024-02", "doc_count": 217, "metrics": { }, "children": [] }
      ]
    }
  ]
}
```

### `metric` — metrics-only

Returned when `metrics` are specified without `groupby`.

```json
{
  "response_type": "metric",
  "total": 500,
  "results": {
    "total_balance": { "agg_type": "sum",   "value": "125000000" },
    "avg_balance":   { "agg_type": "avg",   "value": "250000" },
    "min_rate":      { "agg_type": "min",   "value": "3.25" }
  }
}
```

## Example: query KKR loans

[`query_loans.py`](./query_loans.py) — filters KKR loans on the `desk` field, sorts by
original balance (largest first), and projects a focused set of fields per hit. The
field names come from the KKR position mappings in [`../mappings.py`](../mappings.py).

```python
"""Query KKR loans via the OpenSearch-backed search endpoint.

Endpoint:
    POST {VERACITY_BASE_SERVICE_URL}/loan-services/loans/search
"""

from __future__ import annotations

import sys
from pathlib import Path

import requests

sys.path.insert(0, str(Path(__file__).resolve().parent.parent))
from _shared import auth_headers, dump, env, save_output
from auth.service_account import get_service_access_token


def main() -> None:
    base_url = env("VERACITY_BASE_SERVICE_URL")
    token = get_service_access_token()

    query_body = {
        "filter_groups": [
            {
                "filters": [
                    {"field": "desk", "value": "RPL"},
                ]
            }
        ],
        "sort": "-orig_bal",
        "size": 25,
        "page": 0,
        "fields": [
            "tenant_loan_id",
            "seller_name",
            "desk",
            "sub_desk",
            "position_status",
            "orig_bal",
            "settle_dt",
            "property_info.0.property_state",
        ],
    }

    url = f"{base_url}/loan-services/loans/search"
    dump(f"POST {url}", query_body)

    response = requests.post(
        url,
        json=query_body,
        headers=auth_headers(token),
        timeout=60,
    )
    response.raise_for_status()
    body = response.json()

    dump("Response", body)
    save_output(__file__, body)


if __name__ == "__main__":
    main()
```
