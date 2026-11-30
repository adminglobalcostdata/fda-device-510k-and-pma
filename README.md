# FDA Device 510(k) & PMA: 233,950 clearances

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/fda-device-510k-and-pma) ![Licence](https://img.shields.io/badge/licence-CC0_1.0_Universal-blue) ![Records](https://img.shields.io/badge/records-234%2C201-green)

Search 233,950 US FDA medical device premarket submissions from openFDA: 176,529 510(k) clearances and 57,421 PMA approvals and supplements, with applicant company, device, product code, class, specialty, decision and dates. Embedded data, no scraping, pay per record.

## What you get
- **234,201 records**, each carrying its own `license` and `attribution` fields, ready to republish with the required credit.
- A **100-record free sample** in this repository: [`sample.jsonl`](sample.jsonl) and [`sample.csv`](sample.csv) (opens as a table on GitHub).
- The **full dataset** as a filterable API (JSON, CSV, Excel), no scraping, no login: [FDA Device 510(k) & PMA: 233,950 clearances on Apify](https://apify.com/phonic_lily/fda-device-510k-and-pma).

## One record
```json
{
  "submission_id": "510k-K861956",
  "pathway": "510k",
  "submission_number": "K861956",
  "supplement_number": null,
  "applicant": "Henley Intl.",
  "city": "Houston",
  "state": "TX",
  "country_code": "US",
  "device_name": "JELTRODE",
  "generic_name": "Electrode, Cutaneous",
  "product_code": "GXY",
  "device_class": "2"
}
```

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/fda-device-510k-and-pma').call(run_input={'maxResults': 10})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Or from the command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~fda-device-510k-and-pma/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d '{"maxResults": 10}'
```
Pricing is pay-per-record on Apify (see the Actor page); the sample here is free.

## Fields
| Field | Description |
|---|---|
| `submission_id` | Stable identifier: pathway plus submission number (and supplement). |
| `pathway` | 510k or pma. |
| `submission_number` | 510(k) K-number or PMA number. |
| `supplement_number` | PMA supplement number, null for originals and 510(k). |
| `applicant` | Applicant company. |
| `city` | Applicant city. |
| `state` | Applicant state, null if absent. |
| `country_code` | Applicant country code (510(k) only). |
| `device_name` | Device or trade name. |
| `generic_name` | Generic device type name. |
| `product_code` | FDA three-letter product code. |
| `device_class` | Device class (1, 2, 3; U unclassified, f/N other FDA values). |
| `regulation_number` | CFR regulation number. |
| `medical_specialty` | Medical specialty / advisory committee. |
| `decision_code` | FDA decision code. |
| `decision_description` | Decision text (510(k) only). |
| `submission_type` | 510(k) clearance type or PMA supplement type. |
| `expedited_review` | Y or N, null if not stated. |
| `date_received` | Date received, YYYY-MM-DD. |
| `decision_date` | Decision date, YYYY-MM-DD. |

## Data, licence and attribution
openFDA device/510k and device/pma bulk exports (https://api.fda.gov/download.json, last updated 2026-11-02 for both), merged; `pathway` is 510k or pma. openFDA content is public domain under a Creative Commons CC0 1.0 Universal dedication (https://open.fda.gov/terms/): reuse, including commercial, needs no permission. Only useful columns are kept: no street address, no contact name, no summary or approval-order text. A PMA record is one original PMA or one supplement (supplement_number set for supplements). Decision codes follow FDA (510(k): SESE substantially equivalent, etc.; PMA: APPR approved, OK30 30-day notice OK...); the source gives a decision description for 510(k) only. Dates are ISO YYYY-MM-DD. Null means the source gives no value; it is never 0 or empty. Do not rely on this data to make decisions regarding medical care.

**Licence:** CC0 1.0 Universal (public domain), U.S. Food and Drug Administration via openFDA

**Attribution:** Source: U.S. Food and Drug Administration, Device 510(k) and Premarket Approval (PMA) databases via openFDA (https://open.fda.gov/), data dated 2026-11-02. CC0 1.0 Universal per https://open.fda.gov/terms/. FDA does not endorse this product.

Snapshot date: 2026-11-22. Empty values are `null`, never 0.

## Cite this dataset
GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff).

## Feedback
Found an error or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/fda-device-510k-and-pma.html](https://adminglobalcostdata.github.io/datasets/fda-device-510k-and-pma.html).

Same theme:
- [FDA Recalls: 88,112 drug, food and device recalls](https://github.com/adminglobalcostdata/fda-product-recalls)
- [FDA Drug NDC Directory: 138,262 US drug products](https://github.com/adminglobalcostdata/fda-drug-ndc-directory)
- [France Medicines BDPM: 15,845 drugs, prices, generics](https://github.com/adminglobalcostdata/france-medicines-bdpm)
- [France Product Recalls RappelConso: 19,216 notices](https://github.com/adminglobalcostdata/france-product-recalls-rappelconso)
- [Canada Pesticide Products: 84,741 records, ARLA PPID](https://github.com/adminglobalcostdata/canada-pesticide-products)
- [Canada Vehicle Recalls 1975-2026: 147,328 rows](https://github.com/adminglobalcostdata/canada-vehicle-recalls)
