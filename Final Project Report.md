# Explainable Cluster Analysis of Seoul Commercial Districts

G9 Team Project: Hyukjoon Choi, Yujin Yang

## 1. Research Question and Intended Audience

**Research Question:** How do Seoul commercial districts in 2025 Q1 differ in visitor composition, activity timing, commercial scale, transaction value, and industry concentration?

**Extended Research Question:** How can Seoul commercial districts be grouped based on these characteristics, and which features contribute most to the prediction of membership in each group?

**Target Audience:** Seoul commercial-district planning staff, small-business support organizations, and business owners considering a location.

**Purpose:** Our analysis aims to help planning staff and small-business support organizations compare commercial districts, prioritize field investigations, and identify where tailored support may be warranted. It also helps business owners identify potential locations for further investigation based on their business models. The analysis does not establish the effectiveness of specific interventions or predict business success.

## 2. Data Integration and PCA Summary

### Data Integration

This project uses two datasets from Seoul Open Data Plaza: floating population (서울시 상권분석서비스(길단위인구-상권)) and estimated sales (서울시 상권분석서비스(추정매출-상권)).

The two datasets cover different time periods. To ensure temporal consistency, we restricted both datasets to the first quarter of 2025. Sales data are recorded by commercial district and industry, whereas floating population data are already aggregated at the district level. Since commercial districts are the units of analysis, we aggregated sales amounts and transaction counts at the district level and combined the two datasets through a one-to-one inner join.

| Data Integration Stage | Number of Districts |
|---|---:|
| Floating population districts in 2025 Q1 | 1,650 |
| Estimated sales districts in 2025 Q1 | 1,572 |
| Matched districts | 1,572 |
| Districts excluded due to undefined selected ratios | 1 |
| **Final analysis sample** | **1,571** |

Each row of the integrated dataset represents one commercial district in 2025 Q1. The inner join excludes districts without a match rather than assuming their sales are zero. District 3110946 was excluded because its selected ratios were undefined.

### Feature Engineering and Preprocessing

We constructed 10 candidate features representing visitor composition, activity timing, commercial scale, transaction value, sales relative to floating population, and industry concentration. Based on their relevance to the research question, interpretability, and potential redundancy, we retained the following seven features.

| Selected Feature | Definition | Analytical Purpose |
|---|---|---|
| Male Proportion | Male floating population divided by the combined male and female floating population | Gender composition |
| Young Adult Ratio | Floating population in their 20s divided by the combined floating population in their 30s, 40s, and 50s | Relative young adult presence |
| Evening Activity Ratio | (17:00–21:00 population / 4) divided by (11:00–14:00 population / 3) | Intraday activity patterns |
| Weekend-to-Weekday Ratio | Mean weekend-day population divided by mean weekday population | Weekly activity patterns |
| Total Sales | Estimated sales summed across industries within each district | Commercial scale |
| Average Transaction Value | Total estimated sales divided by total recorded transactions | Average monetary value per transaction |
| Largest Industry Share | Sales of the highest-sales industry divided by total district sales | Industry concentration |

The evening and weekend activity ratios rely on the assumptions that the time-slot counts represent interval totals and that the day-specific population counts are comparable. These ratios are proxies based on the published column labels, not verified hourly or daily rates.

We compared candidate correlations using a common complete-case sample. Male Proportion was retained instead of Gender Ratio because both describe gender composition (r = 0.992). Friday Activity Ratio was excluded in favor of the full weekday comparison. Sales per Traffic was excluded for interpretive reasons because floating population does not necessarily represent actual customers, not because of strong correlation with Total Sales (r = 0.286). Although Evening Activity Ratio and Weekend-to-Weekday Ratio were positively correlated (r = 0.759), both were retained because they capture different aspects of activity timing. Identifiers and categorical codes were excluded from PCA and clustering. Undefined selected ratios were not imputed.

A `log(1 + x)` transformation was applied to Evening Activity Ratio, Weekend-to-Weekday Ratio, Total Sales, and Average Transaction Value to compress large values while retaining valid zeros in the activity ratios. All seven PCA inputs were then standardized to prevent differences in units and measurement scales from dominating the variance-based analysis. The original-scale engineered features were retained for subsequent cluster profiling and classification.

### PCA Results and Component Selection

PCA was applied to the seven preprocessed features to summarize the main dimensions of variation among commercial districts.

| Principal Component | Explained Variance | Cumulative Explained Variance |
|---|---:|---:|
| PC1 | 31.39% | 31.39% |
| PC2 | 24.85% | 56.25% |
| PC3 | 14.57% | 70.82% |
| PC4 | 11.39% | 82.20% |
| PC5 | 10.28% | 92.49% |
| PC6 | 4.69% | 97.17% |
| PC7 | 2.83% | 100.00% |

The above-average eigenvalue rule supports three PCs, while the largest adjacent decline in the scree plot occurs between PC2 and PC3. We retained four PCs because this is the smallest number needed to reach the chosen cumulative explained variance threshold of 80%.

The four retained components represent the following dimensions:

- **PC1 — Activity timing and gender composition:** Weekend activity (+0.581) and evening activity (+0.585) contrast with male proportion (−0.432).
- **PC2 — Industry concentration versus commercial scale:** Largest industry share (+0.641) contrasts with total sales (−0.608), with transaction value (+0.372) also contributing.
- **PC3 — Relative young adult presence:** Young adult ratio (+0.839) dominates, contrasting with transaction value (−0.344) and total sales (−0.312).
- **PC4 — Transaction value and commercial scale:** Average transaction value (+0.744), young adult ratio (+0.481), and total sales (+0.404) contribute positively.

Beyond meeting the 80% cumulative explained variance threshold, retaining PC4 preserves additional variation associated with average transaction value. Commercial districts with similar total sales may differ in their average transaction values, a distinction that can help business owners compare locations in relation to their business models.

![Individual and cumulative explained variance](figures/pca_variance.png)

![PCA eigenvalue scree plot](figures/pca_scree.png)

## 3. Clustering Methodology and Evaluation

### Clustering Methods and Input Variables

We used the scores of the four retained principal components, which together explain 82.20% of the total variance, without further standardization to preserve the differences in variance among the retained components. Using Euclidean distance, we compared two clustering algorithms:

- **K-means:** Well-suited for continuous PCA scores, as it iteratively assigns districts to their nearest centroids and updates the centroids to minimize within-cluster squared distances.
- **Ward hierarchical clustering:** Offers a bottom-up alternative that minimizes the increase in within-cluster squared error at each merge.

Comparing the two methods allowed us to evaluate which approach achieves a better balance between within-cluster cohesion and between-cluster separation.

### Evaluation and Selection of the Number of Clusters

We evaluated K-means and Ward solutions with 2 to 13 clusters using the silhouette score. We also applied the elbow method to examine changes in within-cluster sum of squared errors (SSE) for K-means over k = 2–19. To avoid determining the number of clusters solely on the basis of a single evaluation metric, we compared cluster sizes and original-scale mean feature values for the K-means solutions with two, four, and six clusters.

| Clustering Method | Number of Clusters | Silhouette Score |
|---|---:|---:|
| K-means | 2 | 0.3670 |
| **K-means** | **4** | **0.3624** |
| K-means | 6 | 0.2379 |
| Ward hierarchical clustering | 4 | 0.3475 |

We selected **K-means with four clusters** because its silhouette score (0.3624) is nearly as high as the maximum achieved with two clusters (0.3670) and exceeds that of Ward hierarchical clustering at k = 4 (0.3475). Unlike a two-cluster solution, four clusters distinguish a young-adult-oriented group and a concentrated, low-sales group, allowing business owners to compare more specific commercial environments in relation to their business models. The smallest cluster contains 66 districts.

Although the SSE elbow occurs at k = 6 (distortion: 3,497.139), the six-cluster solution has a substantially lower silhouette score of 0.2379. This solution further separates high-concentration groups by sales level while retaining a young-adult-oriented group (62 districts). Rather than relying solely on the SSE elbow, we retained four clusters because they offer a higher silhouette score while providing interpretable profiles with fewer clusters.

The silhouette score of 0.3624 suggests limited cluster separation. Nevertheless, the four-cluster solution offers a reasonable balance between clustering quality and practical interpretability.

![K-means silhouette scores](figures/kmeans_silhouette.png)

![Ward silhouette scores](figures/ward_silhouette.png)

![K-means distortion elbow](figures/elbow.png)

### Final Clustering Model and Cluster Distribution

The final K-means model was fitted using the following settings.

| Parameter | Setting |
|---|---|
| Input variables | PC1–PC4 |
| Number of clusters (`n_clusters`) | 4 |
| Random seed (`random_state`) | 2025 |
| Number of initializations (`n_init`) | 10 |
| Distance metric | Euclidean distance |

Ten initializations reduce dependence on a single starting configuration, while the fixed random seed supports reproducibility under the same execution conditions.

The resulting cluster assignments were added to the original-scale engineered features for subsequent cluster profiling. The four clusters were named according to their distinguishing characteristics, which are discussed in Section 4.

| Cluster | Name | Number of Districts | Proportion |
|---|---|---:|---:|
| 1 | Evening-active diversified | 911 | 57.99% |
| 2 | High-sales weekday-oriented | 239 | 15.21% |
| 3 | Concentrated low-sales | 355 | 22.60% |
| 4 | Young-adult-oriented | 66 | 4.20% |
| **Total** | | **1,571** | **100.00%** |

Cluster 1 accounts for more than half of the districts, whereas Cluster 4 represents only 4.20% of the sample. These differences in cluster size are also relevant to the choice of evaluation metrics for the subsequent classification analysis.

### Visualization of Clustering Results

In the PC1–PC2 scatter plot, the high-sales weekday-oriented cluster tends to occupy lower PC1 values, while the concentrated low-sales cluster tends to occupy higher PC2 values. The evening-active diversified and young-adult-oriented clusters overlap considerably in this projection.

In the PC3–PC4 scatter plot, the young-adult-oriented cluster is more distinguishable along the positive PC3 direction, while the other three clusters overlap substantially. This pattern is consistent with the strong positive coefficient (+0.839) of Young Adult Ratio in PC3.

The red crosses represent the cluster centroids. Because clustering was performed using all four retained principal components, each two-dimensional plot represents only part of the clustering space. Although the plots reveal distinct distributional patterns, the visual overlap and the silhouette score of 0.3624 suggest that the four-cluster solution captures meaningful differences among districts while exhibiting limited cluster separation.

![Cluster assignments and centroids in PC1–PC2](figures/clusters_pc1_pc2.png)

![Cluster assignments and centroids in PC3–PC4](figures/clusters_pc3_pc4.png)

## 4. Cluster Profiles and Interpretation

### Cluster Profiling Method

We grouped the original-scale engineered features by cluster to characterize differences in visitor composition, activity patterns, commercial scale, transaction value, and industry concentration. Means and medians retain the original units; standardized means are used only for the heatmap. The box plots for total sales and average transaction value use a logarithmic vertical axis without transforming the underlying values.

### Mean Feature Profiles

| Feature | Cluster 1 | Cluster 2 | Cluster 3 | Cluster 4 |
|---|---:|---:|---:|---:|
| Male Proportion | 46.89% | 50.74% | 47.44% | 45.63% |
| Young Adult Ratio | 0.316 | 0.301 | 0.304 | 1.191 |
| Evening Activity Ratio | 1.083 | 0.752 | 1.017 | 1.070 |
| Weekend-to-Weekday Ratio | 1.041 | 0.745 | 1.025 | 1.009 |
| Total Sales (billion KRW) | 10.93 | 46.23 | 1.40 | 13.11 |
| Average Transaction Value (KRW) | 24,866 | 53,518 | 95,917 | 19,544 |
| Largest Industry Share | 37.95% | 51.21% | 81.80% | 41.63% |

### Median Feature Profiles

| Feature | Cluster 1 | Cluster 2 | Cluster 3 | Cluster 4 |
|---|---:|---:|---:|---:|
| Male Proportion | 46.71% | 50.16% | 47.31% | 46.40% |
| Young Adult Ratio | 0.282 | 0.285 | 0.273 | 1.152 |
| Evening Activity Ratio | 1.086 | 0.761 | 1.028 | 1.017 |
| Weekend-to-Weekday Ratio | 1.048 | 0.750 | 1.034 | 1.000 |
| Total Sales (billion KRW) | 4.415 | 12.753 | 0.388 | 3.025 |
| Average Transaction Value (KRW) | 22,320 | 33,498 | 44,009 | 18,059 |
| Largest Industry Share | 35.19% | 46.60% | 84.20% | 35.50% |

The mean and median profiles reveal differences across the four clusters. The standardized mean heatmap facilitates comparisons across features measured on different scales, while the box plots illustrate within-cluster variation and differences in feature distributions.

![Standardized mean cluster profiles](figures/heatmap.png)

![Male Proportion by cluster](figures/male proportion.png)

![Young Adult Ratio by cluster](figures/young adult ratio.png)

![Evening Activity Ratio by cluster](figures/evening activity ratio.png)

![Weekend-to-Weekday Ratio by cluster](figures/weekend to weekday ratio.png)

![Total Sales by cluster (log axis)](figures/total sales.png)

![Average Transaction Value by cluster (log axis)](figures/average transaction value.png)

![Largest Industry Share by cluster](figures/largest industry share.png)

### Supplementary Industry Analysis

The original feature profiles describe differences in commercial scale, visitor composition, activity patterns, transaction value, and industry concentration. However, Largest Industry Share does not identify the dominant industry or indicate how many industry categories are recorded in each district. To investigate these characteristics in greater detail, we linked the existing cluster assignments to the industry-level sales records for 2025 Q1.

We examined the number of recorded industry categories, transaction counts, industry sales shares, commercial district types, and a representative example from Cluster 3. This supplementary analysis uses the existing cluster assignments without modifying the clustering inputs or results.

There are 62 distinct industry categories recorded across the 1,571 commercial districts included in the analysis.

| Cluster | Mean Number of Recorded Industry Categories per District | Median Transaction Count per District |
|---|---:|---:|
| 1 | 16.50 | 204,733 |
| 2 | 17.52 | 318,601 |
| 3 | 3.32 | 9,906 |
| 4 | 15.47 | 246,535.5 |

Cluster 2 has the highest mean number of recorded industry categories per district, followed by Clusters 1 and 4. In contrast, Cluster 3 has an average of only 3.32 recorded industry categories per district. Cluster 2 also has the highest median transaction count, followed by Clusters 4 and 1, while Cluster 3 has a substantially lower median of 9,906.

#### Top Three Industries by Sales

| Cluster | First | Second | Third |
|---|---|---|---|
| 1 | Korean restaurants (17.61%) | Medical clinics (9.67%) | Pharmaceuticals (8.24%) |
| 2 | Korean restaurants (13.47%) | Clothing (10.73%) | Seafood retail (9.45%) |
| 3 | Korean restaurants (26.02%) | Pharmaceuticals (10.52%) | Fruit and vegetable retail (9.46%) |
| 4 | Korean restaurants (22.32%) | Pubs (8.97%) | Coffee and beverage businesses (8.05%) |

Korean restaurants account for the largest share of estimated sales in all four clusters, although their sales shares and the other leading industries differ. These percentages represent each industry's share of total estimated sales within its cluster rather than the average industry share across individual districts. Business owners should therefore examine the broader industry composition rather than focusing solely on the highest-selling industry.

#### Commercial District Types

| Cluster | Neighborhood Commercial Districts | Special Tourist Zones | Developed Commercial Districts | Traditional Markets |
|---|---:|---:|---:|---:|
| 1 | 626 | 2 | 124 | 159 |
| 2 | 81 | 4 | 110 | 44 |
| 3 | 287 | 0 | 2 | 66 |
| 4 | 41 | 0 | 13 | 12 |
| **Total** | **1,035** | **6** | **249** | **281** |

Commercial district types provide additional context for interpreting the clusters. They were not used as clustering inputs.

### Cluster 1: Evening-Active Diversified

Cluster 1 contains 911 districts (58.0%). It has the lowest mean Largest Industry Share (38.0%) and the highest mean evening and weekend activity ratios (1.083 and 1.041, respectively). Under the stated population aggregation assumptions, these ratios indicate greater evening and weekend activity relative to lunchtime and weekday activity, respectively, on average. The lower mean Largest Industry Share indicates less concentrated industry sales.

Korean restaurants, pubs, and karaoke businesses account for 17.61%, 3.93%, and 0.66% of cluster sales, respectively. Business owners who depend on evening or weekend visitors could investigate these districts and assess whether extended operating hours or complementary services would suit their business models. However, visitor activity patterns alone do not establish purchasing demand or the profitability of longer operating hours.

### Cluster 2: High-Sales Weekday-Oriented

Cluster 2 contains 239 districts (15.2%). It has the highest mean total sales (46.2 billion KRW) and male proportion (50.7%), along with the lowest mean evening and weekend activity ratios (0.752 and 0.745). Developed commercial districts account for 46.0% of this cluster, compared with 15.8% of the full analytical sample. Under the stated population aggregation assumptions, these ratios indicate stronger weekday and lunchtime activity relative to weekend and evening activity, respectively, on average.

Korean restaurants, clothing stores, and coffee and beverage businesses account for 13.47%, 10.73%, and 2.91% of cluster sales, respectively. Businesses targeting weekday visitors could investigate these districts, although high aggregate sales do not necessarily indicate strong demand for a particular industry or time period.

### Cluster 3: Concentrated Low-Sales

Cluster 3 contains 355 districts (22.6%). Neighborhood commercial districts account for 80.8% of this cluster, compared with 65.9% of the full analytical sample. It has the lowest mean total sales (1.40 billion KRW) but the highest mean Average Transaction Value (95,917 KRW) and Largest Industry Share (81.8%). The cluster has an average of only 3.32 recorded industry categories per district, compared with approximately 15 to 18 in the other clusters. Among its 355 districts, 84 have virtually all their recorded sales concentrated in a single industry, and Korean restaurants are the highest-selling industry in 164 districts.

Its substantially lower median transaction count of 9,906 is consistent with the coexistence of relatively high transaction values and low district-level total sales. A high average transaction value does not necessarily indicate a large commercial market.

Pharmaceuticals, private academies, and art academies account for 10.52%, 5.17%, and 1.22% of cluster sales, respectively. Business owners in specialized industries could investigate individual districts where their industries already account for substantial sales.

#### Representative District: Naebang Station Exit 1

The Naebang Station Exit 1 district (내방역 1번) is the closest observation to the Cluster 3 centroid in the four-dimensional PCA space.

| Recorded Industry | Share of District Sales |
|---|---:|
| Art academies | 85.36% |
| Coffee and beverage businesses | 14.64% |
| **Total** | **100.00%** |

Art academies account for 85.4% of its recorded sales, illustrating how strongly sales can be concentrated in a particular industry.

These findings highlight the importance of examining individual industry composition and transaction patterns when evaluating Cluster 3. However, the recorded categories do not necessarily cover every industry operating in a district, and existing industry sales do not establish the viability of a new business.

### Cluster 4: Young-Adult-Oriented

Cluster 4 contains 66 districts (4.2%). Its mean Young Adult Ratio is 1.191, approximately four times the corresponding values in the other clusters. This ratio compares the estimated floating population of people in their 20s with that of people in their 30s, 40s, and 50s combined. The cluster also has the lowest mean Average Transaction Value (19,544 KRW) and the second-highest median transaction count (246,535.5). Together, these characteristics describe relatively high transaction counts and lower transaction values alongside a greater relative presence of young adults.

Coffee and beverage businesses, convenience stores, and Korean snack restaurants account for 8.05%, 6.37%, and 2.59% of cluster sales, respectively. Businesses offering relatively inexpensive products or targeting young adults could investigate these districts. However, floating population data do not identify the ages of actual customers or establish their purchasing preferences.

### Overall Interpretation

The median values reinforce the general characteristics of the four clusters. Cluster 1 has the highest median evening and weekend activity ratios (1.086 and 1.048), while Cluster 2 has the highest median total sales (12.75 billion KRW). Cluster 3 has the lowest median total sales (0.388 billion KRW) and the highest median Largest Industry Share (84.2%) and Average Transaction Value (44,009 KRW). Cluster 4 has the highest median Young Adult Ratio (1.152).

Mean sales exceed median sales in every cluster, so mean values alone should not be treated as representative of a typical district. The cluster names describe general group characteristics rather than the characteristics of every individual district.

The four clusters provide a framework for comparing commercial environments according to visitor composition, activity patterns, commercial scale, transaction value, and industry concentration. Business owners can use these profiles to identify districts for further investigation based on their target customers, operating hours, pricing strategies, and revenue models. These interpretations reflect observed commercial patterns rather than demonstrated business suitability or profitability.

## 5. Classification Methodology and Performance

### Classification Method and Input Variables

Random Forest was selected because it combines multiple decision trees, each trained on a bootstrap sample, while considering a random subset of features at each split. This randomization increases diversity among trees and helps control overfitting.

The target variable is the assigned cluster, and the predictors are the seven original-scale engineered features described in Section 2. District identifiers, principal component scores, and membership-derived variables were excluded from the predictors. No additional standardization was applied because Random Forest uses decision trees that split observations based on feature values rather than distances between observations.

The purpose of classification is to examine how well the original-scale engineered features distinguish the assigned clusters and to provide a model for the subsequent SHAP analysis.

### Data Splitting and Evaluation Strategy

The data were divided into a 70% training set and a 30% test set using stratified sampling to preserve the relative proportions of the four clusters.

| Dataset | Number of Districts |
|---|---:|
| Training set | 1,099 |
| Test set | 472 |
| **Total** | **1,571** |

Model selection was performed using stratified five-fold cross-validation within the training set. The same cross-validation splits were used for all parameter comparisons, while the test set was reserved for final model evaluation. A fixed random state of 42 was used for reproducibility.

Balanced accuracy was selected as the primary evaluation metric because the clusters differ substantially in size and this metric assigns equal weight to each cluster's recall. Model selection was based exclusively on cross-validation within the training set.

### Baseline Random Forest

The baseline Random Forest was evaluated using 100 decision trees and a fixed random state of 42.

| Evaluation Metric | Baseline Random Forest |
|---|---:|
| Mean training balanced accuracy | 1.0000 |
| Mean validation balanced accuracy | 0.8919 |
| Validation score standard deviation | 0.0343 |

The gap between mean training and validation balanced accuracy suggests possible overfitting, as the model performs better on its training data than on the validation folds.

### Hyperparameter Tuning

We compared three `max_features` settings (`None`, `sqrt`, and `0.5`), corresponding to seven, two, and three candidate features per split, respectively.

| `max_features` | Candidate Features per Split | Mean Validation Balanced Accuracy | Standard Deviation |
|---|---:|---:|---:|
| `None` | 7 | 0.8816 | 0.0325 |
| `sqrt` | 2 | 0.8919 | 0.0343 |
| `0.5` | 3 | 0.8783 | 0.0322 |

The comparison favors `sqrt`, although the validation scores vary across folds.

We then performed grid search to evaluate feature subsampling, depth restrictions, and minimum leaf sizes across 18 parameter combinations, resulting in 90 cross-validation fits and one final refit.

| Hyperparameter | Values Evaluated | Selected Value |
|---|---|---|
| `max_features` | `None`, `sqrt`, `0.5` | `sqrt` |
| `max_depth` | `None`, `5`, `10` | `None` |
| `min_samples_leaf` | `1`, `5` | `1` |

The number of trees (`n_estimators = 100`) and random state (`random_state = 42`) remained fixed throughout the comparison.

Grid search selected the baseline settings: unrestricted depth, `sqrt`, and a minimum leaf size of 1. The selected model achieved a mean validation balanced accuracy of 0.8919. Therefore, tuning did not improve performance within the tested parameter grid.

### Final Model Performance

Both the baseline and tuned Random Forest models were evaluated on the same held-out test set.

| Model | Test Accuracy | Test Balanced Accuracy |
|---|---:|---:|
| Baseline Random Forest | 94.07% | 92.10% |
| Tuned Random Forest | 94.07% | 92.10% |

Both models achieved identical test performance. The selected Random Forest model was retained for the subsequent SHAP analysis.

#### Classification Report

| Cluster | Precision | Recall | F1-Score | Support |
|---|---:|---:|---:|---:|
| 1 — Evening-active diversified | 0.94 | 0.98 | 0.96 | 274 |
| 2 — High-sales weekday-oriented | 0.95 | 0.88 | 0.91 | 72 |
| 3 — Concentrated low-sales | 0.93 | 0.88 | 0.90 | 106 |
| 4 — Young-adult-oriented | 1.00 | 0.95 | 0.97 | 20 |
| Macro average | 0.96 | 0.92 | 0.94 | 472 |
| Weighted average | 0.94 | 0.94 | 0.94 | 472 |

Recall is lower for Clusters 2 and 3 (0.88 each) than for Clusters 1 and 4 (0.98 and 0.95, respectively). However, Cluster 4 has only 20 test observations, so its estimated performance is more sensitive to individual prediction outcomes.

#### Confusion Matrix and Misclassification Patterns

The baseline and tuned models produced identical confusion matrices. The largest off-diagonal count is 12 Cluster 3 districts predicted as Cluster 1; five Cluster 2 districts are also predicted as Cluster 1.

These errors indicate that the model does not always reproduce the original cluster assignments accurately, with most misclassifications involving predictions of Cluster 1. Individual district characteristics should therefore be examined alongside cluster membership.

![Tuned Random Forest confusion matrix](figures/tuned_confusion.png)

### Interpretation of Classification Performance

The high classification accuracy indicates that Random Forest can reproduce the existing cluster assignments with relatively few errors. However, because the cluster labels were generated from the full analytical dataset using transformations of the same seven features, these results do not independently validate the clusters or establish generalization to new districts or time periods.

The classification model instead provides a basis for examining which original-scale engineered features contribute to cluster membership predictions through SHAP.

## 6. SHAP Analysis and Interpretation

### SHAP Methodology

We applied SHAP (SHapley Additive exPlanations) to the selected Random Forest model using the 472 test observations. The analysis explains how the seven original-scale engineered features contribute to the predicted probability of membership in each cluster.

We used `TreeExplainer` to calculate SHAP values for the Random Forest model. The calculated SHAP values were verified by reconstructing the predicted class probabilities from the base values and feature contributions. The maximum absolute difference between the reconstructed and original predicted probabilities was approximately 2.41 × 10⁻¹⁵, confirming numerical consistency.

Global feature importance summarizes the magnitude of these contributions across all test observations and four class outputs. Cluster-specific beeswarm plots show the magnitude and direction of feature contributions to each cluster prediction. Each plot includes all test observations, not only districts assigned to the displayed cluster.

### Global Feature Importance

Global feature importance was calculated by averaging absolute SHAP values across test observations and the four class outputs, with equal weight assigned to each class output. The bar plot uses the original feature names and shows the average magnitude of each feature's contribution across the four cluster predictions.

Largest Industry Share, Evening Activity Ratio, and Weekend-to-Weekday Ratio are the leading global features. These results highlight the importance of industry concentration and activity timing in distinguishing the assigned clusters through the classification model.

Global feature importance summarizes contribution magnitudes rather than directions. The cluster-specific SHAP plots provide further insight into how high or low feature values contribute to the prediction of membership in each cluster.

![Global mean absolute SHAP values across class outputs](figures/shap_global.png)

### Cluster-Specific SHAP Analysis

In the cluster-specific beeswarm plots, red indicates high feature values and blue indicates low values. Positive SHAP values contribute to higher predicted probabilities of membership in the displayed cluster, while negative values contribute to lower probabilities.

#### Cluster 1: Evening-Active Diversified

Lower industry share and higher evening and weekend ratios support membership predictions. These contributions are consistent with Cluster 1 having the lowest mean Largest Industry Share (37.95%) and the highest mean Evening Activity Ratio (1.083) and Weekend-to-Weekday Ratio (1.041).
![Cluster 1 SHAP beeswarm plot](figures/shap_cluster_1.png)

#### Cluster 2: High-Sales Weekday-Oriented

Lower weekend and evening ratios and higher sales support membership predictions.

Although Cluster 2 has the highest mean and median total sales, its two timing ratios rank above sales in its SHAP summary. This illustrates the difference between a feature's prominence in the cluster profiles and its importance in the classification model.

For the intended audience, these results suggest that comparisons of high-sales districts should consider activity timing alongside commercial scale rather than focusing on sales alone.

![Cluster 2 SHAP beeswarm plot](figures/shap_cluster_2.png)

#### Cluster 3: Concentrated Low-Sales

Higher industry concentration, lower total sales, and higher average transaction value support membership predictions, consistent with its concentrated, low-sales profile.

The supplementary industry analysis shows that Cluster 3 has approximately one-fifth as many recorded industry categories per district as the other clusters. Although industry count is not a classification input, this finding complements the SHAP results by providing additional evidence of the cluster's concentrated commercial structure.

Business owners comparing low-sales districts should therefore examine industry concentration, transaction value, and dominant industries rather than relying on total sales alone.

![Cluster 3 SHAP beeswarm plot](figures/shap_cluster_3.png)

#### Cluster 4: Young-Adult-Oriented

Young Adult Ratio dominates, with high values supporting membership predictions. Lower average transaction values also support membership predictions, but their contributions are considerably smaller.

These results are consistent with Cluster 4 having the highest mean and median Young Adult Ratio and the lowest mean and median Average Transaction Value. Despite its lower global importance, Young Adult Ratio is especially important for distinguishing Cluster 4 through the classification model.

![Cluster 4 SHAP beeswarm plot](figures/shap_cluster_4.png)

### Comparison with Descriptive Cluster Profiles

The SHAP results generally align with the descriptive cluster profiles while serving a different analytical purpose. Descriptive profiles characterize the districts assigned to each cluster, whereas SHAP explains how features contribute to the classification model's predictions.

Two particularly informative findings emerge from this comparison. First, although Cluster 2 is characterized by high sales, activity timing contributes more strongly than sales to its membership predictions. Second, Young Adult Ratio is particularly important for Cluster 4 despite its lower global importance. These findings demonstrate why examining both global and cluster-specific feature contributions is useful.

SHAP explains the Random Forest model's predictions rather than directly explaining the K-means clustering process. These contributions do not establish causal relationships or independently validate the identified clusters.

## 7. Key Findings and Practical Implications

### Key Findings

1. The four clusters differ in activity timing, commercial scale, industry concentration, and relative young adult presence.
2. The concentrated low-sales group has the highest mean transaction value despite having the lowest mean total sales per district.
3. SHAP highlights the importance of activity timing for the high-sales group and relative young adult presence for Cluster 4.

### Addressing the Research Question

Our analysis addresses the research question by identifying four commercial district profiles that differ in visitor composition, activity timing, commercial scale, transaction value, and industry concentration. Cluster 2 has the highest mean male proportion (0.507), while Cluster 4 has the lowest (0.456) and a substantially higher Young Adult Ratio than the other clusters. Cluster 3 has the highest mean and median transaction value despite having the lowest mean and median district-level total sales, whereas Cluster 4 has the lowest mean and median transaction value.

SHAP provides further insight into the features that contribute to cluster membership predictions. Although Cluster 2 has the highest mean and median sales, its activity timing ratios contribute more strongly to its predictions. Young Adult Ratio is particularly important for Cluster 4 despite its lower global importance. Together, these findings provide a meaningful characterization of commercial districts, although the limited separation between clusters means that individual districts may not fully reflect their assigned profiles.

### Practical Implications

#### Business Owners

Business owners can use the identified profiles to compare potential locations based on their business models. For example, businesses that rely on relatively low-value transactions and high transaction volumes could investigate Cluster 4, which has the lowest mean and median transaction value and the second-highest median transaction count. Businesses seeking higher revenue per transaction could investigate Cluster 3, which has the highest mean and median transaction value but substantially fewer recorded industry categories and a lower median transaction count. Examining the dominant industry and industry-specific sales would help determine whether individual districts warrant further investigation.

#### Commercial-District Planning Staff

Commercial-district planning staff can compare the evening-active profile of Cluster 1 with the weekday-oriented profile of Cluster 2 when prioritizing field investigations of service hours. The SHAP results suggest that investigations of Cluster 2 should consider weekday and lunchtime activity alongside sales rather than focusing on sales alone.

#### Small-Business Support Organizations

Small-business support organizations can investigate whether concentrated districts in Cluster 3 would benefit from support for existing industries or efforts to attract new industries, depending on local conditions. The distinctive age composition of Cluster 4 also provides a basis for investigating tailored outreach.

These findings provide a starting point for comparing commercial districts and identifying potential business locations or support needs. They do not establish business suitability, predict profitability, or demonstrate the effectiveness of policy interventions.

## 8. Limitations and Future Improvements

### Limitations

#### Time Period

The analysis covers only the first quarter of 2025. Commercial activity and visitor patterns may vary across seasons, academic schedules, and years. The identified profiles may therefore not represent long-term commercial conditions.

#### Data Coverage and Measurement

The population variables are based on estimates derived from mobile telecommunications data rather than direct counts of visitors or purchasing customers. The analysis excludes unmatched districts and districts with undefined selected ratios. In addition, the activity timing ratios rely on unverified assumptions about the aggregation of population counts. The results should therefore be interpreted as estimated commercial district characteristics rather than exact measurements.

#### PCA and Clustering

The four retained principal components explain 82.20% of the variance in the preprocessed data, leaving 17.80% unrepresented. K-means favors compact groups, and the silhouette score of 0.3624 indicates limited separation between clusters. Individual districts may therefore differ from their assigned cluster profiles, and cluster membership should be considered alongside district-specific characteristics.

#### Classification and SHAP

Random Forest achieves 94.07% test accuracy and 92.10% balanced accuracy. However, the cluster labels were generated from the full analytical dataset using transformations of the same underlying features. These results measure how well the model reproduces existing cluster assignments rather than independently validating the clusters or establishing generalization to new districts or time periods. SHAP explains the model's predictions but does not establish causal relationships.

#### Business Profitability

High sales or high average transaction values do not necessarily indicate high profitability. The dataset does not include rental costs, labor costs, detailed competition measures, or business survival rates. The findings should therefore guide further investigation rather than serve as direct recommendations for business investment.

### Future Improvements

Future research could incorporate multiple quarters and years to assess the stability of the identified profiles and verify the aggregation definitions of the population data.

Sensitivity analysis using different numbers of principal components and alternative clustering approaches could help assess the robustness of the cluster assignments. Independent data could also be used to evaluate the classification model.

Additional information on store counts, rental and labor costs, competition, industry-specific profitability, and business survival rates would support more comprehensive comparisons of commercial districts and provide a stronger basis for business location decisions.
