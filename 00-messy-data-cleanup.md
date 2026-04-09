# Messy Data Cleanup

I'm a Senior Financial Analyst at Ridgemont Learning Group, and I just pulled this GL export from NetSuite. It's a mess — every month I spend hours cleaning these up before I can do anything useful with the data.

The file is `ridgemont_gl_export_feb26_raw.xlsx`. Here's what's wrong with it:

- There are title rows and blank rows at the top before the actual headers start
- Blank rows are scattered randomly throughout the data
- The date formatting is all over the place — some rows say "Feb-26", others say "2/1/2026", others say "February 2026"
- Campus names are inconsistent — sometimes it's the code like "APX-01", sometimes the full name like "Apex Dallas East", sometimes abbreviated
- There are text strings like "see note" stuck in cells that should have dollar amounts
- The column headers use NetSuite's internal naming ("GL Account Desc" instead of "Line Item", "Period" instead of "Month")

I need you to clean this up into a properly structured dataset. Specifically:

1. Remove the title rows and blank rows — the data should start with clean column headers in row 1
2. Standardize all dates to YYYY-MM-01 format
3. Standardize campus identifiers — every row should have both the campus code (e.g., APX-01) and the full campus name
4. Replace any text strings in numeric columns with blank/null values and flag which cells had issues so I can follow up
5. Rename columns to clean, readable names: Campus Code, Campus Name, Region, Brand, Month, Line Item, Actuals, Budget, Prior Year
6. Sort by Campus Code, then Month, then Line Item

Save the cleaned version as `ridgemont_gl_export_feb26_cleaned.xlsx` with proper formatting — header row with filters, number formatting with commas, and column widths sized to fit.

Also give me a summary of what you fixed: how many blank rows removed, how many date formats corrected, how many text-in-numeric cells found, etc.
