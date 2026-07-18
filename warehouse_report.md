# Data Warehouse Build Report

Generated: 2026-07-18T17:40:06.430952Z

## Schema Diagram

```mermaid
erDiagram
    %% =========================
    %% DIMENSIONS
    %% =========================
    dw_dim_date {
      INT date_key PK "yyyymmdd"
      DATE date_actual
      SMALLINT year
      SMALLINT quarter
      SMALLINT month
      SMALLINT day
      SMALLINT week_of_year
      SMALLINT day_of_week
      BOOLEAN is_weekend
    }

    dw_dim_customer {
      BIGINT customer_sk PK
      VARCHAR customer_id
      VARCHAR country
      VARCHAR state
      VARCHAR customer_segment
      BOOLEAN is_logged_in
      TIMESTAMP effective_from
      TIMESTAMP effective_to
      BOOLEAN is_current
    }

    dw_dim_product {
      BIGINT product_sk PK
      VARCHAR product_id
      VARCHAR category
      VARCHAR price_bucket
      DECIMAL current_unit_price_usd
      TIMESTAMP effective_from
      TIMESTAMP effective_to
      BOOLEAN is_current
    }

    dw_dim_campaign    { BIGINT campaign_sk PK  VARCHAR campaign }
    dw_dim_channel     { BIGINT channel_sk  PK  VARCHAR channel }
    dw_dim_device      { BIGINT device_sk   PK  VARCHAR device_type }
    dw_dim_browser     { BIGINT browser_sk  PK  VARCHAR browser }
    dw_dim_os          { BIGINT os_sk       PK  VARCHAR os }
    dw_dim_referrer    { BIGINT referrer_sk PK  VARCHAR referrer }
    dw_dim_shipmethod  { BIGINT shipping_method_sk PK VARCHAR shipping_method }
    dw_dim_paymethod   { BIGINT payment_method_sk  PK VARCHAR payment_method }
    dw_dim_ab_variant  { BIGINT ab_variant_sk PK VARCHAR ab_variant }

    %% =========================
    %% FACTS
    %% =========================
    dw_fact_orders {
      BIGINT order_sk PK
      VARCHAR order_id
      BIGINT customer_sk FK
      INT    order_date_key FK
      INT    ship_date_key  FK
      BIGINT channel_sk FK
      BIGINT device_sk  FK
      BIGINT browser_sk FK
      BIGINT campaign_sk FK
      BIGINT payment_method_sk FK
      BIGINT shipping_method_sk FK
      VARCHAR primary_category
      INT    num_distinct_items
      DECIMAL subtotal_usd
      DECIMAL discount_rate
      DECIMAL discount_amount_usd
      DECIMAL shipping_cost_usd
      DECIMAL tax_rate
      DECIMAL tax_amount_usd
      DECIMAL order_total_usd
      DECIMAL order_weight_kg
      INT    delivery_days
      BOOLEAN on_time_delivery
      BOOLEAN authorization_approved
      BOOLEAN returned
    }

    dw_fact_events {
      BIGINT event_sk PK
      VARCHAR event_id
      BIGINT customer_sk FK
      BIGINT product_sk  FK
      INT    event_date_key FK
      VARCHAR session_id
      VARCHAR event_type
      BIGINT channel_sk  FK
      BIGINT device_sk   FK
      BIGINT browser_sk  FK
      BIGINT os_sk       FK
      BIGINT referrer_sk FK
      BIGINT ab_variant_sk FK
      INT    page_depth
      INT    latency_ms
      INT    dwell_seconds
      DECIMAL cart_value_usd
      DECIMAL discount_rate
      DECIMAL fraud_score
      VARCHAR payment_outcome
      INT    sequence_num
      VARCHAR category
      VARCHAR promo_code
    }

    dw_fact_graph_edges {
      BIGINT edge_sk PK
      VARCHAR edge_id
      INT    event_date_key FK
      VARCHAR relationship

      BIGINT from_customer_sk FK
      BIGINT to_customer_sk   FK
      BIGINT from_product_sk  FK
      BIGINT to_product_sk    FK

      VARCHAR order_id
      VARCHAR category
      BIGINT  campaign_sk FK
      VARCHAR customer_segment
      VARCHAR region
      VARCHAR state

      DECIMAL edge_strength
      VARCHAR price_bucket
      INT     prior_interactions
      INT     dwell_seconds
      DECIMAL unit_price_usd
      INT     quantity
      BOOLEAN returned_flag
      BOOLEAN auth_approved
    }

    %% =========================
    %% RELATIONSHIPS
    %% =========================
    dw_dim_date ||--o{ dw_fact_orders : "order_date_key"
    dw_dim_date ||--o{ dw_fact_orders : "ship_date_key"
    dw_dim_date ||--o{ dw_fact_events : "event_date_key"
    dw_dim_date ||--o{ dw_fact_graph_edges : "event_date_key"

    dw_dim_customer ||--o{ dw_fact_orders : "customer_sk"
    dw_dim_customer ||--o{ dw_fact_events : "customer_sk"
    dw_dim_customer ||--o{ dw_fact_graph_edges : "from_customer_sk"
    dw_dim_customer ||--o{ dw_fact_graph_edges : "to_customer_sk"

    dw_dim_product ||--o{ dw_fact_events : "product_sk"
    dw_dim_product ||--o{ dw_fact_graph_edges : "from_product_sk"
    dw_dim_product ||--o{ dw_fact_graph_edges : "to_product_sk"

    dw_dim_campaign ||--o{ dw_fact_orders : "campaign_sk"
    dw_dim_campaign ||--o{ dw_fact_graph_edges : "campaign_sk"

    dw_dim_channel ||--o{ dw_fact_orders : "channel_sk"
    dw_dim_channel ||--o{ dw_fact_events : "channel_sk"

    dw_dim_device ||--o{ dw_fact_orders : "device_sk"
    dw_dim_device ||--o{ dw_fact_events : "device_sk"

    dw_dim_browser ||--o{ dw_fact_orders : "browser_sk"
    dw_dim_browser ||--o{ dw_fact_events : "browser_sk"

    dw_dim_os ||--o{ dw_fact_events : "os_sk"
    dw_dim_referrer ||--o{ dw_fact_events : "referrer_sk"
    dw_dim_ab_variant ||--o{ dw_fact_events : "ab_variant_sk"

    dw_dim_shipmethod ||--o{ dw_fact_orders : "shipping_method_sk"
    dw_dim_paymethod  ||--o{ dw_fact_orders : "payment_method_sk"
```

## Schema Overview

### Staging Tables
- **stg_orders_raw**: 2,500
- **stg_events_raw**: 2,500
- **stg_edges_raw**: 2,500

### Fact Tables
- **dw_fact_orders**: 2,500
- **dw_fact_events**: 2,500
- **dw_fact_graph_edges**: 2,500

### Dimension Tables
- **dw_dim_date**: 552
- **dw_dim_customer**: 7,057
- **dw_dim_product**: 2,175
- **dw_dim_channel**: 5
- **dw_dim_device**: 3
- **dw_dim_browser**: 5
- **dw_dim_os**: 5
- **dw_dim_referrer**: 6
- **dw_dim_payment_method**: 5
- **dw_dim_shipping_method**: 3
- **dw_dim_campaign**: 7
- **dw_dim_ab_variant**: 2

## Design Rationale

### 1. Why star schema?
The start will help compress data and provide efficiency in extraction.  When one value in dimension table needed to be changed, the analyst could just update the dimension table and all the report will reflect the change.  
It is better than just the flat table because it would be hard to maintain

### 2. Distribution key choices
The distribution key is based on the meaning of the grain table and how they connect to the dimension table.  This will help time-series analysis and speed up the query to reduce the chance of scanning the whole table.

### 3. Sort key choices
Sort key is based the the date of the transaction, or the natural order of the event that happen.  Compared to random sort order, the would reduce the engine to do the sorting if needed.

### 4. Materialized view purpose
The materialized view will reduce the engine to pull the actual data on-demand.  Actually when I read the RedShift Documentation, the engine would actually optimized the query by first checking if the query can utilize the materialized view first.  The engine would only pull the actual table only if materialized view can't be used.

## Performance Benchmark — Raw GROUP BY vs. Materialized View

**Before (raw GROUP BY on dw_fact_orders):**
```sql
SELECT
        order_date_key,
        COUNT(*) AS orders,
        SUM(order_total_usd) AS revenue_usd,
        AVG(order_total_usd) AS avg_order_value
    FROM public.dw_fact_orders
    GROUP BY order_date_key
    ORDER BY order_date_key;
```

**After (dw_mv_daily_revenue materialized view):**
```sql
SELECT order_date_key, orders, revenue_usd, avg_order_value
    FROM public.dw_mv_daily_revenue
    ORDER BY order_date_key;
```

**Timings (3 runs each):**

|   run |   before_seconds_raw_groupby |   after_seconds_materialized_view |   speedup_x |
|------:|-----------------------------:|----------------------------------:|------------:|
|     1 |                      2.8159  |                           2.79427 |    1.00774  |
|     2 |                      2.67237 |                           2.68991 |    0.993482 |
|     3 |                      2.67921 |                           2.74931 |    0.974502 |

Best-case (min) BEFORE: 2.672s  
Best-case (min) AFTER:  2.690s  
Speedup (min/min): 0.99x

## Analytics Capabilities

This warehouse supports:
Analyst can check periodic revenue and order-volume trend
They can check the customer segmentation and do behavior analysis
They can do pricing analysis

## Sample Query Result — Daily Revenue

**Query:**

```sql
SELECT d.date_actual, mv.revenue_usd, mv.orders, mv.avg_order_value
    FROM public.dw_mv_daily_revenue mv
    JOIN public.dw_dim_date d ON d.date_key = mv.order_date_key
    ORDER BY d.date_actual
    LIMIT 10;
```

**Result:**

| date_actual   |   revenue_usd |   orders |   avg_order_value |
|:--------------|--------------:|---------:|------------------:|
| 2024-01-01    |       4086.97 |        6 |            681.16 |
| 2024-01-02    |       2150.01 |        5 |            430    |
| 2024-01-03    |        681.74 |        6 |            113.62 |
| 2024-01-04    |        731.67 |        3 |            243.89 |
| 2024-01-05    |       1302.17 |        4 |            325.54 |
| 2024-01-06    |       4421.65 |        9 |            491.29 |
| 2024-01-07    |       2293.13 |        5 |            458.62 |
| 2024-01-09    |       1712.6  |        6 |            285.43 |
| 2024-01-10    |       2472    |        8 |            309    |
| 2024-01-11    |       4127.43 |        6 |            687.9  |
