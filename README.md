# ⚡ Nordic Energy Data Pipeline

An automated daily pipeline that collects Danish day-ahead electricity prices (DK1 and DK2) from Energinet, validates them, and stores them in AWS S3. The focus is on data quality: every day's data must be complete and correct before it's saved.

## Highlights

- **Strict validation:** 96 quarter-hour prices per area on a normal day, with the correct counts on the days when the clocks change (92 in March, 100 in October)
- **No partial data:** incomplete days are rejected and retried, never stored
- **Traceability:** the raw API response is kept next to the prepared Parquet file
- **Safe uploads:** existing files in S3 can't be overwritten with different content
- **Tested:** 8 automated tests, including the days when the clocks change, retries and upload safety

## Architecture

```text
Energinet API
    ↓
1. Extract        fetch tomorrow's prices, retry on failure
    ↓
2. Validate       reject the day if anything is wrong
    ↓
3. Prepare        consistent types, delivery date, sorted
    ↓
4. Store          raw JSON + Parquet → Amazon S3
    ↓
SQL reports (DuckDB)               🔄 In progress
    ↓
Databricks medallion layers        📋 Planned
```

## How the pipeline works

**1. Extract**
Fetches tomorrow's day-ahead prices for DK1 and DK2 from Energinet's API. Temporary failures are retried up to 4 times.

**2. Validate**
Every record is checked before anything is saved. The whole day is rejected if:

- any 15-minute price is missing. The pipeline expects 96 prices per area on a normal day, 92 when the clocks go forward in March (a 23-hour day), and 100 when they go back in October (a 25-hour day)
- any interval appears twice
- a price is empty or not a valid number
- an area other than DK1 or DK2 appears
- a timestamp is invalid or outside the delivery day

**3. Prepare**
Valid data is standardised: timestamps are stored in both UTC and Danish time, the delivery date is added, prices are stored as decimal numbers, and rows are sorted by time and area.

**4. Store**
The original API response is saved as raw JSON for traceability, and the prepared data is saved as Parquet. Both are uploaded to S3, organised by delivery date.

## Key design decisions

**Reject incomplete days instead of filling gaps.**
A guessed price can mislead any analysis built on it, so the pipeline only saves complete days. The trade-off is that data can arrive later. If the data is still incomplete after retries, the run fails on purpose, so the problem gets noticed.

**Keep the raw data.**
The original API response is stored untouched. If a bug is found in the preparation step later, all data can be rebuilt from the original.

**Validate in UTC.**
When the clocks go back in October, Danish local time repeats an hour. Checking timestamps in UTC keeps every interval unique.

**Retry with increasing waits.**
Temporary API problems are retried up to 4 times, waiting 2, 4 and 8 seconds. Permanent errors, like a wrong request, fail immediately, since retrying won't help.

**No silent overwrites.**
Each file's fingerprint is stored with it. A rerun with identical data is accepted, but different data for an existing day is refused.

## Data

| Column | Description |
|---|---|
| `TimeUTC` | Start of the 15-minute interval (UTC) |
| `TimeDK` | Same time in Danish local time |
| `PriceArea` | DK1 (West) or DK2 (East) |
| `DayAheadPriceEUR` | Price in EUR/MWh |
| `DayAheadPriceDKK` | Price in DKK/MWh |
| `DeliveryDate` | The delivery day |

S3 layout:

```text
raw/dayaheadprices/delivery_date=YYYY-MM-DD/prices.json
processed/dayaheadprices/delivery_date=YYYY-MM-DD/day_ahead_prices.parquet
```

## Getting started

```bash
git clone https://github.com/Yassdata/Nordic-energy-data-pipeline.git
cd Nordic-energy-data-pipeline
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Fetch tomorrow's prices and save them locally:

```bash
python -B scripts/energy_pipeline.py --local-output output
```

Upload to S3 (requires AWS access, see [AWS setup](docs/AWS_SETUP.md)):

```bash
export ENERGY_S3_BUCKET=your-bucket-name
python -B scripts/energy_pipeline.py --upload
```

## Tests

```bash
python -B -m unittest discover -s tests -v
```

## Status and next steps

| Step | Status |
|---|---|
| Extraction, validation, Parquet, S3 upload | ✅ Done |
| AWS Lambda deployment | ✅ Done |
| Daily scheduling and monitoring | ✅ Done |
| SQL reports: DK1 vs DK2, cheapest periods, price trends | 🔄 In progress |
| Databricks Bronze, Silver and Gold layers | 📋 Planned |
| Streamlit app | 📋 Planned |

## Data source

[Energinet – Energi Data Service](https://www.energidataservice.dk/), `DayAheadPrices` dataset.
