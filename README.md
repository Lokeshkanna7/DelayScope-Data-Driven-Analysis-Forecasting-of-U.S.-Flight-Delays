# DelayScope — U.S. Flight Delay Analytics

**R · Statistical learning · Exploratory analysis · PCA and clustering**

An academic project for EAS509 at the University at Buffalo examining flight delays using airline and airport metadata. The checked-in R Markdown implements exploratory analysis, dimensionality reduction and clustering.

## How to interpret a cluster

Compare the distribution of delays within each group against the airline and month summaries. Cluster numbers are arbitrary. A group of historically late routes does not predict whether a future flight will be late.

```r
install.packages(c("dplyr","readr","naniar","ggplot2","tidyr","rmarkdown"))
rmarkdown::render("project1.1.Rmd")
```

Set the three file paths first and check that a join does not multiply flights.

## Analytical architecture

```mermaid
flowchart TD
 A[Flights CSV] --> D[Join by IATA codes]
 B[Airlines CSV] --> D
 C[Airports CSV] --> D
 D --> E[Missing value audit]
 E --> F[Exclude cancelled and diverted flights]
 F --> G[Delay distributions and group summaries]
 F --> H[Complete delay component records]
 H --> I[Scaling and PCA]
 I --> J[First five PCs]
 J --> K[K-means with three clusters]
 K --> L[Cluster delay summaries]
```

## Implementation

| Stage | Method |
| --- | --- |
| Data | Flights, airline and airport CSVs |
| Enrichment | Left joins for airline, origin and destination metadata |
| Quality | Missingness inspection; cancelled/diverted filtering |
| EDA | Boxplots, histograms, monthly means, airport and airline summaries |
| PCA | Scaled delay components, variance explained and biplot |
| Clustering | K-means, 3 centers, 25 starts, seed 123 |
| Interpretation | Mean arrival delay by cluster |

## Reproduce the analysis

Download the [US DOT flight delays dataset](https://www.kaggle.com/datasets/usdot/flight-delays). Open [project1.1.Rmd](project1.1.Rmd) in RStudio, update the hardcoded local CSV paths, install required packages (dplyr, readr, naniar, ggplot2, tidyr), and run chunks sequentially.

## Evaluation and limitations

This notebook performs descriptive analysis rather than establishing an operational flight-delay predictor. Arrival delay is included in PCA, so clusters should not be interpreted as pre-flight predictive features. Complete-case selection may introduce bias. ARIMA forecasting, association rules and Shiny were stated as objectives in the previous documentation; they are not established by the checked-in notebook reviewed here. No independent runtime validation was performed.

[Lokesh Kanna Rajaram](https://github.com/Lokeshkanna7) · [LinkedIn](https://www.linkedin.com/in/lokeshkannarajaram/) · [Portfolio](https://lokeshkanna7.github.io/Lokesh-kanna-rajaram/)
