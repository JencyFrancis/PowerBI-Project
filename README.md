# Data Professional Survey Dashboard in Power BI

This is a Power BI project built on a real survey of data professionals. The survey was shared on LinkedIn and Twitter and had about 630 responses. I cleaned the raw data in Power Query and then built a dashboard with a custom theme.

## About the data

Each row is one survey response. The questions cover job title, yearly salary range, industry, favorite programming language, happiness with salary and work life balance, how difficult it was to break into data, country, gender, and age. The responses are anonymous.

## Cleaning the data in Power Query

The raw file has many free text answers, so I kept the cleaning simple and focused on what the dashboard needed.

1. Removed the columns I did not need.
2. Split the job title, programming language, industry, and country columns on a delimiter, so every "Other" answer became a single "Other" category. This leaves a small set of clear options instead of hundreds of typed in answers.
3. Turned the salary ranges into a number:
   * Duplicated the salary column
   * Split it into the low and high numbers and removed the "K" and dash characters
   * Replaced "+" with 225, so the top range averages to 225
   * Created an **Average Salary** column using (low + high) / 2
   * Changed the data type to decimal

## The dashboard

* **Cards** for the number of survey takers and the average age
* **Stacked bar chart** of average salary by job title
* **Column chart** of favorite programming language, with a count of voters
* **Tree map** of survey takers by country, which works as a clickable filter for the other charts
* **Two gauges** for happiness with work life balance and happiness with salary, scored from 0 to 10
* **Donut charts** for average salary by gender and for how difficult it was to break into data
* A custom theme and color scheme applied to the whole report

## What the dashboard shows

* Data scientists reported the highest average salary, at about $93,000. Data engineers were next at about $65,000, then data architects at about $63,000 and data analysts at about $55,000.
* Python was the most popular programming language by a wide margin.
* Salary depends heavily on country. For example, a data scientist in the United States averaged about $139,000, compared with about $68,000 in India.
* Average salary was very similar for men and women. Women were slightly higher in this sample.
* Respondents were more satisfied with their work life balance than with their salary.

## Limitations

* The salary figures are midpoints of ranges, so they are estimates and not exact salaries.
* Grouping answers into "Other" hides detail. For example, SQL was typed in many different ways, so it does not show up as its own language.
* Most respondents were data analysts, so the results for other job titles are based on far fewer people.

## Skills used

Power Query transformations, custom columns, data types, cards, bar and column charts, tree maps, gauges, donut charts, report themes, and dashboard layout.

## Next steps

I plan to come back to this dataset to do much more thorough cleaning, such as standardizing job titles and programming languages, and to build a more advanced dashboard.
