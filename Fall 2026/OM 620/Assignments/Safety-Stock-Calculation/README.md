# Safety Stock Calculation Project

**OM 620 | California State University San Marcos | Fall 2026**

## Project Overview

The purpose of this project is to calculate safety stock requirements for Make-to-Stock (MTS) inventory using historical transaction data.

This project combines Assignments 1 and 2 into a single notebook, covering data cleaning, exploratory data analysis, data transformation, and safety stock calculation.

We calculate parametric safety stock at service levels of 75%, 90%, and 95%. We also explore a non-parametric approach using empirical quantiles and compare the results of both approaches at the 95% target service level.

## Data Sources

The following datasets were provided as part of the OM 620 coursework:

| Dataset | Description |
| --- | --- |
| `transaction_data.csv` | Historical transaction data containing SKU numbers, inventory types, stocking types, lead times, unit prices, manufacturing sites, division codes, transaction dates, and order quantities. |
| `meta_data.csv` | Metadata describing the columns in the transaction dataset. |

## Methodology

### 1. Data Acquisition and Cleaning

We first load and inspect the transaction data and its corresponding metadata.

After renaming the columns, we address the following data quality issues:

- Unusually large lead time values were assumed to be typos and corrected by dividing values greater than 28 by 100.
- Negative order quantities and unit prices were converted to positive values using `abs()`.
- Missing categorical values were replaced with `unknown` instead of dropping the affected rows.

The cleaning process incorporates the feedback received from Assignment 1.

### 2. Geographical Data Enrichment

We extract country information from the manufacturing site identifiers using `str.startswith()` and store the full country names in a new column called `country`.

| Prefix | Country |
| --- | --- |
| PL | Poland |
| JP | Japan |
| US | United States |
| CA | Canada |

### 3. Inventory Filtering and Exploratory Analysis

Since we are calculating safety stock, we filter the transaction data to include only records where the stocking type is MTS and the SKU number is known.

The filtered dataset contains:

| Metric | Count |
| --- | ---: |
| Unique SKUs | 486 |
| Distinct manufacturing site values | 19 |
| Distinct division values | 55 |

The manufacturing site and division counts include the `unknown` category where present.

We also identify the top and bottom 10 transactions by order quantity and total sales value. Total sales value is calculated by multiplying the unit price by the order quantity.

### 4. SKU-Level Data Transformation

We use `groupby()` and `agg()` to transform the transaction-level data into SKU-level data.

The following statistics are calculated for each SKU:

- Minimum and maximum order quantity
- Average and median order quantity
- Variance and standard deviation of order quantity
- Average lead time

The resulting dataset contains one row for each of the 486 SKUs and is used for the subsequent safety stock calculations.

### 5. Parametric Safety Stock Calculation

We calculate safety stock for each SKU using the following formula, which assumes normally distributed demand:

$$
SS = z_{\alpha} \times \sigma_D \times \sqrt{L}
$$

Where:

- $SS$ = Safety stock
- $z_{\alpha}$ = Service level coefficient
- $\sigma_D$ = Standard deviation of demand
- $L$ = Lead time

For this project, we use the standard deviation of order quantity and the average lead time calculated for each SKU.

| Service Level ($\alpha$) | Service Level Coefficient ($z_{\alpha}$) |
| --- | ---: |
| 75% | 0.6745 |
| 90% | 1.2816 |
| 95% | 1.6449 |

We first calculate the variability factor and then multiply it by the corresponding service level coefficient.

We then identify the largest, smallest, and average safety stock requirements at the 95% service level.

### 6. Non-Parametric Safety Stock Calculation

We also explore an alternative approach that does not assume normally distributed demand.

Using `mquantiles()` from the SciPy library, we calculate the 95th percentile of historical order quantities for each SKU.

The following formula is used:

$$SS_{NP,95} = (Q_{95} - \mu_D) \times \sqrt{\overline{L}}$$

Where:

- $Q_{95}$ = 95th percentile of order quantity
- $\mu_D$ = Average order quantity
- $\overline{L}$ = Average lead time

As with the parametric approach, we identify the largest, smallest, and average safety stock requirements.

## Key Findings

The following table compares the results of both approaches at the 95% target service level.

| Metric | Parametric | Non-Parametric |
| --- | ---: | ---: |
| Maximum safety stock | 365.25 | 301.54 |
| SKU with maximum safety stock | E46FB532 | E46FB532 |
| Minimum safety stock | 32.10 | 30.27 |
| SKU with minimum safety stock | 5971C01E | 4A6D52B8 |
| Average safety stock | 119.85 | 112.02 |

All safety stock quantities are expressed in units.

When comparing the two approaches, we found that:

- The non-parametric approach resulted in a slightly lower average safety stock.
- Both approaches identified the same SKU as requiring the largest safety stock.
- The two approaches identified different SKUs as requiring the smallest safety stock.
- Higher target service levels resulted in higher parametric safety stock requirements for SKUs with positive demand variability.

These results show how different calculation methods can affect safety stock estimates for the same set of SKUs.

## Assumptions and Limitations

The corrections made to lead times, negative order quantities, and negative unit prices are based on assumptions made during the data-cleaning process.

While the non-parametric approach does not assume normally distributed demand, both approaches use average lead time and apply square-root lead time scaling.

The calculated safety stock quantities are estimates and have not been validated against actual stockout frequencies or achieved service levels.

## Repository Structure

    .
    ├── README.md
    ├── data/
    │   ├── meta_data.csv
    │   └── transaction_data.csv
    └── notebooks/
        └── safety_stock_calculation.ipynb

- `data/`: Contains the original datasets used in the analysis.
- `notebooks/`: Contains the combined notebook, including the code, explanations, and results.
- `README.md`: Provides an overview of the project, methodology, and findings.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- SciPy

## Running the Notebook

1. Clone or download this repository.
2. Ensure Python and Jupyter Notebook are installed.
3. Install the required Python libraries using `pip install pandas numpy scipy`.
4. Open `notebooks/safety_stock_calculation.ipynb`.
5. Run all cells in order.

The original folder structure should be maintained, as the notebook uses relative file paths to access the datasets.

## Conclusion

This project demonstrates how historical transaction data can be cleaned and transformed to calculate safety stock requirements for individual SKUs.

By comparing parametric and non-parametric approaches, we can see how different statistical methods influence estimated inventory requirements. These calculations can help support inventory planning and decisions regarding target service levels.

## References

- OM 620 course materials and assignment instructions, California State University San Marcos.
- [Pandas — Series.str.startswith](https://pandas.pydata.org/docs/reference/api/pandas.Series.str.startswith.html)
- [Pandas — DataFrame.sort_values](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.sort_values.html)
- [Databricks — How a Fresh Approach to Safety Stock Analysis Can Optimize Inventory](https://www.databricks.com/blog/2020/04/22/how-a-fresh-approach-to-safety-stock-analysis-can-optimize-inventory.html)
- [SciPy — scipy.stats.mstats.mquantiles](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.mstats.mquantiles.html)