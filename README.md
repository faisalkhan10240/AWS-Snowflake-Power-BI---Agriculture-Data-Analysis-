# Agriculture Data Pipeline & Analytics - AWS S3, Snowflake & Power BI

## Situation & Task
Agricultural analytics teams needed an automated cloud-to-BI reporting pipeline to ingest raw seasonal crop datasets, transform environmental attributes, and analyze how rainfall, soil type, temperature, and humidity impact crop yields across regions.

## Action (Tech Stack & Workflow)
* **Tools Used:** AWS S3, AWS IAM, Snowflake (SQL), Power BI Desktop
* **Cloud & Warehouse ETL:**
  * Configured an **AWS IAM Role** (`powerbi.role`) with a secure trust relationship (`sts:AssumeRole` with `sts:ExternalId`) to authorize Snowflake access to the S3 bucket (`s3://powerbi.project/`).
  * Created a Snowflake **Storage Integration** (`PBI_Integration`), external stage, database/schema, and staging table (`agriculture`) to load raw CSV data (`data_season.csv`).
  * Executed SQL `UPDATE` transformations in Snowflake to bucket continuous rainfall measurements into `RAINFALL_GROUPS` (`Low`, `Medium` for `>=1200 and <2800`, and `High` for `>=2800`).
* **Power BI Visualization:** Connected Power BI Desktop directly to Snowflake to build a 4-visual analytical report covering annual seasonal rainfall, soil-type yield splits, crop temperature sensitivity, and regional humidity/temperature trends.

## Result & Key Business Insights
* **Top-Yielding Soil Types:** **Sandy Loam** recorded the highest total crop yield at **11.92M** (led by Rabi at 8.8M and Zaid at 2.8M), followed by **Alluvial (11.10M)** and **Red Soil (7.97M)**, compared to **Loam (5.62M)** and **Black Soil (5.60M)**.
* **Crop Yield vs. Temperature:** **Cotton**, **Coconut**, and **Ginger** generated the highest average yields among tracked crops, while **Tea**, **Cardamom**, and **Cashew** operated in higher average temperature bands.
* **Regional Climate Patterns:** **Hassan** and **Gulbarga** exhibited the highest cumulative humidity and temperature levels across tracked locations, enabling region-specific irrigation and crop-planning decisions.

## Architecture & Dashboard Previews

### Power BI Agriculture Dashboard
![Agriculture Power BI Dashboard](IMG_20250814_205200_465.PNG)

## Repository Structure
* `data_season.csv` — Raw seasonal agricultural dataset (rainfall, temperature, humidity, soil type, irrigation, crop yield, and price)
* `IMG_20250814_205200_465.PNG` — Power BI analytical dashboard preview
