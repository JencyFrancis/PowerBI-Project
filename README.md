**Data Professional Survey Dashboard in Power BI**

This is a Power BI project built on a real survey of data professionals. The survey was shared on LinkedIn and Twitter and received about 630 responses. I cleaned the raw data in Power Query, then built a dashboard on top of it with a custom theme.

**About the data**

Each row is one person's response. The questions cover job title, yearly salary range, industry, favorite programming language, how happy they are with their salary and work life balance, how difficult it was to break into data, country, gender and age. All of the responses are anonymous.

**Cleaning the data**

The raw file had a lot of free text answers, so I kept the cleaning simple and only did what the dashboard needed. I started by removing the columns I was not going to use. Then I split the job title, programming language, industry and country columns on a delimiter so that every "Other" answer ended up as a single "Other" category. That left a small set of clear options instead of hundreds of typed answers.

The salary column took a bit more work. I duplicated it and split it into the low and high numbers, removing the "K" and dash characters. The top range ended in a "+", which I replaced with 225 so that range averages out sensibly. Then I created an Average Salary column using (low + high) / 2 and changed the data type to decimal.

**The dashboard**

At the top there are cards showing the number of survey takers and the average age. Below that, a stacked bar chart shows average salary by job title, and a column chart shows favorite programming language with a count of voters. The tree map of survey takers by country also works as a clickable filter for the other charts. Two gauges show happiness with work life balance and happiness with salary, both scored from 0 to 10, and two donut charts cover average salary by gender and how difficult it was to break into data. I applied a custom theme and color scheme across the whole report.

**What the dashboard shows**

Data scientists reported the highest average salary at about $93,000, followed by data engineers at about $65,000, data architects at about $63,000 and data analysts at about $55,000. Python was the most popular programming language by a wide margin.

Country made a big difference to pay. A data scientist in the United States averaged about $139,000, compared with about $68,000 in India. Average salary was very similar for men and women, with women slightly higher in this sample. People were also happier with their work life balance than with their salary.

**Limitations**

The salary figures are midpoints of ranges, so they are estimates rather than exact salaries. Grouping answers into "Other" also hides some detail. SQL, for example, was typed in so many different ways that it does not show up as its own language. Most respondents were data analysts, so the results for other job titles are based on far fewer people and should be read with that in mind.

**Skills used**

Power Query transformations, custom columns, data types, cards, bar and column charts, tree maps, gauges, donut charts, report themes and dashboard layout.

**Next steps**

I would like to come back to this dataset and clean it much more thoroughly, for example by standardizing the job titles and programming languages, and then build a more advanced dashboard.
