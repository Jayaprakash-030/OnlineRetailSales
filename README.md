# Online Retail Sales — Customer Segmentation & Uplift Modeling

End-to-end customer analytics on transaction-level online retail data: clean raw invoices, engineer RFM features, build a hierarchical segmentation model, validate design choices through experiments, and estimate CRM campaign uplift by segment.

## Dataset

**Source:** [UCI Online Retail Dataset](https://archive.ics.uci.edu/ml/datasets/Online+Retail) (also included as `Online Retail.xlsx`)

| Field | Description |
|-------|-------------|
| InvoiceNo | Invoice number (cancellations start with `C`) |
| StockCode | Product code |
| Description | Product name |
| Quantity | Units purchased |
| InvoiceDate | Transaction timestamp |
| UnitPrice | Price per unit |
| CustomerID | Unique customer identifier |
| Country | Customer country |

**Scope used in this project**
- Analysis window: `2010-12-01` → `2011-12-09`
- ~541K raw transactions → **4,327 customers** after cleaning and aggregation

## Business Goal

Turn messy transaction logs into actionable customer segments that support CRM decisions:

1. Separate **dormant / at-risk** customers from **active / valuable** ones
2. Sub-segment active customers by purchase behavior
3. Estimate **incremental revenue potential** from segment-specific campaigns (win-back, cross-sell, VIP retention)

## Approach

### Hierarchical segmentation (two stages)

```
All customers (4,327)
        │
        ▼
  Stage 1 — KMeans (k=2) on log-RFM features
        │
   ┌────┴────┐
   │         │
Dormant    Active
AtRisk    Valuable
(~61%)     (~39%)
              │
              ▼
  Stage 2 — KMeans (k=2) on Frequency_log + Monetary_log
              │
       ┌──────┴──────┐
       │             │
  Standard        Revenue
  Customers       Drivers
```

**Why hierarchical?** A single global clustering pass mixes very different populations (long-inactive vs high-value repeat buyers). Splitting first isolates the dormant mass, then refines only the customers worth targeting with growth campaigns.

### Feature engineering

Customer-level features built from cleaned transactions:

| Feature | Definition |
|---------|------------|
| Recency | Days since last purchase (snapshot date) |
| Frequency | Distinct invoice count |
| Monetary | Total spend |
| Unique_Items | Distinct products purchased |
| Avg_Basket_Size | Monetary / Frequency |
| `*_log` | `log1p` transforms of Recency, Frequency, Monetary for skewed distributions |

**Modeling features:** log-RFM with `RobustScaler` before KMeans.

### Model selection

Cluster count and feature sets were chosen using multiple diagnostics:

- Elbow (inertia)
- Silhouette score
- Calinski–Harabasz index
- Davies–Bouldin index

**Key decisions from experiments:**
- **Stage 1:** `k=2` (Active vs Dormant) — silhouette ≈ 0.43
- **Stage 2:** `k=2` with **Frequency_log + Monetary_log only** (dropping Recency_log improved silhouette from ~0.39 → ~0.50 in feature ablation)
- **k=4 on all customers** was tested as an alternative flat segmentation (notebook 05) but the hierarchical approach was preferred for interpretability and CRM actionability

### Final segments

| Segment | Description | Typical profile |
|---------|-------------|-----------------|
| **Dormant_AtRisk** | Inactive or low-engagement customers | High recency, low frequency & spend |
| **Standard Customers** | Active but moderate value | Mid-range frequency and monetary |
| **Revenue Drivers** | High-value repeat buyers | High frequency and monetary |

## Notebook Pipeline

Run notebooks in order for the full workflow:

| Notebook | What it does |
|----------|--------------|
| `01_preprocessing_feature_engineering.ipynb` | Load data, clean records, handle cancellations/returns, engineer RFM features → `data/processed/customer_features.csv` |
| `02_modeling_segmentation.ipynb` | Scale features, select k, fit Stage-1 split (Active vs Dormant) → `data/processed/stage1_results.csv`, `active_customers.csv`, `dormant_customers.csv` |
| `03_stage2_experiments.ipynb` | Experiment with Stage-2 settings on active customers (k, scaler comparisons) |
| `04_stage2_feature_ablation.ipynb` | Compare 3-feature vs 2-feature Stage-2 models; build final hierarchical labels → `data/processed/customer_segments_final_hierarchical.csv` |
| `05_stage2_k4_experiment.ipynb` | Alternative flat `k=4` clustering on all customers (benchmark experiment) |
| `06_uplift_potential_model.ipynb` | CRM scenario modeling — Conservative / Base / Aggressive uplift, cost, net revenue, and ROI by segment |

**Earlier exploratory notebooks** (superseded by the numbered pipeline above):
- `CustomerSegmentation.ipynb` — initial EDA and clustering exploration
- `clean_customer_segmentation.ipynb` — refined cleaning and feature engineering prototype

## Data Cleaning Highlights

- Drop rows with missing `CustomerID`
- Remove invalid quantities and prices
- **Cancellation handling:** match negative-quantity rows to prior positive purchases on invoice/product keys, then drop both the cancellation and matched purchase rows
- Aggregate to customer level using the analysis snapshot date

## Uplift Modeling (Notebook 06)

A scenario-based CRM impact model — **not causal inference** — that translates segments into campaign planning:

- **Scenarios:** Conservative, Base, Aggressive
- **Per segment:** target %, uplift rate, cost per targeted customer
- **Incremental revenue:** derived from each segment's Monetary distribution (P25 / P50 / P75 by scenario)
- **Outputs:** gross uplift, campaign cost, net uplift, and ROI by segment × scenario

Example campaign actions modeled:
- *Dormant_AtRisk* → win-back email + offer
- *Standard Customers* → cross-sell / upsell nudges
- *Revenue Drivers* → VIP retention program

## Project Structure

```
OnlineRetailSales/
├── Online Retail.xlsx              # Raw dataset
├── 01_preprocessing_feature_engineering.ipynb
├── 02_modeling_segmentation.ipynb
├── 03_stage2_experiments.ipynb
├── 04_stage2_feature_ablation.ipynb
├── 05_stage2_k4_experiment.ipynb
├── 06_uplift_potential_model.ipynb
├── CustomerSegmentation.ipynb      # Legacy exploration
├── clean_customer_segmentation.ipynb
└── data/processed/
    ├── customer_features.csv
    ├── stage1_results.csv
    ├── active_customers.csv
    ├── dormant_customers.csv
    ├── active_stage2_feature_ablation_results.csv
    └── customer_segments_final_hierarchical.csv   # Final segment assignments
```

## Tech Stack

- **Python 3.12**
- **pandas**, **NumPy** — data manipulation
- **scikit-learn** — KMeans, RobustScaler, PCA, clustering metrics
- **matplotlib**, **seaborn**, **plotly** — visualization
- **Jupyter** — analysis notebooks

## Getting Started

```bash
# Clone the repo
git clone https://github.com/Jayaprakash-030/OnlineRetailSales.git
cd OnlineRetailSales

# Install dependencies (example)
pip install pandas numpy scikit-learn matplotlib seaborn plotly jupyter openpyxl

# Launch Jupyter and run notebooks 01 → 06 in order
jupyter notebook
```

> **Note:** `Online Retail.xlsx` (~23 MB) is included in the repo. Processed CSVs in `data/processed/` are pre-generated so you can start from later notebooks without re-running the full pipeline.

## Key Takeaways

- Hierarchical clustering produces more interpretable segments than a single flat model on skewed RFM data
- Dropping Recency from Stage-2 improved cluster separation — active customers are already filtered, so frequency and spend better distinguish value tiers
- Segment-level uplift modeling connects analytics output to CRM prioritization, even before running formal A/B tests
