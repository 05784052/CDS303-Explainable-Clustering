# Explainable Cluster Analysis of Seoul Commercial Districts

**CDS 303 Group 9**

**Team Members:** Hyukjoon Choi, Yujin Yang


## Project Overview

This project examines the characteristics of Seoul commercial districts in the first quarter of 2025 using estimated sales and floating population data provided by the Seoul Metropolitan Government.

We integrated the two datasets, constructed features representing commercial district characteristics, and applied principal component analysis (PCA) to summarize the main dimensions of variation. We then used K-means clustering to identify four commercial district profiles, Random Forest to examine how well the engineered features distinguish the assigned clusters, and SHAP to interpret cluster membership predictions.

The analysis covers 1,571 commercial districts and provides a framework for comparing commercial environments. It is exploratory and does not establish causal relationships or predict business success.


## Research Question

**Research Question:** How do Seoul commercial districts in 2025 Q1 differ in visitor composition, activity timing, commercial scale, transaction value, and industry concentration?

**Extended Research Question:** How can Seoul commercial districts be grouped based on these characteristics, and which features contribute most to the prediction of membership in each group?


## Intended Audience

- Seoul commercial-district planning staff
- Small-business support organizations
- Business owners considering a location

The analysis aims to help planning staff and support organizations compare commercial districts, prioritize field investigations, and identify potential support needs. It also helps business owners identify locations for further investigation based on their business models.


## Analytical Workflow

| Stage | Method and Purpose |
|---|---|
| Research Question | Identify meaningful differences among Seoul commercial districts. |
| Data Integration | Combine estimated sales and floating population data at the commercial district level. |
| Feature Engineering | Construct seven selected features representing visitor composition, activity timing, commercial scale, transaction value, and industry concentration. |
| PCA | Reduce dimensionality while retaining the main sources of variation. |
| Clustering | Compare K-means and Ward hierarchical clustering and identify interpretable commercial district profiles. |
| Classification | Use Random Forest to examine how well the original-scale engineered features reproduce the assigned cluster labels. |
| SHAP | Identify the features contributing to cluster membership predictions. |
| Insights and Implications | Interpret the results and identify practical applications and limitations for the intended audience. |


## Key Findings

### PCA and Clustering

Four principal components were retained, explaining 82.20% of the variance in the preprocessed data.

The final K-means model identifies four clusters with a silhouette score of 0.3624. This solution provides interpretable commercial district profiles, although separation between clusters is limited.

| Cluster | Profile | Districts | Proportion |
|---|---|---:|---:|
| 1 | Evening-active diversified | 911 | 57.99% |
| 2 | High-sales weekday-oriented | 239 | 15.21% |
| 3 | Concentrated low-sales | 355 | 22.60% |
| 4 | Young-adult-oriented | 66 | 4.20% |
| **Total** | | **1,571** | **100.00%** |

### Classification and SHAP

The Random Forest model achieved a test accuracy of 94.07% and a balanced accuracy of 92.10%.

Largest Industry Share, Evening Activity Ratio, and Weekend-to-Weekday Ratio were the leading global features in the SHAP analysis. However, the relative importance of individual features differs across clusters.

### Main Insights

- The four clusters differ in activity timing, commercial scale, industry concentration, and relative young adult presence.
- The concentrated low-sales group has the highest mean transaction value despite having the lowest mean total sales per district.
- SHAP highlights the importance of activity timing for the high-sales group and relative young adult presence for Cluster 4.

These findings can guide further investigation of commercial districts. However, classification performance does not independently validate the clusters, and SHAP contributions do not establish causal relationships.


## Project Materials

| Material | Description |
|---|---|
| [Final Project 3 Report](Final%20Project%20Report.md) | Research question, methodology, analytical results, interpretation, practical implications, and limitations |
| [Integrated Jupyter Notebook](Final%20Project%203.ipynb) | Includes the initial data exploration from Final Project 0, data integration and PCA from Final Project 2, and clustering, classification, and SHAP analysis from Final Project 3 |
| [Figures](figures/) | Visualizations used in the final report |


## Data Sources and Access

The analysis uses two datasets provided by the Seoul Metropolitan Government.

| Dataset | Description | Data Source | Analysis Input File |
|---|---|---|---|
| 서울시 상권분석서비스(길단위인구-상권) | Estimated floating population by commercial district and quarter, including demographic and activity timing variables | [Seoul Open Data Plaza](https://data.seoul.go.kr/dataList/OA-15568/A/1/datasetView.do) | [XLSX](<서울시 상권분석서비스(길단위인구-상권).xlsx>) |
| 서울시 상권분석서비스(추정매출-상권) | Estimated sales and transaction counts by commercial district, quarter, and industry category | [Public Data Portal](https://www.data.go.kr/data/15076355/fileData.do) | [XLSX](<서울시 상권분석서비스(추정매출-상권)_2025년.xlsx>) |

Both datasets were originally downloaded in CSV format and converted to XLSX format to resolve character encoding issues affecting Korean text. The converted files used in the analysis are included in this repository and can be downloaded directly using the links above.

The notebook filters both datasets to 2025 Q1, aggregates industry-level sales and transaction counts at the commercial district level, and integrates the datasets using a one-to-one inner join.


## Reproducing the Analysis

### Required Data Files

The notebook expects the following filenames:

- `서울시 상권분석서비스(추정매출-상권)_2025년.xlsx`
- `서울시 상권분석서비스(길단위인구-상권).xlsx`

### Required Python Packages

- pandas
- numpy
- openpyxl
- matplotlib
- seaborn
- scikit-learn
- scipy
- yellowbrick
- shap

### Execution

1. Download the notebook and the two XLSX input files from this repository.
2. Place the datasets in the notebook's working directory using the filenames specified above.
3. Install the required Python packages.
4. Open `Final Project 3.ipynb` in Jupyter Notebook or JupyterLab.
5. Restart the kernel and run all cells from beginning to end.

The notebook includes the complete analytical workflow and saved outputs. Fixed random seeds are used in the analytical procedures to support reproducibility.

Refer to the final report for detailed interpretations, practical implications, and limitations.


## Generative AI Disclosure

In Final Project 1, we used ChatGPT to help identify supplementary datasets and plan website content based on the project instructions. For Final Project 2, we used Demo 6 as a reference when writing our code and limited AI assistance with code development to code review. For Final Project 3, we drew on Demos 3, 4, and 7 and Lab 3, with AI assisting in drafting, reviewing, and revising portions of the code. AI also assisted with troubleshooting and presentation planning. However, in both Final Projects 2 and 3, we relied too heavily on AI to write the notebook's analytical explanations. Despite completing the analysis, our understanding of the methods and results was insufficient, as became evident during the final presentation's Q&A session.

Following the instructor's feedback, AI use shifted toward learning and review. ChatGPT served as a learning aid during a systematic review of the original datasets, existing code, and analytical workflow to better understand the purpose of each step and the meaning and limitations of the results. Most of the analytical code remained unchanged, although AI was still used to develop revision instructions and generate code for the supplementary industry analysis. The Markdown explanations were revised based on direct study and understanding, with AI used primarily to review analytical accuracy, logical consistency, and English phrasing.

Through this experience, we learned that completing an analysis is not the same as understanding it and that we need to be able to explain the purpose of each analytical step and interpret the results in our own words. We also recognized the importance of using generative AI to support learning and analytical work rather than replace critical thinking and independent judgment. Ultimately, we recognized that responsibility for the accuracy and interpretation of our analysis rests with us, not with AI.
