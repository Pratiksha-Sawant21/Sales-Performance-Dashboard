# 📊 Sales Performance Dashboard {#bar_chart-sales-performance-dashboard}

An interactive **Power BI Sales Performance Dashboard** built to analyze
sales, profit, customers, products, categories, and regional
performance. The project transforms raw sales transaction data into
actionable business insights using data cleaning, KPI analysis,
visualization, DAX, and interactive filtering.

## 🎯 Project Objectives {#dart-project-objectives}

-   Clean and preprocess the sales dataset.
-   Calculate key sales and profitability KPIs.
-   Analyze monthly sales trends.
-   Compare regional sales performance.
-   Identify top-performing products and customers.
-   Analyze category-wise and state-wise sales.
-   Study the relationship between sales and profit.
-   Provide actionable business recommendations.
-   Present the results through an interactive Power BI dashboard.

## 🛠️ Tools & Technologies {#hammer_and_wrench-tools--technologies}

  Tool                              Purpose
  --------------------------------- ---------------------------------
  Python                            Data cleaning and preprocessing
  Pandas                            Data manipulation
  Matplotlib                        Exploratory visualization
  Jupyter Notebook / Google Colab   Data analysis
  Power BI Desktop                  Interactive dashboard
  DAX                               KPI and measure calculations
  Excel / CSV                       Source data
  GitHub                            Version control and portfolio

## 📂 Project Structure {#open_file_folder-project-structure}

``` text
Sales-Performance-Dashboard/
│
├── data/
│   ├── raw/
│   │   └── superstore.csv
│   └── processed/
│       └── clean_superstore.csv
│
├── notebooks/
│   └── Sales_Performance_Analysis.ipynb
│
├── powerbi/
│   └── Sales_Performance_Dashboard.pbix
│
├── reports/
│   └── Sales_Performance_Business_Insights_Report.pdf
│
├── screenshots/
│   └── dashboard.png
│
├── README.md
└── .gitignore
```

## 📊 Dataset {#bar_chart-dataset}

The dataset contains sales transactions with fields such as:

-   Order ID
-   Order Date
-   Customer ID
-   Customer Name
-   Product ID
-   Product Name
-   Category
-   Sub-Category
-   Region
-   State
-   City
-   Segment
-   Sales
-   Profit
-   Quantity
-   Discount
-   Ship Mode

## 🧹 Data Cleaning & Preprocessing {#broom-data-cleaning--preprocessing}

The data preparation process included:

-   Checking missing values.
-   Checking duplicate records.
-   Correcting data types.
-   Converting date fields.
-   Creating Year, Month, Month Number, and Day fields.
-   Validating Sales, Profit, Quantity, and Discount.
-   Standardizing categorical fields.
-   Creating a clean dataset for Power BI.

## 📐 Key DAX Measures {#triangular_ruler-key-dax-measures}

### Total Sales

``` DAX
Total Sales = SUM(Sheet1[Sales])
```

### Total Profit

``` DAX
Total Profit = SUM(Sheet1[Profit])
```

### Total Orders

``` DAX
Total Orders = DISTINCTCOUNT(Sheet1[Order ID])
```

### Total Customers

``` DAX
Total Customers = DISTINCTCOUNT(Sheet1[Customer ID])
```

### Average Order Value

``` DAX
Average Order Value = DIVIDE([Total Sales], [Total Orders])
```

### Profit Margin % {#profit-margin-}

``` DAX
Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0) * 100
```

> Replace `Sheet1` with your actual Power BI table name if different.

## 📈 Dashboard Features {#chart_with_upwards_trend-dashboard-features}

### KPI Cards

-   Total Sales
-   Total Profit
-   Total Orders
-   Total Customers
-   Average Order Value
-   Profit Margin %

### Interactive Visuals

1.  **Monthly Sales Trend** --- shows sales movement from January to
    December.
2.  **Region-wise Sales Performance** --- compares West, East, Central,
    and South.
3.  **Category-wise Sales Performance** --- compares Technology,
    Furniture, and Office Supplies.
4.  **Top 10 Products by Sales** --- identifies the highest-selling
    products.
5.  **Top 10 Customers by Sales** --- identifies high-value customers.
6.  **Top 10 States by Sales** --- identifies leading geographic
    markets.
7.  **Sales vs Profit Analysis** --- examines the relationship between
    revenue and profit.
8.  **Interactive Slicers** --- Year, Region, Category, and Segment.

## 💡 Key Business Insights {#bulb-key-business-insights}

### 1. West and East are the major revenue regions {#1-west-and-east-are-the-major-revenue-regions}

West generates approximately
**$0.73M** in sales and East approximately **$`<!-- -->`{=html}0.68M**.
Together, they contribute roughly **61% of total sales**.

### 2. South is the weakest major region {#2-south-is-the-weakest-major-region}

South contributes approximately **\$0.39M**, indicating an opportunity
to improve customer acquisition, distribution, product availability, and
sales coverage.

### 3. Technology is the largest sales category {#3-technology-is-the-largest-sales-category}

Technology contributes approximately **36.4%** of sales, followed by
Furniture at about **32.3%** and Office Supplies at about **31.3%**.

### 4. Sales strengthen toward the end of the year {#4-sales-strengthen-toward-the-end-of-the-year}

The monthly trend shows stronger performance from September onward, with
November and December among the strongest months.

### 5. California is the leading state {#5-california-is-the-leading-state}

California generates approximately **\$0.50M** in sales, followed by New
York and Texas.

### 6. High-value customers contribute meaningful revenue {#6-high-value-customers-contribute-meaningful-revenue}

The Top 10 Customers analysis identifies a group of customers with
substantially higher spending. These customers should be prioritized for
retention and relationship management.

### 7. The business is profitable, but margin improvement is possible {#7-the-business-is-profitable-but-margin-improvement-is-possible}

Total profit is approximately **$286.40K** on **$`<!-- -->`{=html}2.30M
sales**, resulting in a **12.47% profit margin**.

### 8. Sales and profit generally have a positive relationship {#8-sales-and-profit-generally-have-a-positive-relationship}

Higher-sales observations generally tend to generate higher profit, but
some observations require review because high revenue does not always
translate proportionally into profit.

## 📌 Business Recommendations {#pushpin-business-recommendations}

1.  Protect West and East performance through customer retention.
2.  Improve South-region performance by investigating acquisition,
    pricing, product mix, and distribution.
3.  Prepare inventory and marketing capacity for the September--December
    sales peak.
4.  Create targeted retention strategies for high-value customers.
5.  Review discounts, pricing, and product profitability to improve the
    12.47% margin.
6.  Investigate high-sales/low-profit products or transactions.
7.  Continue growing Technology while monitoring Furniture and Office
    Supplies.
8.  Use the dashboard for regular monthly performance reviews.

## 🖥️ Dashboard Preview {#desktop_computer-dashboard-preview}

Place the final dashboard screenshot at:

``` text
screenshots/dashboard.png
```

Then display it in GitHub with:

``` markdown
![Sales Performance Dashboard](screenshots/dashboard.png)
```

## 📄 Business Insights Report {#page_facing_up-business-insights-report}

The detailed PDF report is available at:

``` text
reports/Sales_Performance_Business_Insights_Report.pdf
```

It contains the KPI summary, eight business insights, recommended
actions, management takeaways, conclusion, and dashboard preview.

## 🚀 How to Run the Project {#rocket-how-to-run-the-project}

### 1. Clone the repository {#1-clone-the-repository}

``` bash
git clone https://github.com/YOUR_USERNAME/Sales-Performance-Dashboard.git
cd Sales-Performance-Dashboard
```

### 2. Run the analysis {#2-run-the-analysis}

Open:

``` text
notebooks/Sales_Performance_Analysis.ipynb
```

Run the notebook to perform data cleaning and analysis.

### 3. Open Power BI {#3-open-power-bi}

Open:

``` text
powerbi/Sales_Performance_Dashboard.pbix
```

### 4. Refresh the data {#4-refresh-the-data}

In Power BI Desktop:

**Home → Refresh**

If the source path changed:

**Home → Transform Data → Data Source Settings**

### 5. Explore the dashboard {#5-explore-the-dashboard}

Use the **Year, Region, Category, and Segment** slicers to interact with
the report.

## 📊 Project Deliverables {#bar_chart-project-deliverables}

  Deliverable                 Status
  --------------------------- --------
  Cleaned Dataset             ✅
  Python / Jupyter Notebook   ✅
  Power BI Dashboard          ✅
  DAX Measures                ✅
  Interactive Slicers         ✅
  Business Insights           ✅
  Business Insights PDF       ✅
  README Documentation        ✅
  GitHub Repository           ✅

## 📚 Skills Demonstrated {#books-skills-demonstrated}

-   Data Cleaning
-   Data Preprocessing
-   Exploratory Data Analysis
-   Business Analytics
-   KPI Development
-   DAX
-   Power BI
-   Data Visualization
-   Sales Analysis
-   Customer Analysis
-   Product Analysis
-   Regional Analysis
-   Profitability Analysis
-   Business Insight Generation
-   Dashboard Design
-   Git & GitHub

## 👩‍💻 Author {#woman_technologist-author}

**Pratiksha Rajendra Sawant**

MSc Statistics \| Data Analytics \| Power BI \| Python \| SQL

## 🔮 Future Improvements {#crystal_ball-future-improvements}

Potential enhancements include:

-   Year-over-Year Sales Growth
-   Year-over-Year Profit Growth
-   Sales Forecasting
-   Customer Segmentation
-   RFM Analysis
-   Product-level Profit Margin
-   Discount vs Profit Analysis
-   Region-wise Profitability
-   Monthly Sales Forecast
-   Drill-through pages
-   Power BI tooltip pages

## 📬 Conclusion {#mailbox_with_mail-conclusion}

The **Sales Performance Dashboard** demonstrates how raw transactional
data can be transformed into meaningful business intelligence. By
combining Python-based data preparation with Power BI visualization and
DAX measures, the project provides a clear view of sales trends,
customers, products, categories, regional performance, and
profitability.

The dashboard can support management in identifying growth
opportunities, improving profitability, retaining valuable customers,
and making data-driven sales decisions.

------------------------------------------------------------------------

⭐ **If you found this project useful, consider giving the repository a
star!**
