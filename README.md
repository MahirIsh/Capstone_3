# Capstone 3: EmporiUm Northeast Sales Analysis

A Power BI report analyzing 2022-2025 in-store sales for EmporiUm's
Northeast region: Maryland, Massachusetts, Maine, and New Jersey.
It was built to help the regional director, territory managers, and
store managers see sales trends and top-selling products.

## Author
Mahir Ishtiaq, Year Up United Data Analytics


## Report Pages
- **Sales Overview:** monthly sales trend, sales by category, share of sales by state, and a year filter
- **Top Books:** top 10 general books with authors, and fiction vs. non-fiction sales

## Key Findings
- The Northeast sold $24.24M in stores over four years
- Sales jumped 38% in 2025 after a flat 2024
- October 2025 was the highest month at $981K
- Technology & Accessories made up 70% of sales
- Maryland made up 47% of sales
- Harry Potter and the Sorcerer's Stone was the top-selling general book

## Data Cleaning and Modeling
- Standardized state names and filtered to 49 Northeast stores
- Replaced a Category column that had errors with the one in the Products table
- Split the book list into titles and authors, and matched all 90 books
- Built a star schema with Store Sales connected to Stores, Products, and Dates

## Files
- `Ishtiaq_capstone3.pbix`: Power BI report
- `Ishtiaq_capstone3_presentation.pptx`: presentation slides
- `Capstone3_Sample_Sales.xlsx`: sales data
- `book_list.txt`: general book titles and authors
- `daily_progress.md`: daily progress log

## Notes
- Online sales are not included because they belong to the West region
- Top books exclude textbooks, study guides, and reference books

## Video & Slides
Watch my 10-minute video demo & presentation slides 

https://1drv.ms/p/c/50f06bd31489f7c4/IQCxRHVAocSKS6wzPBcDHokYAUWVeFl5RC-DDGxWl-nfo-Q?e=qcAOyK
