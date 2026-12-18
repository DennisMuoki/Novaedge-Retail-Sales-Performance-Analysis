# NovaEdge Retail Sales Performance Analysis

[![Portfolio Project](https://img.shields.io/badge/Portfolio-Data%20Analytics-17365D?style=for-the-badge)](https://github.com/DennisMuoki)
[![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://www.microsoft.com/microsoft-365/excel)
[![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Preparation-742774?style=for-the-badge)](https://learn.microsoft.com/power-query/)
[![Power Pivot](https://img.shields.io/badge/Power%20Pivot-Data%20Modeling-4472C4?style=for-the-badge)](https://support.microsoft.com/office/power-pivot-overview)
[![DAX](https://img.shields.io/badge/DAX-Analytical%20Measures-FF8C00?style=for-the-badge)](https://learn.microsoft.com/dax/)

An end-to-end retail analytics case study using Microsoft Excel, Power Query, Power Pivot, and DAX to examine NovaEdge Retail’s 2024 sales performance across five countries.

> **Scope:** This repository uses only the information and published results in the source documentation. It includes a documentation-focused Excel companion rather than the original transaction workbook or Power BI file.

## Table of contents

- [Project overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Data cleaning](#data-cleaning)
- [Analysis](#analysis)
- [Pivot Tables](#pivot-tables)
- [Dashboard](#dashboard)
- [Key insights](#key-insights)
- [Recommendations](#recommendations)
- [Tools used](#tools-used)
- [Repository contents](#repository-contents)
- [Conclusion](#conclusion)
- [Source documentation](#source-documentation)

## Project overview

NovaEdge Retail is a fictional retail business analyzed using 2024 transaction data. The project moves from data preparation to analytical modeling and an interactive sales performance dashboard.

The analysis focuses on monthly profitability, discount ranges, product demand, and sales across five countries. The dashboard uses KPI indicators, supporting charts, and slicers for Country, Month, and Product.

## Objectives

- Understand sales and profit trends throughout 2024.
- Identify months that contributed most to business performance.
- Examine how discount ranges relate to profitability.
- Determine which products generated the highest sales volumes.
- Compare sales performance across five countries.
- Provide findings that can support inventory, promotion, and market planning.

## Dataset

The documented dataset covers twelve months of NovaEdge Retail’s 2024 transaction data, six products, and five countries. The source article does not publish the complete row-level transaction table, so this repository does not recreate or invent those records.

The published analysis covers these products:

| Product | Published units sold |
|---|---:|
| Pencil Colours | Approximately 668,100 |
| Wood Art Set | Approximately 336,100 |
| Paint Brush | Approximately 326,500 |
| Portraits | Approximately 316,100 |
| Stapler | Approximately 296,100 |
| Notebook | Approximately 283,800 |

The five documented markets are Canada, France, Germany, Mexico, and the USA.

## Data cleaning

The transaction data was imported into Excel through Power Query. The documented preparation steps were:

1. Handle missing values.
2. Trim text columns.
3. Inspect and standardize data types.
4. Validate numeric fields.
5. Prepare a consistent structure for calculations and analysis.

## Analysis

### Analytical model and DAX measures

After preparation, the model used Power Pivot and DAX measures for:

- Total Sales
- Total Profit
- Average Discount
- Profit Margin

The measures were designed to respond dynamically to dashboard filters, allowing performance to be explored across countries, months, and products.

### Monthly profitability

The monthly analysis compared profit across all twelve months. The source documentation reports Q4 contribution, individual monthly profit figures, and the lower-performing August result.

### Discount profitability

Discounts were grouped into four bands:

- No discount
- 1–5%
- 6–10%
- 10–15%

This grouping was used to compare profit contribution across pricing ranges.

### Product demand

Product-level analysis compared units sold. Pencil Colours led the six documented products by volume.

### Geographic sales

Country analysis compared sales across Canada, France, Germany, Mexico, and the USA. The source distinguishes these sales comparisons from country-level profitability.

## Pivot Tables

The source documentation describes a Power Pivot model and DAX measures rather than publishing standalone Excel PivotTable layouts. The analysis is represented through model-driven calculations and dashboard visuals for:

- Monthly profit trends
- Profit by discount band
- Product units sold
- Sales by country
- KPI indicators for sales, profit, average discount, and units sold

The included Excel companion records these published views and values without presenting them as the original workbook.

## Dashboard

The NovaEdge dashboard brings the model and measures together in one stakeholder-facing view. It includes KPI indicators for sales, profit, average discount, and units sold. Supporting visuals cover monthly profit, product volume, profit by discount band, and sales by country. Country, Month, and Product slicers allow the user to explore the results interactively.

### Dashboard gallery

The gallery below shows the dashboard and its supporting analytical views. Select any image to open the full-size file in the GitHub `Images` folder.

| View | Preview | Open file |
|---|---|---|
| Dashboard overview | [![NovaEdge dashboard overview](Images/01-dashboard-overview.png)](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/blob/main/Images/01-dashboard-overview.png) | [Open overview](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/blob/main/Images/01-dashboard-overview.png) |
| Dashboard detail | [![NovaEdge dashboard detail](Images/02-dashboard-detail.png)](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/blob/main/Images/02-dashboard-detail.png) | [Open detail](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/blob/main/Images/02-dashboard-detail.png) |
| Monthly profit | [![Monthly profit analysis](Images/03-monthly-profit.png)](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/blob/main/Images/03-monthly-profit.png) | [Open monthly view](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/blob/main/Images/03-monthly-profit.png) |
| Discount profitability | [![Discount profitability analysis](Images/04-discount-profitability.png)](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/blob/main/Images/04-discount-profitability.png) | [Open discount view](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/blob/main/Images/04-discount-profitability.png) |
| Product volume | [![Product volume analysis](Images/05-product-volume.png)](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/blob/main/Images/05-product-volume.png) | [Open product view](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/blob/main/Images/05-product-volume.png) |
| Country sales | [![Country sales analysis](Images/06-country-sales.png)](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/blob/main/Images/06-country-sales.png) | [Open country view](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/blob/main/Images/06-country-sales.png) |
| Final dashboard | [![Final dashboard view](Images/07-dashboard-final.png)](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/blob/main/Images/07-dashboard-final.png) | [Open final view](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/blob/main/Images/07-dashboard-final.png) |

## Key insights

### Fourth-quarter profit contribution

Q4 contributed approximately **44% of total profit**. October was the strongest documented month at approximately **$9.86 million**, followed by December at approximately **$6.86 million** and November at approximately **$5.32 million**.

June and September each generated approximately **$4.8 million**. January generated approximately **$3.02 million**, while August generated approximately **$2.07 million**.

### Discount ranges

Transactions without discounts contributed approximately **$2.73 million**, or about **5% of total profit**. The 1–5% band generated approximately **$16.81 million**, and the 6–10% band generated approximately **$16.44 million**.

Together, the 1–10% discount bands generated more than **$33 million**, representing roughly two-thirds of total profit. The 10–15% band contributed approximately **$14.10 million**.

### Product volume

Pencil Colours led product demand at approximately **668,100 units**, representing around **30% of all units sold**. Wood Art Set followed at approximately **336,100 units**.

### Country sales

| Country | Published sales |
|---|---:|
| Canada | Approximately $47.75 million |
| France | Approximately $45.21 million |
| Germany | Approximately $45.08 million |
| Mexico | Approximately $44.13 million |
| USA | Approximately $44.07 million |

The documented country view compares sales. It does not establish which country generated the highest profit.

## Recommendations

- Plan inventory, marketing activity, and operational resources ahead of the stronger fourth quarter.
- Test controlled discount strategies in the 1–10% range while monitoring profit margins.
- Maintain adequate stock for Pencil Colours and monitor its demand across markets.
- Review Canada and France to understand the practices associated with their higher sales and assess whether they can inform other markets.

## Tools used

| Tool | Role |
|---|---|
| Microsoft Excel | Workbook and dashboard environment |
| Power Query | Data import, cleaning, and validation |
| Power Pivot | Analytical data model |
| DAX | Dynamic sales, profit, discount, and margin measures |

## Repository contents

```text
.
├── ATTRIBUTION.md
├── NovaEdge_Retail_Sales_Performance_Analysis.xlsx
├── Images/
│   ├── 01-dashboard-overview.png
│   ├── 02-dashboard-detail.png
│   ├── 03-monthly-profit.png
│   ├── 04-discount-profitability.png
│   ├── 05-product-volume.png
│   ├── 06-country-sales.png
│   └── 07-dashboard-final.png
└── README.md
```

The Excel companion is named for the NovaEdge project in the published repository version below; its sheets contain documented values and workflow notes only.

### Project links

- [GitHub repository](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis)
- [Excel project companion](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/blob/main/NovaEdge_Retail_Sales_Performance_Analysis.xlsx)
- [All dashboard screenshots](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/tree/main/Images)
- [Attribution and image provenance](https://github.com/DennisMuoki/Novaedge-Retail-Sales-Performance-Analysis/blob/main/ATTRIBUTION.md)
- [Source Medium article](https://medium.com/@infolinkmuoki/the-retail-profit-playbook-what-2024-sales-data-reveals-about-novaedge-1a47324e9805)

## Conclusion

The NovaEdge project shows how Power Query, Power Pivot, DAX, and an interactive dashboard can turn retail transactions into decision-ready analysis. The published findings emphasize fourth-quarter profitability, controlled discounts between 1% and 10%, Pencil Colours’ demand, and the leading sales performance of Canada and France.

## Source documentation

- [The Retail Profit Playbook: What 2024 Sales Data Reveals About NovaEdge](https://medium.com/@infolinkmuoki/the-retail-profit-playbook-what-2024-sales-data-reveals-about-novaedge-1a47324e9805)
- [Image attribution and provenance](ATTRIBUTION.md)

Project tools and source scope follow the article: Microsoft Excel, Power Query, Power Pivot, and DAX.
