# Findings

Data source: [Himalayas public jobs API](https://himalayas.app/api). This is a remote-job search sample filtered for India eligibility, not all jobs in India.

Successful pulls: 9. The latest API search reported 433 keyword candidates; the title filter retained 37 distinct analyst listings.

The collector keeps data analyst, analytics analyst, and business-intelligence analyst titles; content-only matches are excluded.

## Most frequently detected skills

Counts are from the latest pull (37 listings); a listing may mention multiple skills.

- SQL: 30 listings (81.1%).
- Data visualization: 27 listings (73.0%).
- Python: 21 listings (56.8%).
- Excel: 20 listings (54.1%).
- Communication: 19 listings (51.4%).
- Power BI: 19 listings (51.4%).
- Statistics: 18 listings (48.6%).
- Tableau: 18 listings (48.6%).
- ETL / data pipelines: 10 listings (27.0%).
- Cloud (AWS/Azure/GCP): 9 listings (24.3%).

## Advertised salary coverage

8 of 37 latest listings (21.6%) disclose a salary range. See `salary_by_experience.csv` for salary groups split by experience label, currency, and period. Values are not converted across currencies or periods.

## Change across weekly pulls

Compare the first and latest pull in the CSV. Changes reflect this API's remote listings and search coverage, not overall labor-market growth.

## Limits

The API supports country eligibility filtering but does not provide a reliable Chennai worksite filter. The project therefore measures remote roles open to people in India, not Chennai or on-site roles. Skill counts use transparent keyword matches, salary is missing for many listings, and Experience uses API labels when available plus explicit wording as a fallback.
