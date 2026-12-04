# SUMMER OLYMPIC MEDALLISTS (1896–2008)

<img width="1920" height="1080" alt="Olympics 5" src="https://github.com/user-attachments/assets/d2d32522-15a9-498b-a7c5-a44e5e4e02bf" />

## Project Overview
This project analyses historical Summer Olympic medal records from 1896 to 2008 using Microsoft Excel 2021. The dataset contains over 28,000 athlete medal records, including information about Olympic editions, sports, disciplines, athletes, National Olympic Committees (NOCs), gender, events and medal categories.

The aim is to identify patterns in Olympic medal achievements, compare country performance and examine the relationship between hosting the Olympic Games and medal-winning records.

## Project Objectives
- Identify the top 10 countries by total medal-winning records.
- Compare gold, silver and bronze medal achievements.
- Identify sports contributing the highest number of medal records.
- Examine female medal achievement across Olympic editions.
- Analyse the relationship between hosting and medal performance using correlation.
- Identify countries with consistent medal-winning records.
- Determine Olympic editions with the highest and lowest medal distributions.

## Tools and Techniques
- Microsoft Excel 2021
- Excel Tables
- PivotTables and PivotCharts
- Excel formulas and calculated columns
- Sorting and filtering
- Correlation analysis

**Note:** This project was completed entirely in Microsoft Excel. No Python or programming language was used.

## Data Preparation
The following data preparation activities were carried out:
- Organised and reviewed the dataset.
- Created a Host NOC reference table.
- Classified countries as Host or Non-Host.
- Converted Host Status into numerical values (Host = 1, Non-Host = 0).
- Assigned numerical medal values (Gold = 3, Silver = 2, Bronze = 1).
- Calculated total medal-winning athlete records for each NOC per Olympic edition.

## Business Questions
1. Which 10 countries have won the highest number of Olympic medals between 1896 and 2008?
2. Which countries have won the highest number of gold medals compared with silver and bronze medals?
3. Which sports contribute the highest number of medals across Olympic editions?
4. How has female participation and medal achievement changed across Olympic editions?
5. How does hosting the Olympic Games relate to a country's medal performance?
6. Which countries have demonstrated the most consistent medal-winning performance across Olympic editions?
7. Which Olympic editions recorded the highest and lowest medal distributions, and what patterns can be observed?

## Correlation Analysis – Business Question 5

Correlation analysis was performed to examine the relationship between Host Status and the number of medal-winning athlete records.

**Variables:**
- X: Host Status Numeric (1 = Host, 0 = Non-Host)
- Y: Count of Medal (number of medal-winning athlete records)

### Correlation Matrix

| Variables | Host Status (X) | Count of Medal (Y) |
|---|---:|---:|
| Host Status (X) | 1.0000 | 0.4124 |
| Count of Medal (Y) | 0.4124 | 1.0000 |

**Correlation coefficient: 0.412402049**

### Interpretation
The correlation coefficient of 0.4124 indicates a moderate positive relationship between hosting the Olympic Games and medal-winning athlete records. This suggests that host-country observations tend to have higher medal-winning athlete-record counts than non-host observations in the analysed dataset.

However, correlation does not establish causation. Other factors, such as sporting investment, national sporting strength and the number of Olympic events, may also influence medal performance.

## Key Findings
- Identified the leading countries by cumulative medal-winning athlete records.
- Examined differences in gold, silver and bronze medal achievements.
- Identified the sports contributing the most medal records.
- Examined changes in female representation among Olympic medallists.
- Found a moderate positive correlation between Host Status and medal-winning athlete records (r = 0.4124).
- Examined countries' consistency across Olympic editions.
- Compared medal distributions across Olympic editions.

## Recommendations
- Countries should invest in athlete development, coaching and sporting infrastructure.
- Sporting authorities should identify and develop sports with strong medal-winning potential.
- More support and opportunities should be provided for female athletes.
- Host countries should invest in long-term sporting development.
- Countries should prioritise consistent performance across Olympic editions.
- Historical data should guide sports development and resource allocation.

## Limitations
- The dataset contains medal-winning athlete records, not all Olympic participants.
- Countries that participated but won no medals are excluded.
- Team events may generate multiple athlete records for one medal award.
- Historical NOC classifications may differ across Olympic editions.
- Correlation indicates association, not cause and effect.

## Conclusion
This project demonstrates how Microsoft Excel can be used to analyse historical Olympic medal data and generate meaningful insights through data preparation, PivotTables, PivotCharts and correlation analysis. The findings provide an understanding of country performance, medal distribution, sporting contributions, female medal achievement and the relationship between hosting and medal-winning records.

**Project Title:** Summer Olympic Medallists (1896–2008)  
**Dataset Size:** Over 28,000 athlete medal records  
**Primary Tool:** Microsoft Excel 2021  
**Analysis Methods:** Data Cleaning, Excel Formulas, PivotTables, PivotCharts and Correlation Analysis

I am open to collaborate on data analysis, statistical analysis and visualization related projects. You can reach me on [oluwaseunoni66@gmail.com]
