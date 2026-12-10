# UK Wind Industry Workforce and Skills Gap: Power BI Report

I built this Power BI report to practise and show my Power BI skills. It recreates the key data from the Wind Industry Skills Intelligence Report (RenewableUK and the Offshore Wind Industry Council, June 2025) as an interactive four-page report.

I taught myself Power BI, so this project covers the whole process: getting the data out of a PDF, cleaning it, building a data model, writing DAX measures and designing the report.

## The question

Does the UK have the workforce to hit its 2030 wind targets?

About 55,000 people work in UK wind today (39,898 offshore and 15,173 onshore). The report models three scenarios for how much offshore wind is built by 2030 (39GW, 47GW and 52GW), alongside 27GW of onshore wind in every scenario. In the highest scenario, demand for workers could pass 100,000.

## What the report shows

**Page 1, Scenarios.** A slicer switches between 39GW, 47GW and 52GW. Cards show the current workforce, peak workforce demand, peak skills gap and the growth needed. A line chart shows the skills gap year by year. In the 39GW and 47GW scenarios the gap rises steadily to 2030. In the 52GW scenario it climbs fastest, peaks in 2029 and then falls back in 2030, because the same amount of work is squeezed into a shorter construction period.

**Page 2, Scenario detail.** A matrix with a drill-down hierarchy splits each scenario into offshore and onshore, showing peak demand, skills gap and growth needed. It shows that offshore drives almost all of the gap in every scenario, while the onshore gap stays at about 3,800.

**Page 3, Where.** A combo chart of workers needed by country, with a line showing Scotland's share of UK demand rising from 35% to 63% by 2030. Beside it, a bar chart of peak demand by region, led by Aberdeen and the North East, with a country slicer.

**Page 4, Roles and workforce.** The top 10 job roles needed by 2030 under the 39GW baseline, led by Wind Turbine Technicians at about 21,000, next to the age profile of today's workforce. Bookmark buttons switch the age profile between gender and sector.

## Main findings

- Even under the baseline 39GW scenario, the workforce would need to grow by about 69%, with a peak skills gap of roughly 38,000 workers in 2030.
- Offshore wind accounts for nearly all of the gap. The onshore gap is about 3,800 in every scenario.
- Scotland's share of UK wind workforce demand rises from about 35% in 2025 to about 63% in 2030.
- Wind Turbine Technician is by far the most needed role, at over 21,000 by 2030.
- The workforce is relatively young (average age about 40), and very few workers are close to retirement, so the main challenge is growing the workforce rather than replacing retirees.

## How I built it

**Data preparation.** The report's data was in a PDF, so I entered the key tables into Excel first and then loaded them into Power BI. In Power Query I promoted the first rows to headers, unpivoted the year columns, renamed tables and columns, set data types and cleaned the data.

**Data model.** I created Years, Countries and Scenarios as separate dimension tables and connected them to the fact tables in a star schema. I built hierarchies so users can drill down, for example from scenario to sector, and from country to region.

**DAX.** The measures use `SUMX` for scenario totals, `CALCULATE` for filtered figures, `HASONEVALUE` for dynamic titles and selections, and `ISINSCOPE` to control what shows at each level of the matrix.

**Report design.** I used slicers, cards, a line chart, a combo chart, bar charts and a drill-down matrix. Bookmarks and buttons switch between views, and each page has a short headline message and a source note.

## Known issue

For the 52GW scenario, my page 1 cards show a peak demand of 114K, a peak skills gap of 58K and growth needed of 106%. The report gives about 112K, 57K and 104%.

I think the cause is that my measures add the peak offshore figure and the peak onshore figure, but in this scenario those peaks fall in different years (offshore in 2029, onshore in another year). The correct figure is the peak of the combined total for a single year. The 39GW and 47GW figures are not affected because both sectors peak in the same year. [Update this section once the measure is fixed.]

## Limitations

- The numbers are taken from the published report and entered by hand, so there may be small transcription differences. This is a visualisation of the report's findings, not a new forecast.
