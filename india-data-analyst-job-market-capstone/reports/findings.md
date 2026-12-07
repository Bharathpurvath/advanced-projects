# Findings

Data source: [Himalayas public jobs API](https://himalayas.app/api). This is a remote-job search sample filtered for India eligibility, not all jobs in India.

Successful pulls: 8. The latest API search reported 453 keyword candidates; the title filter retained 42 distinct analyst listings.

The collector keeps data analyst, analytics analyst, and business-intelligence analyst titles; content-only matches are excluded.

## Most frequently detected skills

Counts are from the latest pull (42 listings); a listing may mention multiple skills.

- SQL: 31 listings (73.8%).
- Data visualization: 29 listings (69.0%).
- Python: 23 listings (54.8%).
- Communication: 22 listings (52.4%).
- Excel: 21 listings (50.0%).
- Statistics: 21 listings (50.0%).
- Power BI: 20 listings (47.6%).
- Tableau: 18 listings (42.9%).
- ETL / data pipelines: 11 listings (26.2%).
- Machine learning: 10 listings (23.8%).

## Advertised salary coverage

10 of 42 latest listings (23.8%) disclose a salary range. See `salary_by_experience.csv` for salary groups split by experience label, currency, and period. Values are not converted across currencies or periods.

## Change across weekly pulls

Compare the first and latest pull in the CSV. Changes reflect this API's remote listings and search coverage, not overall labor-market growth.

## Limits

The API supports country eligibility filtering but does not provide a reliable Chennai worksite filter. The project therefore measures remote roles open to people in India, not Chennai or on-site roles. Skill counts use transparent keyword matches, salary is missing for many listings, and Experience uses API labels when available plus explicit wording as a fallback.
