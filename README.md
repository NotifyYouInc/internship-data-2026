# Summer 2026 Internship Data

Data from [Scoutify Data Lab](https://scoutify.com/blog/internship-report-2026). We tracked 14,808 likely-summer internship postings across 8,800+ monitored companies from December 2025 through April 2026.

## Key findings

- March 2026 was the biggest month for internship postings (6,241 likely-summer postings)
- 96.2% of March postings are still accepting applications
- 2,044 active software engineering internships as of April 4, 2026
- Amazon, Microsoft, and Meta all posted new internships in March

## Data files

| File | Description |
|------|-------------|
| `data/weekly_internships.csv` | Weekly internship posting counts (all + tech) |
| `data/active_by_category.csv` | Active internships by job category |
| `data/top_companies_march.csv` | Companies that posted the most internships in March |
| `data/company_timing.csv` | Month-by-month internship postings per company |
| `data/monthly_summary.csv` | Monthly totals with active/inactive breakdown |

## Methodology

Scoutify monitors career pages at 8,800+ companies via ATS APIs (Greenhouse, Workday, Lever, SmartRecruiters, Ashby, and others), checking for new postings every six minutes. Of these, 3,969 had at least one internship posting during our tracking period.

"Internship" = any posting with "intern" or "internship" in the title, excluding "internal" and "international." Fall, spring, and winter terms are filtered out to isolate summer positions. We manually sampled 200+ titles to verify quality. "Still active" = confirmed present on the company's career page as of April 4, 2026.

Our data skews toward larger companies with formal ATS platforms. Startups posting only on LinkedIn are not represented. This is our first year tracking this data; year-over-year comparisons will be available starting in 2027.

## Citation

If you use this data, please cite:

> Scoutify Data Lab. "It's Not Too Late to Find an Internship. Here's the Data." April 2026. https://scoutify.com/blog/internship-report-2026

## License

CC BY 4.0. Use it however you want, just credit the source.
