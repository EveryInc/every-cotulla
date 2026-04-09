# Financial Dashboard

I'm on the FP&A team at Ridgemont Learning Group and I need to build a dashboard view of our February 2026 financial results. I have two files:

- `ridgemont_campus_pl_feb26.xlsx` — our clean P&L with monthly data for all 17 campuses, plus February and YTD summaries
- `ridgemont_student_population_feb26.xlsx` — student enrollment movements for February

I need a single interactive HTML dashboard that our CFO can open in a browser and use in our next leadership meeting. It should synthesize the financial and enrollment data into one consolidated view. Here's what I'm looking for:

## Top-Level KPIs (February)
- Total Revenue (actual vs. budget, with YoY growth %)
- Adj EBITDA and EBITDA Margin (actual vs. budget)
- Total Student Population (actual vs. plan)
- Net Debt / LTM EBITDA ratio

## Charts
- Revenue trend by month (Sep 2025 – Feb 2026), actuals vs. budget vs. prior year as a line chart
- EBITDA margin by campus as a horizontal bar chart, sorted best to worst, with a benchmark line at the overall average
- Campus-level revenue heatmap — campuses on the Y axis, months on the X axis, color intensity = revenue
- Student drop rate by campus — bar chart with the plan rate shown as a reference line

## Tables
- Campus P&L scorecard for February: each campus as a row, with columns for Revenue, EBITDA, EBITDA Margin, Budget Variance ($ and %), and a status indicator (green/yellow/red based on budget performance)
- Top 5 and Bottom 5 campuses by EBITDA margin with their key drivers

## Interactivity
- Filter by Brand (Apex / Bridgepoint / Keystone) and Region (East / West)
- Clicking a campus name in any chart or table should highlight that campus across all views
- Tooltips showing the underlying numbers on hover

Make it look polished — use our brand colors (navy #1A2744 as primary, teal #2D7D7D as accent, white background). Use a clean sans-serif font. The dashboard should work as a single self-contained HTML file I can email to leadership.
