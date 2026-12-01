# Snowflake & AWS | Batch ELT Pipeline

A portfolio data engineering project for transforming sales transactions into business-ready analytical datasets using AWS S3, Snowflake and Power BI.

## Architecture

```mermaid
flowchart LR
 A[Python / CSV] --> B[AWS S3]
 B --> C[Stage / Snowpipe]
 C --> D[Bronze]
 D --> E[Silver]
 E --> F[Gold]
 F --> G[Power BI]
 E -.-> H[Audit logs]
```

## Engineering design

| Layer | Responsibility |
|---|---|
| Bronze | Preserve raw sales records |
| Silver | Clean, validate and model data |
| Gold | Expose business metrics and analytical views |

The documented design uses Snowflake Streams, Tasks, stored procedures, storage integrations and notifications. Silver entities include customer_details, price_details, product_details, product_overview and fact_sales_data.

## Source data

The sales dataset contains 21 fields covering order and customer identifiers, dates, demographics, geography, products, quantity, pricing, discounts, revenue, profit, shipping, payment, satisfaction, returns and order status.

## Deployment guide

1. Configure an S3 landing location and least-privilege Snowflake storage integration.
2. Create the warehouse, database, schemas, file format, stage and Bronze table.
3. Configure Snowpipe and upload a sample CSV.
4. Deploy Silver tables, transformation procedures, Streams, Tasks and audit objects in dependency order.
5. Deploy Gold views and connect Power BI.
6. Reconcile source and target counts and test duplicate handling before enabling scheduled processing.

Review the existing SQL scripts for actual object names and dependencies. This guide is conceptual; execution has not been independently verified. Never commit credentials or account-specific secrets.

## Analytics

Revenue, profit, daily and monthly trends, product and category performance, customer contribution, returns, shipping and satisfaction.

## Next steps

Document exact deployment commands, add automated quality and retry tests, and publish measured processing latency and credit usage.

## Author

Mallela Niteesh Kumar · [Portfolio](https://niteeshgithub52.github.io/niteesh-portfolio/)

Educational portfolio project.