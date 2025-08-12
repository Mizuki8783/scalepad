## Analytics Pipeline with BigQuery × dbt × GA4

This repository contains an end-to-end project that models Google Analytics 4 export data in BigQuery and performs marketing and customer insight analysis using Jupyter Notebook. It reproduces a practical workflow from data extraction → transformation → mart creation → visualization/analysis.

---

## Project Overview
![プロジェクト概要](assets/project-overview.png)
- **Data Source**: [Public Google Analytics Data](https://developers.google.com/analytics/bigquery/web-ecommerce-demo-dataset)
- **Data Platform**: BigQuery
- **Transformation/Modeling**: dbt Core + `Velir/ga4` package (predefined GA4 models)
  - Key point: Overrode parts of the standard models to work with schema differences in the provided sample dataset
- **Notebook**: Visualization and analysis in Jupyter Notebook

---

## Step-by-step Implementation
1) **GCP and dbt setup**
   - Prepare a BigQuery project/dataset and connect via dbt Core from local
   - Manage auth and execution settings in `dbt_project/profiles.yml` based on environment variables (loaded from `.env`)

2) **Load the GA4 public dataset into BigQuery**
   - Copy the public sample GA4 dataset into your own BigQuery project to use as a raw dataset for analysis

3) **Normalize GA4 using predefined models in dbt**
   - Add `Velir/ga4` under `dbt_packages` ([packages.yml](mdc:dbt_project/packages.yml))
   - Because the public sample data is older and conflicts with the package, override `base_ga4__events` to match the sample schema differences
     - Disable original: `+enabled: false` in [dbt_project.yml](mdc:dbt_project/dbt_project.yml)
     - Override implementation: [base_ga4__events.sql](mdc:dbt_project/models/overrides/staging/base/base_ga4__events.sql)
     - Main adjustments:
       - Exclude newer fields like `device.browser` and replace with `device.web_info.*`
       - Extract and normalize UTM-like `source/medium/campaign/...` from `event_params`
       - Extract session information such as `ga_session_id` / `ga_session_number` and implement de-duplication
       - Adopt incremental processing on the date partition (`event_date_dt`) using `insert_overwrite`

4) **Create facts/dimensions (marts)**
   - Generate daily session metrics and attribute tables from the package models

5) **Analyze with Jupyter Notebook**
   - The notebook uses the following main tables:
     - `fct_ga4__sessions_daily` (session metrics: pageviews, engagement, etc.)
     - `dim_ga4__sessions_daily` (attributes such as channel grouping and date)
   - Load from BigQuery into the notebook and visualize by time series, channel, and segment (new/returning)
   - Notebook: [data_analysis.ipynb](mdc:data_analysis.ipynb)

---

## Analysis Summary (excerpt)
- **Traffic by channel**: Direct / Organic Search / Referral are the main sources. There are periods where multiple channels peak simultaneously, suggesting a lift from broad initiatives such as sales or new product releases.
- **Seasonality**: A dip is observed at year-end, implying the impact of seasonal events or paused campaigns.
- **New vs. returning segments**: A high share of new users, with relatively higher engagement among new users. There is room for improvement in re-engagement/activation for returning users (e.g., remarketing, onboarding enhancements).
- **Operational implications**: There is a non-trivial amount of `Unassigned`, so improve measurement accuracy by refining UTM and channel definitions. For Referral, identify and deepen relationships with high-quality partners.

---

## Repository Structure
- [run_dbt.sh](mdc:run_dbt.sh): Loads environment variables and executes dbt
- [dbt_project.yml](mdc:dbt_project/dbt_project.yml): Variables and model settings (including disabling GA4 package models)
- [profiles.yml](mdc:dbt_project/profiles.yml): BigQuery connection settings (via environment variables)
- [packages.yml](mdc:dbt_project/packages.yml): Dependency definition for `Velir/ga4`
- [base_ga4__events.sql](mdc:dbt_project/models/overrides/staging/base/base_ga4__events.sql): Override implementation of the GA4 event base table
- [data_analysis.ipynb](mdc:data_analysis.ipynb): Visualizations for marketing channels and new/returning analysis

---

## References
- dbt models for GA4: [Velir/ga4 package](https://hub.getdbt.com/Velir/ga4/latest/)
