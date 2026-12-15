# Transportation Cost Estimation and Forecasting

**Rohith Lukkoor | OM 621 | California State University San Marcos | Fall 2026**

## Executive Summary

Delayed transportation invoices create challenges for supply chain managers when budgeting expenses, allocating costs across divisions, and estimating outstanding liabilities. This project addresses the problem through three interconnected assignments combining data storytelling, Python-based exploratory analysis, and business intelligence.

Assignment 1 establishes the business context through a hypothetical consulting engagement with Ralphs, a three-minute story, and a storyboard. Assignment 2 examines historical transportation records using Python, Pandas, and Plotnine. Assignment 3 translates the analysis into an interactive Power BI dashboard for monitoring transportation costs, evaluating invoicing delays, and forecasting monthly expenses.

The analysis identified several important findings:

- Manufacturing site US77 generated the most transportation tasks, both overall and within each geographical region.
- Less-than-truckload transportation was the most frequently used mode.
- Most invoicing delays were under 40 days, but container transportation exhibited substantially longer and more variable delays.
- Monthly transportation expenses grouped by shipping date exhibited recurring year-end peaks across modes, sites, and regions.

The resulting Power BI dashboard provides a 12-month forecast of monthly expenses by invoice date, incorporating annual seasonality and a 95% confidence interval. Together, the assignments demonstrate how analytical storytelling, exploratory analysis, and interactive reporting can support transportation budgeting and supply chain decision-making.

**Explore the project:** [Business storytelling](#assignment-1--business-context-and-data-storytelling) · [Python notebook](notebooks/assignment_2.ipynb) · [Power BI dashboard](pbi/Assignment_3.pbix)

## Assignment 1 — Business Context and Data Storytelling

### Who, What, and How

- **Who:** The Director of Supply Chain at Ralphs.
- **What:** Delayed carrier invoices make transportation budgeting and cost allocation across divisions difficult.
- **How:** Record shipment characteristics, estimate transportation expenses before invoices arrive, and reconcile estimates with actual costs to refine the estimation methodology.

Ralphs is the selected hypothetical case-study organization. The course-provided dataset is not established as actual Ralphs operational data.

### 3-Minute Story

The Director of Supply Chain at Ralphs has contacted me regarding a significant challenge. Ralphs works with third-party global logistics and transportation companies to facilitate both internal and customer-order shipments. However, carriers often take weeks or even months to submit invoices for their services.

These accrued expenses create difficulties when budgeting for transportation costs and allocating expenses across business divisions. As I see it, there are three steps we can take to address this problem.

**First, understand and document each shipment.** Ralphs needs to maintain a detailed log of every shipment leaving its distribution centers, including shipment type, distance to the destination, physical contents, carrier contract terms, and transportation mode. These factors provide the foundation for estimating expenses before invoices arrive.

**Second, develop a transportation cost estimation formula.** Using these characteristics, Ralphs can develop a formula that estimates transportation costs. Each factor would be assigned a weight based on its relative importance to the overall cost. The objective is to produce estimates that closely reflect eventual invoice amounts, allowing supply chain and accounting teams to anticipate expenses rather than waiting for invoices.

**Third, reconcile estimated costs with actual invoices.** When an invoice arrives, Ralphs should compare the actual amount against its original estimate. A predetermined acceptable variance can help evaluate the accuracy of the estimation formula. Ralphs can record the difference, pay the invoice, and use accumulated information to refine the formula over time.

To implement this approach, Ralphs must systematically categorize shipments and establish a centralized process for recording and analyzing transportation data. Over multiple iterations, statistical analysis and comparisons between estimated and actual expenses can help improve the accuracy of future estimates.

Ultimately, this approach aims to reduce uncertainty surrounding outstanding transportation expenses, improve budgeting accuracy, and support more informed supply chain decision-making.

### Storyboard

![Original Assignment 1 storyboard](storytelling/storyboard.png)

The storyboard illustrates the progression from the transportation budgeting problem to the proposed solution: record shipment information, estimate costs, and reconcile estimates with actual invoices to refine the methodology.

### Data Requirements

| Category | Required information |
| --- | --- |
| Shipment manifests | Shipment type, distance, contents, carrier contracts, transportation mode |
| Cost estimates | Estimated costs, category weights, historical formula adjustments |
| Carrier invoices | Actual expenses and additional fees |

A successful solution would improve visibility into outstanding transportation expenses and enable more reliable budgeting and cost allocation. The original shipment-level estimation proposal remains a prospective solution rather than an implemented model.

[View the complete Assignment 1 PDF](storytelling/OMS%20621%20Assignment%201.pdf), including original storyboard image credits.

## Assignment 2 — Exploratory Data Analysis

[View the Python analysis notebook](notebooks/assignment_2.ipynb) · [Browse all refined plots](plots/)

### Data Expectations and Analytical Approach

The supplied dataset includes manufacturing sites, transportation modes, regions, destinations, shipping dates, invoice dates, and USD-adjusted invoice amounts. It provides actual invoiced expenses but not shipment-level estimates, carrier contract rates, or all shipment characteristics envisioned in Assignment 1. Therefore, direct estimate-versus-actual reconciliation was not possible. The analysis instead focuses on shipment volumes, invoicing delays, and historical cost patterns.

The notebook converts shipping and invoice dates to datetime values and calculates invoicing delay as invoice date minus shipping date, expressed in days. Visualizations were created using Plotnine, with refined outputs saved in the plots folder.

### Shipment Volume by Manufacturing Site and Mode

![Transportation tasks by manufacturing site](plots/site_count.png)

US77 generated over 100,000 transportation tasks, the highest volume among manufacturing sites. It also led in each of the three geographical regions ([regional breakdown](plots/site_count_by_region.png)).

![Transportation tasks by mode](plots/transport_mode_count.png)

Less-than-truckload transportation was the most frequently utilized mode.

### Invoicing Delay Distributions

![Invoicing delay histograms by region](plots/invoice_delay_by_region_hist.png)

Most invoicing delays were under 40 days across regions and manufacturing sites. AMER had substantially more transportation records than the other regions. Density plots provide complementary views of the distribution shapes.

Additional plots: [Regional density](plots/invoice_delay_by_region_density.png) · [Site histograms](plots/invoice_delay_by_site_hist.png) · [Site density](plots/invoice_delay_by_site_density.png).

### Relationship Between Delay and Invoice Amount

![Average invoice amount and delay by manufacturing site](plots/manufacturing_site_vs_avg_invoice_amount.png)

CH22, NL6F, and TH2E exhibited higher average delays and invoice amounts than US62 and US77. Regional averages were comparatively similar ([regional comparison](plots/region_vs_avg_invoice_amount.png)). These aggregated comparisons suggest site-level differences but do not establish causation or shipment-level correlation.

### Delay by Transportation Mode

![Delay distributions by transportation mode](plots/delay_by_mode.png)

Less-than-container-load transportation exhibited a median delay of approximately 60 days, compared with approximately 30 days for full-container-load transportation. Container modes also showed greater variability, while expedited air and parcel modes generally exhibited shorter delays. Boxplots help compare medians and dispersion without allowing extreme observations to dominate the presentation.

### Historical Transportation Cost Patterns

![Monthly invoice amounts by shipping month and transportation mode](plots/shipping_month_vs_total_invoice_amount_by_mode.png)

Aggregating invoice amounts by shipping month reduces the clutter of individual shipment records and reveals recurring annual patterns. The notebook identifies generally higher expenses toward November and December, followed by a decline in January. Similar patterns appear in the [site-level](plots/shipping_month_vs_total_invoice_amount_by_site.png) and [regional](plots/shipping_month_vs_total_invoice_amount_by_region.png) analyses. These patterns motivate the use of annual seasonality in forecasting; holiday demand is a possible explanation, not a verified cause.

## Assignment 3 — Power BI Dashboard

[Download the Power BI dashboard](pbi/Assignment_3.pbix)

The dashboard builds on the exploratory analysis by combining transportation invoices with manufacturing site and business division information. Power Query was used to clean transportation mode labels and prepare the three datasets. One-to-many relationships connect the site and division tables to the invoice table. A DAX calculated column measures invoicing delay in days.

### Overview

Displays transportation costs and average invoicing delays by manufacturing city, alongside a clustered bar chart of transportation costs by mode and region. A year slicer supports historical comparisons.

<!-- Add pbi/overview.png after capturing the final dashboard screenshot. -->

### Delay Analysis

Compares average invoicing delays across transportation modes using error bars of plus or minus one standard deviation. Faceted histograms use five-day bins to show the underlying distributions. City, division, and year slicers support targeted analysis.

<!-- Add pbi/delay_analysis.png after capturing the final dashboard screenshot. -->

### Forecasting by Mode

Displays historical monthly invoice amounts and a 12-month forecast using 12-month seasonality and a 95% confidence interval. Users can filter by city, division, and transportation mode.

Assignment 2 groups invoice amounts by **shipping date**, whereas Assignment 3 groups them by **invoice date**. The former describes costs associated with shipments initiated in each period; the latter describes expenses invoiced in each period. These are related but distinct time series.

<!-- Add pbi/forecasting_by_mode.png after capturing the final dashboard screenshot. -->

### Data, Terms, and Definitions

Documents the project purpose, data sources, methodology, and terminology. Information buttons on the three analytical pages provide access to this page.

<!-- Add pbi/data_terms_definitions.png after capturing the final dashboard screenshot. -->

<!-- Add a link to the dashboard demonstration recording here once available. -->

## Key Findings and Business Recommendations

| Finding | Recommended action |
| --- | --- |
| US77 has the highest shipment volume | Prioritize high-volume sites when introducing transportation monitoring. |
| Container modes have longer and more variable invoicing delays | Account for greater uncertainty when estimating outstanding container transportation liabilities. |
| Monthly shipping-related expenses exhibit annual patterns | Incorporate seasonality into budgeting and evaluate forecast accuracy over time. |
| Site-level averages differ | Monitor site and mode-specific performance rather than relying exclusively on company-wide averages. |
| Shipment-level estimates and contract details are unavailable | Collect these fields to enable future estimate-versus-actual reconciliation. |

These recommendations are proposed actions based on exploratory findings, not measured outcomes of an implemented business intervention. Forecast accuracy has not been established through out-of-sample validation in this project.

## Repository Structure

```text
OM 621/
├── README.md
├── data/
│   ├── Assignment_2/
│   │   └── tr_data_22_24.csv
│   └── Assignment_3/
│       ├── tr_data_22_24.csv
│       ├── site_data.csv
│       └── division_data.csv
├── notebooks/
│   └── assignment_2.ipynb
├── plots/
│   └── 13 refined PNG visualizations
├── pbi/
│   └── Assignment_3.pbix
└── storytelling/
    ├── OMS 621 Assignment 1.pdf
    └── storyboard.png
```

## Reproducing the Analysis

### Python Notebook

1. Download or clone the repository, preserving the OM 621 directory structure.
2. Open `notebooks/assignment_2.ipynb` in Jupyter with the working directory set to `notebooks/`.
3. Ensure the notebook's imported libraries are installed and the CSV path points to `../data/Assignment_2/tr_data_22_24.csv`.
4. Run the notebook cells in order. Refined plots are exported to `../plots/`.

### Power BI Dashboard

1. Download `pbi/Assignment_3.pbix` and the three CSV files in `data/Assignment_3/`.
2. Open the PBIX file in Microsoft Power BI Desktop on Windows.
3. To refresh the data, open **Transform Data → Data Source Settings → Change Source** and update the CSV paths to their local locations.
4. Refresh the report and use the slicers and navigation buttons to explore the dashboard.

The PBIX contains imported data, but its absolute source paths may need updating on another computer.

## Tools and Technologies

Python · Pandas · Plotnine (ggplot) · Jupyter Notebook · Microsoft Power BI · Power Query · DAX · GitHub

## References

- OM 621 course assignment descriptions, lecture materials, and course-provided transportation datasets, California State University San Marcos, Fall 2026.
- [Pandas datetime formatting reference used in Assignment 2](https://www.geeksforgeeks.org/pandas/pandas-series-dt-strftime/).
- [Plotnine theme documentation](https://plotnine.org/reference/theme.html).
- Original storyboard image acknowledgments are retained in the [Assignment 1 PDF](storytelling/OMS%20621%20Assignment%201.pdf).
- OpenAI, ChatGPT: assistance with dashboard development guidance and portfolio documentation. Retain the required assignment-specific discussion appendices and references with the coursework submissions.
