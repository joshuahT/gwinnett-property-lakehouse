# Gwinnett Property Lakehouse

An end-to-end data engineering project that answers one question: **are home prices in Gwinnett County, GA going up or down?**

It ingests the county tax assessor's quarterly property ownership file, cleans it, models it, and serves it through a dashboard. Infrastructure is defined as code with Terraform, and the data is processed with PySpark and SQL on Databricks, using a medallion (bronze / silver / gold) architecture.

<img width="1590" height="762" alt="image" src="https://github.com/user-attachments/assets/9ebde9c1-9c59-4851-a717-91ffa05063e5" />

---

## What it does

- Downloads the **Gwinnett County Tax Assessor "Property Ownership Database"**, which is refreshed quarterly.
- Loads the raw file untouched into a **Bronze** table.
- Cleans and reshapes it into **Silver**: one row per residential sale.
- Builds **Gold**: a star schema (`fact_sales`, `dim_parcel`) plus reporting tables for price trends, ZIP and city comparisons, and repeat-sales appreciation.
- Lets you look up a specific home by address and see its sale history.
- Feeds a Databricks AI/BI dashboard with median price by quarter, year-over-year change, and ZIP-level rankings.

## Tech stack

| Layer | Tool |
|---|---|
| Cloud | AWS (S3, IAM) |
| Platform | Databricks on AWS, Unity Catalog |
| Infrastructure as code | Terraform (AWS + Databricks providers) |
| Processing | PySpark, Spark SQL, Delta Lake |
| Visualization | Databricks AI/BI Dashboards |
| Source control | Git / GitHub (Databricks Git folders) |

## Architecture

```
 Gwinnett County site (quarterly ZIP of xlsx files)
              |
              v
   +-----------------------+
   | Volume: raw_files     |   raw xlsx stored per quarter
   +-----------------------+
              |
              v
   +-----------------------+
   | BRONZE                |   property_ownership_raw
   | raw, all strings      |   + source_quarter, ingested_at
   +-----------------------+
              |
              v
   +-----------------------+
   | SILVER                |   residential_sales
   | one row per sale      |   typed, filtered, de-duplicated
   +-----------------------+
              |
              v
   +-----------------------+
   | GOLD                  |   dim_parcel, fact_sales
   | star schema + marts   |   county / zip / city quarterly prices
   |                       |   repeat_sales, zip_appreciation
   +-----------------------+
              |
              v
   +-----------------------+
   | AI/BI Dashboard       |
   +-----------------------+

 Terraform provisions: S3 bucket, IAM role, Unity Catalog external location,
 catalog `gwinnett`, and schemas `bronze`, `silver`, `gold`.
```

### Medallion layers

**Bronze** keeps the source exactly as received, with every column stored as a string. Nothing is lost, and a bad cast can never break ingestion. Each load is tagged with `source_quarter` (for example `2026Q4`) and `ingested_at`. Loading uses a partition-scoped overwrite (`replaceWhere`), so re-running a quarter replaces only that quarter.

**Silver** turns one-row-per-parcel into one-row-per-sale:

- Filters to residential property: `PROPCLAS_DESC = 'R'` and a chosen list of `PCDESC` values (single family, townhome, condominium, duplex, triplex).
- Unpivots the three sale slots in each parcel row (`SALE1D/SALE1AMT` ... `SALE3D/SALE3AMT`) into separate rows with `stack()`.
- Casts safely with `try_cast`, drops rows with null or future dates, applies a **$10,000 minimum sale amount** to remove non-market transfers ($0 and $1 deeds), and removes duplicates on (pin, sale_date, sale_amount).
- Writes with `MERGE INTO` on (pin, sale_date, sale_amount), so reloading a quarter does not create duplicates.

**Gold** models the data for analysis:

| Table | Grain | Purpose |
|---|---|---|
| `dim_parcel` | one row per home | Address, ZIP, property type, latest appraised value |
| `fact_sales` | one row per sale | pin, sale date, quarter, sale amount |
| `county_quarterly_prices` | quarter x property group | Median price, sales count, year-over-year change |
| `zip_quarterly_prices` | quarter x ZIP x group | Same, per ZIP (hidden below 20 sales) |
| `city_quarterly_prices` | quarter x city x group | Same, per city (hidden below 20 sales) |
| `repeat_sales` | one row per resale | Hold time, total return, annualized return |
| `zip_appreciation` | year x ZIP x group | Median annualized return from repeat sales |

## Key design decisions

- **Medians, not averages.** A few very expensive sales distort an average. The median tracks the typical home.
- **Trend window starts in 2015.** An all-time median mixes very different eras. Trend tables use sales from 2015 onward.
- **The newest quarter is dropped from trends.** The latest quarterly file is incomplete, and including it would show a false price drop.
- **Small groups are hidden.** A ZIP or city with fewer than 20 sales in a quarter is excluded, because a median from a handful of sales is noise.
- **Year-over-year, not quarter-over-quarter.** Home sales are seasonal, so comparing a quarter to the same quarter a year earlier removes the seasonality.
- **Repeat-sales appreciation as a second lens.** The same house sold twice measures price change without the mix problem of comparing different homes. Resales within 180 days and implausible price ratios (over 4x) are excluded.
- **Star schema.** Splitting events (`fact_sales`) from descriptions (`dim_parcel`) avoids repeating the address on every sale and keeps the model easy to query and extend.
- **No Kafka.** The source updates quarterly, so a streaming layer would add complexity with no benefit. Batch is the right fit.
- **Unity Catalog managed tables.** Tables are governed by Unity Catalog and stored in the project's S3 bucket through an external location.
- **No long-lived credentials.** Databricks reaches S3 through an IAM role (trust policy with an external ID and self-assume), not an IAM user with access keys.

## Repository layout

```
gwinnett-property-lakehouse/
  terraform/
    versions.tf  providers.tf  variables.tf  main.tf  outputs.tf
    modules/
      s3/              # bucket, versioning, encryption, public access block
      iam/             # role + policy for Unity Catalog access to the bucket
      unity_catalog/   # external location, catalog, bronze/silver/gold schemas
  src/
    exploration/       # inspect_gwinnett_schema
    bronze/            # download + load raw data
    silver/            # clean, unpivot, merge
    gold/              # build_gold: star schema + marts + checks
  README.md
```

## Infrastructure (Terraform)

Terraform creates:

- An S3 bucket with versioning, AES256 encryption, and all public access blocked.
- An IAM role and policy that lets Unity Catalog read and write the bucket.
- A Unity Catalog external location, the `gwinnett` catalog, and the `bronze`, `silver`, `gold` schemas.

Notes from building it:

- The IAM role's self-assume statement cannot be created in the same apply as the role itself. Apply once without it, then add it and apply again.
- The storage credential is created in the Databricks console using the role ARN from `terraform output iam_role_arn`, and Terraform reads it back as a data source.
- Unity Catalog resources use a workspace-level provider with a personal access token. Account-level auth is not required.
- State and secrets are not committed. `.terraform/`, `*.tfstate*`, `*.auto.tfvars` and `.env` are gitignored. `.terraform.lock.hcl` is committed.

## How to run it

**1. Prerequisites**

- AWS account and credentials configured locally
- Databricks workspace on AWS with Unity Catalog enabled
- Terraform installed

**2. Provision infrastructure**

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars   # fill in your values
terraform init
terraform plan
terraform apply
```

Then create the storage credential in Databricks using the role ARN:

```bash
terraform output iam_role_arn
```

and apply again if you add the self-assume statement or the Unity Catalog module afterward.

**3. Load the data (Databricks notebooks, run in order)**

1. `src/bronze` - downloads the county ZIP, extracts the Property Ownership file into a Volume, and writes `gwinnett.bronze.property_ownership_raw`.
   - Downloading from gwinnettcounty.com needs a classic cluster. Serverless compute blocks that outbound DNS.
   - On the very first run, remove the `replaceWhere` option, since the table must exist before a partial overwrite.
2. `src/silver` - builds `gwinnett.silver.residential_sales`.
3. `src/gold/build_gold` - builds the Gold tables and runs the data quality checks.

**4. Build the dashboard**

Create an AI/BI dashboard on the Gold tables. Suggested widgets: median price by quarter (bar), year-over-year change (line), latest-quarter counters, hottest ZIPs, and price by ZIP over time, with property-group and ZIP filters.

## Data quality checks

Gold ends with automated checks that return true/false:

- `dim_parcel` has exactly one row per parcel.
- Every sale in `fact_sales` has a matching parcel.
- All sale amounts are positive.

Additional manual checks used during development: no duplicate (pin, sale_date, sale_amount) rows, quarters match sale dates, no ZIP or city group below the 20-sale minimum, and a hand check of year-over-year figures against the raw median prices.

## Data source and limits

- Source: [Gwinnett County Tax Assessor - Property Ownership Database](https://www.gwinnettcounty.com/government/departments/county-administrator/assessor/property-ownership-database), updated quarterly.
- Each parcel record holds only its **latest three sales**, so older history is only partially present.
- The ownership file has no square footage, bedrooms, or bathrooms. Those are in `CamaFull_Improv.xlsx` from the same ZIP and can be joined on PIN.
- Appraised values (`TOTVAL1`) are the assessor's market-side estimate, not sale prices.
- Sale prices are recorded amounts and can include non-arm's-length transfers that the $10,000 floor only partly removes.

## Roadmap

- [ ] Schedule the pipeline quarterly with a Databricks Workflow, defined in Terraform (`databricks_job`)
- [ ] Write data quality results to a table and alert on failures
- [ ] Load `CamaFull_Improv.xlsx` as a second Bronze table for price per square foot and "best value" analysis
- [ ] Unit tests with pytest and CI with GitHub Actions
- [ ] Terraform remote state in S3, resource tags, and an AWS Budget alert
- [ ] Dashboard screenshots and a short walkthrough in this README

## Cost notes

IAM is free and S3 storage for this dataset is negligible. Compute is the main cost: use a small auto-terminating cluster or a serverless SQL warehouse, and set an AWS Budget alert to catch idle EC2 or NAT gateway charges.
