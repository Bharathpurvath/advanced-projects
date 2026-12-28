# Findings

Data source: [Himalayas public jobs API](https://himalayas.app/api). This is a remote-job search sample filtered for India eligibility, not all jobs in India.

Successful pulls: 11. The latest API search reported 400 keyword candidates; the title filter retained 33 distinct analyst listings.

The collector keeps data analyst, analytics analyst, and business-intelligence analyst titles; content-only matches are excluded.

## Most frequently detected skills

Counts are from the latest pull (33 listings); a listing may mention multiple skills.

- SQL: 27 listings (81.8%).
- Data visualization: 24 listings (72.7%).
- Python: 20 listings (60.6%).
- Communication: 17 listings (51.5%).
- Tableau: 16 listings (48.5%).
- Power BI: 16 listings (48.5%).
- Excel: 16 listings (48.5%).
- Statistics: 13 listings (39.4%).
- Cloud (AWS/Azure/GCP): 11 listings (33.3%).
- ETL / data pipelines: 10 listings (30.3%).

## Advertised salary coverage

5 of 33 latest listings (15.2%) disclose a salary range. See `salary_by_experience.csv` for salary groups split by experience label, currency, and period. Values are not converted across currencies or periods.

## Change across weekly pulls

Compare the first and latest pull in the CSV. Changes reflect this API's remote listings and search coverage, not overall labor-market growth.

## Limits

The API supports country eligibility filtering but does not provide a reliable Chennai worksite filter. The project therefore measures remote roles open to people in India, not Chennai or on-site roles. Skill counts use transparent keyword matches, salary is missing for many listings, and Experience uses API labels when available plus explicit wording as a fallback.
