# Lab 6: Association Rule Mining with Apriori and FP-Growth

Name:

**Course:** MSCS 634 – Data Mining

Environment: Local Jupyter environment (VS Code, Python 3.12)

**Dataset:** UCI Online Retail Dataset (ID 352)

---

## Overview

This lab explores association rule mining techniques using the Apriori and FP-Growth algorithms. The purpose of the lab is to uncover meaningful relationships between products in the UCI Online Retail dataset. By identifying frequent itemsets and generating association rules, the analysis demonstrates how transactional data can reveal hidden customer purchasing patterns.

All code was executed in cells within a Jupyter Notebook (main.ipynb) using a local Python environment in VS Code.

---

## Data Preparation

The dataset was fetched directly from the UCI Machine Learning Repository using the ucimlrepo library. After loading, the following preprocessing steps were applied:

* Dropped missing values in Description, InvoiceDate, and CustomerID.
* Filtered for positive Quantity values only.
* Standardized item descriptions by trimming whitespace.
* Generated a unique transaction ID (TransID) by combining CustomerID and InvoiceDate.
* Grouped items per transaction for analysis.

Visualizations were generated using Matplotlib and Seaborn, including:

* A bar plot showing the top 20 most frequent items in the dataset.
* A heatmap displaying item co-occurrence among the first 50 most frequent items.

---

## Frequent Itemset Mining

### Apriori Algorithm

The Apriori algorithm was applied with a minimum support threshold of 0.01 to find frequent itemsets. The frequent itemsets were sorted by their support values and visualized using a Seaborn bar plot to show the top 20 most frequent itemsets.

### FP-Growth Algorithm

The FP-Growth algorithm was applied using the same support threshold. It generated similar frequent itemsets but executed faster due to its tree-based structure. The top 20 itemsets were also visualized using a bar plot.

Both algorithms produced consistent frequent itemsets, confirming the reliability of the patterns discovered.

---

## Association Rules

Association rules were generated from the frequent itemsets obtained from both algorithms. The confidence threshold was set to 0.3. The rules included support, confidence, and lift metrics.

Visualizations were created to interpret the rules:

* Apriori rules: Scatter plot of confidence versus lift.
* FP-Growth rules: Scatter plot of confidence versus lift.

The visualizations helped identify rules with high lift and confidence, which represent strong product associations.

---

## Comparative Analysis

| Algorithm | Minimum Support | Rules Generated | Execution Speed | Comments                                                      |
| --------- | --------------- | --------------- | --------------- | ------------------------------------------------------------- |
| Apriori   | 0.01            | High            | Moderate        | Requires more computation for larger datasets                 |
| FP-Growth | 0.01            | High            | Faster          | More efficient for large datasets due to tree-based structure |

In this analysis, the FP-Growth algorithm was faster than Apriori, confirming its scalability for large transactional data.

---

## Key Insights

* Frequent co-occurrence of items indicates potential purchase bundles.
* Strong association rules suggest opportunities for cross-selling and product recommendations.
* Visualizations improve understanding of frequent itemsets and association strengths.

---

## Challenges and Decisions

* The dataset contained missing and invalid entries that required removal.
* Sparse matrix representation was used to optimize memory during transformation.
* The minimum support threshold of 0.01 was chosen to balance computation time and relevance of itemsets.

---

## Output Files

All plots and visualizations were saved in the `lab6_outputs` directory, including:

* top_20_items.png
* cooccurrence_heatmap.png
* apriori_itemsets.png
* fpgrowth_itemsets.png
* apriori_rules.png
* fpgrowth_rules.png

---

## How to Run

1. Download the zip file and exctract from the extraction folder, run:

   ```bash
   cd lab6-main
   ```
   Always change lab6-main to the name of the extracted folder.
2. Install the required dependencies:

   ```bash
   pip install pandas seaborn matplotlib mlxtend ucimlrepo
   ```
3. Open `main.ipynb` in VS Code or Jupyter Notebook.
... Make sure to select the environment with the dependencies installed before running.
* NB! This process is memory intensive and may render your device unresponsive for a while or crash when not enough memory is available.
4. Run all cells to reproduce the outputs.

---

## References

* UCI Machine Learning Repository: Online Retail Dataset
* MLxtend Documentation: Apriori and FP-Growth Modules
* Seaborn and Matplotlib Documentation for data visualization
