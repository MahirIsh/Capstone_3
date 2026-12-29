# Daily Progress

## December 28, 2026

### Project Setup
- Created the Capstone_3 repo and cloned it to Data_Labs
- Added the sales workbook and book list
- Created the Power BI report file
- Wrote the first draft of the README

### Data Cleaning
- Loaded Store Sales, Store Locations, and Products into Power Query
- Standardized MA and ME to full state names and filtered to the 4 Northeast states (49 stores)
- Removed the Category column from Store Sales because it had errors, and used the one in Products instead
- Filtered Store Sales to Northeast stores with an inner merge (182,914 rows)
- Split the book list into Title and Author columns (90 books)
- Fixed 3 book titles so all 90 books matched an author in Products

### Data Modeling
- Connected Store Locations and Products to Store Sales
- Created a Dates table with a Month Start column for monthly trends
- Connected Dates to Store Sales by transaction date

## December 29, 2026

### Report Visuals
- Created a Total Sales measure ($24,237,526.98 for the Northeast)
- Built a line chart of monthly sales, a bar chart by category, and a donut chart by state
- Built a top 10 books table with authors, excluding textbooks
- Built a column chart comparing fiction and non-fiction book sales

### Report Layout
- Added a header to each page
- Added a year slicer to the Sales Overview page
- Resized and lined up the visuals on both pages

## Key Findings