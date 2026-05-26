# Secure Data Sharing with Partners (SDS)

Enterprise-grade Snowflake accelerator for governed financial data exchange with fintech partners.

## Overview

This Native App provides a comprehensive Secure Data Sharing dashboard covering:

- **Executive Summary** — Partner counts, datasets, active shares, revenue, compliance, utilization
- **Access Compliance** — Compliance rates, violations, unauthorized attempts, response time SLAs
- **Data Utilization & Performance** — Utilization distribution, freshness SLA monitoring, query performance, revenue efficiency
- **Onboarding** — Pipeline status, speed distribution, health scores, agreements
- **Trends** — Monthly revenue growth, access events, compliance rate trends by region
- **Risk & Governance** — Risk scoring, violation counts, expiring agreements, anomaly detection
- **ML Predictions** — Snowflake ML Forecast & Anomaly Detection for proactive sharing management

## Architecture

| Layer | Purpose |
|-------|---------|
| **Gold Analytics** | Pre-aggregated KPI mart tables (6 tables) |
| **Semantic** | ML models (Forecast + Anomaly Detection) |
| **App** | Streamlit dashboard (SDS_DASHBOARD) |

## Installation

1. Install the app from the Marketplace listing.
2. Grant the required privileges (IMPORTED PRIVILEGES ON SNOWFLAKE DB).
3. Bind your Gold-layer KPI tables to the required references.
4. (Optional) Run `ml_schema.train_forecast_model()` and `ml_schema.train_anomaly_model()` to enable ML predictions.

## Required Tables

| Reference | Description | Key Columns |
|-----------|-------------|-------------|
| KPI_PARTNER_SHARING_SUMMARY | Partner-level summary | PARTNER_ID, PARTNER_NAME, REGION, PARTNER_TYPE, TIER, TOTAL_DATASETS, ACTIVE_SHARES, COMPLIANCE_RATE_PCT, AVG_UTILIZATION_PCT, REVENUE_GENERATED, TOTAL_RECORDS_SHARED, AVG_QUERY_DURATION_MS, TOTAL_ACCESS_EVENTS, DAYS_SINCE_ONBOARDING, EXPIRED_SHARES |
| KPI_ACCESS_COMPLIANCE | Compliance events | PARTNER_NAME, REGION, TOTAL_EVENTS, COMPLIANT_EVENTS, NON_COMPLIANT_EVENTS, COMPLIANCE_RATE, POLICY_VIOLATIONS, UNAUTHORIZED_ATTEMPTS, AVG_RESPONSE_TIME_MS |
| KPI_DATA_UTILIZATION | Dataset utilization | DATASET_ID, DATASET_NAME, PARTNER_NAME, DATASET_TYPE, UTILIZATION_PCT, DAYS_SINCE_ACCESS, IS_STALE |
| KPI_ONBOARDING_METRICS | Onboarding status | PARTNER_NAME, ONBOARDING_STATUS, DAYS_TO_FIRST_ACCESS, OVERALL_HEALTH_SCORE, AGREEMENTS_SIGNED, DATASETS_PROVISIONED |
| KPI_SHARING_TRENDS | Time-series trends | METRIC_DATE, REGION, ACTIVE_PARTNERS, TOTAL_ACCESS_EVENTS, AVG_COMPLIANCE_RATE, REVENUE_GENERATED, NEW_PARTNERS, TOTAL_RECORDS_SHARED |
| KPI_PARTNER_RISK | Risk assessment | PARTNER_ID, PARTNER_NAME, REGION, RISK_LEVEL, RISK_SCORE, COMPLIANCE_VIOLATIONS, UNAUTHORIZED_ATTEMPTS, DATA_VOLUME_ANOMALY, AGREEMENT_EXPIRING, DAYS_TO_EXPIRY |

## Permissions

- **IMPORTED PRIVILEGES ON SNOWFLAKE DB** — Required for Snowflake ML functions (FORECAST, ANOMALY_DETECTION).
- **SELECT on bound tables** — All analytics run in-place on your Snowflake warehouse.

No data leaves your account.

## Version History

| Version | Date | Notes |
|---------|------|-------|
| 1.0.0 | 2026-05-26 | Initial marketplace release |

## Publisher

Boolean Data Systems Inc.
