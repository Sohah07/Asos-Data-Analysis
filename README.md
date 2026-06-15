# ASOS Product Data Analysis

## Project Aim
This project aims to perform a data analysis on product revenue data provided by ASOS to identify key insights regarding brand performance and inventory management, specifically focusing on products with high stockout rates and their potential impact on lost revenue. The findings are visualized to inform strategic decisions.

## Data Source
The analysis uses the `products_asos.csv` dataset, which contains information about various products, including their names, sizes, categories, prices, colors, SKUs, descriptions, and images.

## Analysis Steps
1.  **Data Loading and Initial Cleaning**: The dataset was loaded into a Pandas DataFrame. Prices were converted to numeric, and rows with missing prices were removed.
2.  **Brand Extraction**: A custom function was developed to extract brand names from the product descriptions, handling cases where descriptions were stored as string representations of lists of dictionaries. A `brand_map` was used to standardize brand names.
3.  **Stockout Analysis**: A function `calculate_phantom_revenue` was created to determine the number and rate of out-of-stock sizes for each product. This was used to calculate `Lost_Revenue` for each product based on its price and stockout count.
4.  **Brand Strategy Analysis**: Brands were grouped to calculate average price, average stockout rate, total lost revenue, and product count. A scatter plot was generated to visualize the relationship between average price and stockout rate, with point size representing lost revenue. Brands with high average price and high stockout rates were highlighted.

## Key Findings
The `Brand Strategy Analysis` plot reveals brands with both high average prices and significant stockout rates. Brands such as **Mango, Pull&BearThrow, VilaAll, Naked**, and **TopshopLove** appear in the upper-right quadrant of the plot, indicating that despite their higher average pricing, they frequently experience stockouts, leading to substantial lost revenue. This suggests a high demand for these brands that is not being met by current inventory levels.

## Recommendations
Based on these findings, it is recommended that ASOS:
*   **Prioritize inventory allocation**: Increase investment and stock levels for high-demand, high-revenue brands like Mango, Pull&BearThrow, VilaAll, Naked, and TopshopLove to minimize lost revenue.
*   **Investigate supply chain**: Further analyze the supply chain for these high-performing brands to understand and address the root causes of frequent stockouts.
*   **Monitor lower-performing brands**: Review the strategy for brands in the lower-left quadrant (low price, low stockout rate) to determine if adjustments are needed in pricing, marketing, or product selection.
