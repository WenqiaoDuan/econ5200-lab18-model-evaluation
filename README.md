# econ5200-lab18-model-evaluation
# Model Evaluation: A Metric That Chose Itself

## Objective

I aimed to compare different classification models using multiple evaluation metrics and understand how metric selection, statistical uncertainty, and decision costs affect model selection.

## Methodology

- I evaluated logistic regression, random forest, and gradient boosting on the same test set of 3,000 rows.
- I compared the models using accuracy, ROC AUC, average precision, and minimum decision cost.
- I calculated bootstrap confidence intervals to measure the uncertainty of each evaluation metric.
- I used decision curve analysis to compare net benefits under different thresholds, including a threshold of 1/11 based on a 10:1 cost ratio.
- I implemented a paired bootstrap function to calculate confidence intervals for the differences between models.
- I created a module that includes a paired confidence interval for every comparison between two models.

## Key Findings

I found that different evaluation metrics selected different winning models. Gradient boosting had the highest accuracy (0.8923) and average precision (0.7185). Random forest had the highest ROC AUC (0.8980), while logistic regression had the lowest minimum cost (0.4347).

The random forest's ROC AUC confidence interval was [0.8837, 0.9120]. Its ROC AUC lead over gradient boosting was 0.0078, with a paired confidence interval of [0.0020, 0.0135]. Since this interval excludes zero, the difference is statistically significant.

At the threshold of 1/11, logistic regression achieved a net benefit of 0.1339, compared with 0.0954 for treating everyone.

Overall, I learned that no single model is always the best. Model selection should depend on the business objective, statistical uncertainty, and decision costs. I also learned the importance of choosing an evaluation metric before looking at the results.
