Key Insights
The dataset contains 5,000 customer records and 14 variables.
There are no missing values in the dataset, and the variables are numeric.
The target variable Personal Loan is imbalanced: 9.6% customers accepted the loan, while 90.4% did not.
The dataset initially contained negative Experience values, with a minimum of -3, which were addressed during preprocessing.
Income appears to be an important differentiating factor between customers who accepted and did not accept the personal loan.
The original Logistic Regression model achieved:
95.60% test accuracy
82.50% precision for loan customers
68.75% recall for loan customers
75.00% F1-score
96.71% ROC-AUC
The model's high ROC-AUC indicates strong ability to distinguish between likely loan acceptors and non-acceptors.
The confusion matrix shows that the model is relatively conservative: it makes few false-positive predictions but misses some actual loan customers.
To address class imbalance, SMOTE with balanced class weighting was also explored.
The SMOTE approach increased recall to approximately 92.71%, but precision decreased to approximately 50.28%.
This demonstrates an important precision-recall trade-off: increasing the model's ability to identify potential borrowers also increases false-positive predictions.
Model Recommendation

For the current stage of your project, I would select the original Logistic Regression model as the primary model.

Why?

95.60% accuracy + 82.50% precision + 68.75% recall + 96.71% ROC-AUC gives you a strong and reasonably balanced baseline.

The SMOTE model should not be presented as simply "better". Instead, explain that it is useful when the business prioritizes finding as many potential borrowers as possible, because its recall is much higher.

Business interpretation
If the bank wants more targeted marketing with fewer false positives → Original Logistic Regression
If the bank wants to identify almost every potential borrower → SMOTE-based model
Recommendations / Future Improvements

Since you're still learning, I would explicitly mention that the model can be optimized further.

Future improvements
Hyperparameter tuning for Logistic Regression.
Cross-validation to obtain a more robust estimate of model performance.
Threshold optimization instead of automatically using the default 0.50 threshold.
Compare SMOTE and class_weight='balanced' separately to understand their individual effects.
Perform feature selection and investigate multicollinearity.
Analyze Logistic Regression coefficients/odds ratios to understand feature influence.
Compare Logistic Regression with other classification algorithms such as Decision Tree, Random Forest, and XGBoost.
Improve the preprocessing workflow by fitting preprocessing steps only on the training data to reduce the possibility of data leakage.
Further investigate whether the detected outliers represent genuine high-value customers or data-quality issues.
Evaluate models using business-focused metrics rather than relying primarily on accuracy.


Conclusion

The Logistic Regression model performed well on the Axe Bank Personal Loan dataset, achieving 95.60% test accuracy and a ROC-AUC of 96.71%. For customers who accepted a personal loan, the model achieved 82.50% precision, 68.75% recall, and a 75.00% F1-score.

Since the target variable was imbalanced, SMOTE with balanced class weighting was also explored. This improved recall to approximately 92.71%, but reduced precision to approximately 50.28%. This highlights the trade-off between identifying more potential borrowers and reducing false-positive predictions.

Based on the current evaluation, the original Logistic Regression model provides a strong baseline and is preferred when precision and targeted customer identification are important. However, this project is part of my ongoing learning process, and the model can be further optimized through hyperparameter tuning, cross-validation, threshold optimization, feature selection, and comparison with other machine-learning algorithms.

Project status

Learning / Portfolio Project — Further optimization is possible.
