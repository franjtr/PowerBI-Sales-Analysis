**Data Preparation**

* Data Type Standardization:** Converted the `Discount %` column in the *Dim Promotion* table from mixed text formats to strict numerical values for accurate calculations.

* Data Enrichment:** Populated missing attributes in the *Fact Table* by merging queries with *Product* and *Discount* dimension tables, ensuring data completeness before modeling.



**Data Model (Star Schema):**

* Established **One-to-Many (1:*)** relationships between Dimension tables (*Customer, Product, Promotion* and the Fact table.

* Implemented two Date tables. The second table utilizes an **inactive relationship**, activated via DAX measures to allow for dynamic period comparisons.

![Data Model Schema](images/data_model_schema.png)


**Sales Overview Page:**

* Displays Total Orders, Sales by City, Average Discount by Category and Sales over time.

* A new Profit column was added to the fact table assuming 10% profit per Sale, the scatterplot shows the perfect correlation between Profit and Net Sales.

![Sales Overview](images/sales_overview.png)


**Dynamic Period Comparison:**

* Features a flexible filtering system allowing users to compare Total Sales, Profit, or Units Sold across any custom time range (interacting with the secondary Date table).

![Dynamic Period Comparison](images/dynamic_period_comparison.png)


**Product Profitability Analysis:**

* Highlights top and bottom performers. Bar charts clearly identify the \*\*Top 5\*\* and \*\*Bottom 5\*\* products based on Sales Quantity and Profit margins.

![Product Profitability Analysis](images/product_profitability_analysis.png)


**Table Visual:**

* Includes a detailed table visual, only relevant records are displayed based on user selection.

![Multidimensional Filtering](images/multidimensional_filtering.png)  











