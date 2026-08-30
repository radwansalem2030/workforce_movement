WORKFORCE MOVEMENT ANALYZER

GitHub Pages setup
1. Upload index.html and data.csv to the same folder/repository.
2. Keep the CSV filename exactly: data.csv
3. When the data is updated, replace data.csv only. No change to index.html is required.

Local preview
Open "Open Dashboard.bat" instead of double-clicking index.html.

Metric logic (final)
- Opening Headcount = employees already active before the selected period start.
  Hire Date must be before the period start and the employee must not have terminated before that date.
- Joined = Hire Date falls within the selected period, inclusive.
- Left / Exited = Termination Date falls within the selected period, inclusive. Any termination date counts regardless of termination reason.
- Closing Headcount = employees active at the end of the selected period.
  Hire Date must be on/before the period end and Termination Date must be blank or after the period end.
- Net Movement = Joined - Left / Exited.
  With the definitions above, this equals Closing Headcount - Opening Headcount.
- Average Headcount = (Opening Headcount + Closing Headcount) / 2.
- Turnover Rate = Left / Exited / Average Headcount x 100.
  The rate is cumulative for the selected period and is not annualized.

Validation on supplied data
For 01/07/2026 to 31/07/2026:
Opening 4,026 | Joined 1,266 | Left/Exited 621 | Closing 4,671 | Net +645 | Turnover 14.3%

For 01/08/2026 to 31/08/2026:
Opening 4,671 | Joined 1,067 | Left/Exited 637 | Closing 5,101 | Net +430 | Turnover 13.0%
