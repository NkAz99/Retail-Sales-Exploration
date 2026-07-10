# Data Loading, Cleaning and First Exploration - Report

This report presents the loading, initial analysis, cleaning, and preliminary business insights derived from the retail sales dataset.

## 1. Data Cleaning Steps

*   **Data Loading:** The `sales_data_sample.csv` file was loaded into the `pandas` library using `ISO-8859-1` (`latin1`) encoding. The dataset initially contains **2823 rows and 25 columns**.
*   **Duplicate Rows:** A check was conducted using the `df.duplicated().sum()` function, and **no duplicate rows** were found in the dataset (0 duplicate rows).
*   **Date Format Conversion:** The `ORDERDATE` column, which was initially in `object` (text) format, was converted to `datetime64[ns]` format using the `pd.to_datetime()` function. This step enables future time series analysis.
*   **Handling Missing Values:**
    *   A missing rate of **71%** (2521 rows) was identified in the `ADDRESSLINE2` column and replaced with "Unknown" .
    *   A missing rate of **29%** (1486 rows) was identified in the `STATE` column and replaced with "Unknown".
    *   A missing rate of **15%** (76 rows) was identified in the `POSTALCODE` column and replaced with "Unknown".
    *   Missing values in the `TERRITORY` column were also set to "Unknown" to prevent errors during regional analysis.

## 2. Summary Statistics

*   **SALES (Sales Amount):**
    *   Minimum sales: **$482**
    *   Maximum sales: **$14,082**
    *   Mean sales amount: **$3,553**
    *   Median sales amount: **$3,184** (The median being lower than the mean indicates a right-skewed / positively skewed distribution).
*   **Order Statuses (STATUS):** The vast majority of orders, representing **92.6%** (2617 orders), are in "Shipped" status. Other statuses include "Cancelled", "Resolved", and "On Hold".
*   **Product Lines (PRODUCTLINE):** The most ordered product category is **Classic Cars**, followed by the **Vintage Cars** category in second place.

## 3. Business Insights

1.  **Structure of Sales Distribution:** 
    Most of the orders are clustered between $1,000 and $5,000. Very high-value orders (e.g., $10,000+) are relatively rare. Based on this data, the business could strengthen marketing activities for products in the mid-price segment.
2.  **Dynamics of Orders by Year:** 
    The highest number of orders was recorded in **2004** (1351 orders). In 2003, this figure was around 1000 orders. A sharp decline in the number of orders is observed in 2005, which is likely due to the dataset not representing the full year, but only a specific period (e.g., the first quarter).
3.  **High Operational Efficiency:** 
    The successful shipment of approximately **92.6%** of orders ("Shipped") suggests that the company's logistics and supply chain processes operate with stability and efficiency. The percentage of canceled or on-hold orders remains minimal.
4.  **Primary Geographical Market (Bonus Insight):** 
    A significant portion of the orders belongs to the United States (USA) market. To diversify sales, organizing localized campaigns targeting other European and Asian markets may be beneficial.

## 4. Visualizations
The following plots were generated based on the conducted analysis:
*   `sales_histogram.png` - Histogram showing the distribution of sales amounts (with mean and median lines).
*   `orders_by_year.png` - Bar chart representing the total number of orders by year.
*   `top_countries.png` - Comparison chart of the top 5 countries by number of orders.
