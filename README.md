# Capstone 2: EmporiUm Texas and Connecticut Sales Analysis

## Project Overview
EmporiUm is a student bookstore chain that also sells tech gear, art supplies and other products. I compared sales in Texas and Connecticut to help the marketing manager decide where to focus next quarter.

**Scope:** Only stores in Texas (South region, Territory Manager Jeff "Howdy" Richards, 11 stores) and Connecticut (East region, Territory Manager Ellen Lemon, 8 stores). In-store sales, January 2022 through December 2025.

## Tools Used
- **Python and pandas:** loading, merging and summarizing the data
- **Matplotlib:** line chart and bar charts
- **Jupyter Notebook:** code, results and written findings
- **Git and GitHub:** version control, with commits as I worked

## Sales Analysis Findings

### 1. Territory Managers and Stores
| Territory | Manager | Store IDs | Cities |
|---|---|---|---|
| Texas | Jeff "Howdy" Richards | 901-911 | Arlington, Austin, Bacliff, Baytown, Beaumont, Cedar Park, Dallas, Denton, Desoto, Fort Worth, Georgetown |
| Connecticut | Ellen Lemon | 865-872 | Bridgeport, Darien, Hartford, Litchfield County, New Haven, New London, Old Saybrook, Waterbury |

### 2. Monthly Revenue
| Territory | Total Revenue | Highest Month | Lowest Month |
|---|---|---|---|
| Texas | $3,417,850.01 | Oct 2025: $168,955.72 | Jan 2022: $40,857.20 |
| Connecticut | $2,392,222.44 | Oct 2025: $115,828.46 | Feb 2022: $25,563.98 |

Texas earned more than Connecticut in 46 of 48 months, and both peaked in October 2025. The 2024 data appears to repeat 2023, so trends involving those years should be read with caution.

### 3. Store Rankings (Top 3)
| Rank | Texas Store | Revenue | Connecticut Store | Revenue |
|---|---|---|---|---|
| 1 | Beaumont | $637,818.90 | New London | $331,116.76 |
| 2 | Fort Worth | $351,772.59 | Bridgeport | $322,100.07 |
| 3 | Desoto | $330,720.12 | Hartford | $309,592.06 |

Beaumont earned almost twice as much as the next Texas store, while Connecticut's stores were close together. Dallas ranked last, but it only had sales in 14 of 48 months.

### 4. Top Rewards Customers (Top 3)
| Rank | Texas Customer | Spend | Connecticut Customer | Spend |
|---|---|---|---|---|
| 1 | Nate Jacobs | $5,240.86 | Marie S. | $4,388.87 |
| 2 | Christopher Moltisanti | $3,479.46 | Jon Snow | $3,676.21 |
| 3 | Jodie L. | $3,464.91 | Fox Mulder | $3,569.60 |

Rewards customers made up only 10.0% of Texas revenue and 11.0% of Connecticut revenue, so these rankings leave out most sales.

### 5. Product Categories
| Category | Texas Revenue Share | Texas Transactions | Connecticut Revenue Share | Connecticut Transactions |
|---|---|---|---|---|
| Technology & Accessories | 71.5% | 5,219 | 71.4% | 3,665 |
| Textbooks | 17.5% | 3,423 | 17.1% | 2,361 |
| Apparel and Merchandise | 4.2% | 4,406 | 4.5% | 3,396 |
| Art Supplies | 3.5% | 3,787 | 3.8% | 2,840 |
| Books (General) | 1.7% | 1,981 | 1.7% | 1,397 |
| Stationery and Supplies | 1.6% | 5,396 | 1.5% | 3,719 |

Technology & Accessories brought in the most money, while Stationery and Supplies had the most transactions. Apparel and Art Supplies have room to grow because they sell often and doubled in 2025 but are still under 5% of revenue.

## Business Recommendation
From January to March 2026, I recommend promoting Technology & Accessories in both territories. A 10% lift would add about 38,026 USD, compared with 11,028 USD for the other five categories combined.

| Category | Q1 2025 Revenue | Added Revenue From a 10% Lift |
|---|---|---|
| Technology & Accessories | $380,256.11 | $38,025.61 |
| Textbooks | $46,579.62 | $4,657.96 |
| Apparel and Merchandise | $24,845.24 | $2,484.52 |
| Art Supplies | $20,622.92 | $2,062.29 |
| Stationery and Supplies | $9,141.10 | $914.11 |
| Books (General) | $9,093.80 | $909.38 |

The 10% lift is an assumption, and the data does not show marketing response or profit margins.

## Visualizations
![Monthly in-store revenue by territory](q2_monthly_revenue.png)
![Revenue and transactions by category](q5_category_chart.png)

## Recorded Video Presentation
[Watch my recorded capstone presentation on Google Drive](https://drive.google.com/file/d/10n0317Wf2_ktCYzKyOyJE8mUC3507Xhi/view?usp=sharing)

This recording walks through my slides, the Jupyter notebook, all six questions and my recommendation.

## Project Files
- [`elmorry_sales_analysis.ipynb`](elmorry_sales_analysis.ipynb) — analysis for all six questions, charts and recommendation
- [`StoreSales.csv`](StoreSales.csv) — sales transactions
- [`StoreDetail.csv`](StoreDetail.csv) — store locations and territory managers
- [`Products.csv`](Products.csv) — product list
- [`ProductCategories.csv`](ProductCategories.csv) — product categories
- [`customer_list.csv`](customer_list.csv) — rewards customers
- [`q2_monthly_revenue.png`](q2_monthly_revenue.png) — monthly revenue line chart
- [`q5_category_chart.png`](q5_category_chart.png) — category bar charts
- [`elmorry_capstone2_presentation.pptx`](elmorry_capstone2_presentation.pptx) — presentation slides
- [`elmorry_capstone2_video.mp4`](elmorry_capstone2_video.mp4) — recorded video presentation
- `README.md` — project overview, findings and recommendation

## How to Run
Keep the CSV files in the same folder as the notebook, open it in Jupyter, and choose Kernel > Restart Kernel and Run All Cells.