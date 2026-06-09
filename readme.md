# 📊 Data Science — Lab Exam MCQ Bank
### 455 Multiple Choice Questions | All Major Topics Covered

> **Instructions:** Each question has four options (A–D). Correct answers are marked at the end of each section.

---

## 📌 SECTION 1: Python & Data Science Libraries (Q1–Q25)

**Q1.** Which Python library is primarily used for numerical computations and array operations?
- A) Pandas
- B) NumPy
- C) Matplotlib
- D) Scikit-learn

**Answer: B**

---

**Q2.** In Pandas, which method is used to read a CSV file into a DataFrame?
- A) `pd.load_csv()`
- B) `pd.open_csv()`
- C) `pd.read_csv()`
- D) `pd.import_csv()`

**Answer: C**

---

**Q3.** What does `df.shape` return in Pandas?
- A) Data types of all columns
- B) Number of null values
- C) A tuple of (rows, columns)
- D) Column names only

**Answer: C**

---

**Q4.** Which of the following is used to handle missing values in a Pandas DataFrame?
- A) `df.fillna()`
- B) `df.replace()`
- C) `df.dropna()`
- D) All of the above

**Answer: D**

---

**Q5.** What is the output of `np.zeros((3, 3))`?
- A) A 3×3 matrix of ones
- B) A 3×3 identity matrix
- C) A 3×3 matrix of zeros
- D) An error

**Answer: C**

---

**Q6.** Which Scikit-learn function splits data into training and testing sets?
- A) `split_data()`
- B) `train_test_split()`
- C) `data_split()`
- D) `partition_data()`

**Answer: B**

---

**Q7.** In a Pandas DataFrame, `df.describe()` provides:
- A) Only the mean and median
- B) Summary statistics (count, mean, std, min, quartiles, max)
- C) The column data types
- D) The correlation matrix

**Answer: B**

---

**Q8.** Which function in Matplotlib creates a scatter plot?
- A) `plt.bar()`
- B) `plt.line()`
- C) `plt.scatter()`
- D) `plt.plot()`

**Answer: C**

---

**Q9.** What does `df.groupby('col').mean()` do?
- A) Groups rows by 'col' and computes the sum
- B) Groups rows by 'col' and computes the mean of each group
- C) Drops rows where 'col' is null
- D) Filters rows where 'col' equals 'mean'

**Answer: B**

---

**Q10.** Which library is used to create interactive visualizations in Python?
- A) Matplotlib
- B) Seaborn
- C) Plotly
- D) NumPy

**Answer: C**

---

**Q11.** The `fit()` method in Scikit-learn is used to:
- A) Make predictions on new data
- B) Train the model on training data
- C) Evaluate model accuracy
- D) Split data into folds

**Answer: B**

---

**Q12.** What does `StandardScaler` in Scikit-learn do?
- A) Normalizes data to range [0, 1]
- B) Standardizes features to have mean=0 and std=1
- C) Removes outliers from data
- D) Encodes categorical variables

**Answer: B**

---

**Q13.** Which encoding technique converts categorical labels to integer values?
- A) One-Hot Encoding
- B) Label Encoding
- C) Binary Encoding
- D) Frequency Encoding

**Answer: B**

---

**Q14.** In Pandas, `df.corr()` computes:
- A) Covariance matrix
- B) Pairwise correlation of columns
- C) Mean of each column
- D) Standard deviation of each column

**Answer: B**

---

**Q15.** What is a pipeline in Scikit-learn used for?
- A) Visualizing model performance
- B) Chaining multiple preprocessing steps and a model into one object
- C) Splitting data into multiple sets
- D) Saving a trained model to disk

**Answer: B**

---

**Q16.** Which method checks for duplicate rows in a Pandas DataFrame?
- A) `df.unique()`
- B) `df.duplicated()`
- C) `df.check_duplicates()`
- D) `df.is_copy()`

**Answer: B**

---

**Q17.** What does `iloc` stand for in Pandas?
- A) Index Location (integer-based)
- B) Item Location
- C) Integrated Location
- D) Index Label

**Answer: A**

---

**Q18.** Which NumPy function returns the dot product of two matrices?
- A) `np.multiply()`
- B) `np.cross()`
- C) `np.dot()`
- D) `np.product()`

**Answer: C**

---

**Q19.** A confusion matrix in Scikit-learn can be generated using:
- A) `metrics.accuracy_score()`
- B) `metrics.confusion_matrix()`
- C) `metrics.f1_score()`
- D) `metrics.roc_auc_score()`

**Answer: B**

---

**Q20.** What does `pickle` module do in Python for ML?
- A) Visualizes model output
- B) Serializes and saves Python objects (including trained models)
- C) Splits data into batches
- D) Computes gradient descent

**Answer: B**

---

**Q21.** Which Seaborn function creates a heatmap?
- A) `sns.scatter()`
- B) `sns.heatmap()`
- C) `sns.pairplot()`
- D) `sns.distplot()`

**Answer: B**

---

**Q22.** `df.value_counts()` in Pandas returns:
- A) Number of unique values in the DataFrame
- B) Count of occurrences of each unique value in a Series
- C) Sum of all numeric values
- D) Mean of each column

**Answer: B**

---

**Q23.** Which parameter in `train_test_split()` ensures reproducibility?
- A) `shuffle=True`
- B) `stratify`
- C) `random_state`
- D) `test_size`

**Answer: C**

---

**Q24.** Which of the following is NOT a feature selection method?
- A) Recursive Feature Elimination (RFE)
- B) SelectKBest
- C) PCA
- D) MinMaxScaler

**Answer: D**

---

**Q25.** What does `np.argmax()` return?
- A) The maximum value in an array
- B) The index of the maximum value in an array
- C) The sum of all elements
- D) The sorted array

**Answer: B**

---

## 📌 SECTION 2: Statistics & Mathematics for Data Science (Q26–Q65)

**Q26.** The mean of the dataset {4, 8, 6, 5, 3, 2, 8, 9, 2, 5} is:
- A) 5.0
- B) 5.2
- C) 4.8
- D) 6.0

**Answer: B**

---

**Q27.** Which measure of central tendency is most affected by outliers?
- A) Median
- B) Mode
- C) Mean
- D) Range

**Answer: C**

---

**Q28.** Standard deviation is the square root of:
- A) Mean
- B) Variance
- C) Covariance
- D) Correlation

**Answer: B**

---

**Q29.** If a dataset has a normal distribution, approximately what percentage of values fall within ±1 standard deviation of the mean?
- A) 50%
- B) 68%
- C) 95%
- D) 99.7%

**Answer: B**

---

**Q30.** The formula for variance is:
- A) σ = Σ(xᵢ - μ) / N
- B) σ² = Σ(xᵢ - μ)² / N
- C) σ² = Σxᵢ / N
- D) σ = √(Σxᵢ / N)

**Answer: B**

---

**Q31.** Pearson correlation coefficient ranges from:
- A) 0 to 1
- B) -∞ to +∞
- C) -1 to +1
- D) 0 to 100

**Answer: C**

---

**Q32.** A Pearson correlation of -0.9 indicates:
- A) No correlation
- B) Strong positive correlation
- C) Strong negative correlation
- D) Weak negative correlation

**Answer: C**

---

**Q33.** In hypothesis testing, the p-value represents:
- A) The probability that the null hypothesis is true
- B) The probability of observing results at least as extreme as the data, assuming the null hypothesis is true
- C) The significance level
- D) The effect size

**Answer: B**

---

**Q34.** Which test is used to compare means of two independent groups?
- A) Chi-Square test
- B) ANOVA
- C) Independent samples t-test
- D) Paired t-test

**Answer: C**

---

**Q35.** The Central Limit Theorem states that:
- A) Larger datasets always give better predictions
- B) The sampling distribution of the mean approaches a normal distribution as sample size increases
- C) All distributions are normal if enough data is collected
- D) Standard deviation decreases as sample size increases

**Answer: B**

---

**Q36.** Which probability distribution is used to model binary outcomes?
- A) Normal distribution
- B) Poisson distribution
- C) Bernoulli distribution
- D) Exponential distribution

**Answer: C**

---

**Q37.** Bayes' Theorem is expressed as:
- A) P(A|B) = P(B|A) × P(A) / P(B)
- B) P(A|B) = P(A) + P(B)
- C) P(A∩B) = P(A) × P(B)
- D) P(A|B) = P(A) / P(B)

**Answer: A**

---

**Q38.** What is the interquartile range (IQR)?
- A) Q3 - Q1
- B) Q2 - Q1
- C) Max - Min
- D) Q4 - Q2

**Answer: A**

---

**Q39.** An outlier is typically defined as a value that lies more than _______ IQRs from the quartiles.
- A) 1.0
- B) 1.5
- C) 2.0
- D) 3.0

**Answer: B**

---

**Q40.** The Poisson distribution is used for:
- A) Continuous data
- B) Counting the number of events in a fixed interval of time or space
- C) Modeling binary outcomes
- D) Describing symmetric data

**Answer: B**

---

**Q41.** Which of the following is a dimensionality reduction technique?
- A) K-Means
- B) PCA (Principal Component Analysis)
- C) Random Forest
- D) Gradient Boosting

**Answer: B**

---

**Q42.** In linear algebra, the transpose of matrix A is denoted as:
- A) A⁻¹
- B) Aᵀ
- C) A²
- D) |A|

**Answer: B**

---

**Q43.** The gradient of a function points in the direction of:
- A) Maximum decrease
- B) Maximum increase
- C) No change
- D) The nearest local minimum

**Answer: B**

---

**Q44.** In gradient descent, what does the learning rate control?
- A) Number of iterations
- B) Size of steps taken toward the minimum
- C) Number of features used
- D) Size of the training dataset

**Answer: B**

---

**Q45.** R-squared (R²) in regression represents:
- A) The slope of the regression line
- B) The proportion of variance in the dependent variable explained by the model
- C) The residual error
- D) The correlation between features

**Answer: B**

---

**Q46.** Which loss function is used in linear regression?
- A) Cross-entropy loss
- B) Hinge loss
- C) Mean Squared Error (MSE)
- D) Log loss

**Answer: C**

---

**Q47.** What is covariance used to measure?
- A) Spread of a single variable
- B) The direction of the linear relationship between two variables
- C) The average value of a dataset
- D) The frequency of an event

**Answer: B**

---

**Q48.** A Type I error in hypothesis testing is:
- A) Failing to reject a false null hypothesis
- B) Rejecting a true null hypothesis (false positive)
- C) Accepting an incorrect alternative hypothesis
- D) Using the wrong test statistic

**Answer: B**

---

**Q49.** Which of the following is NOT a measure of dispersion?
- A) Variance
- B) Standard deviation
- C) Mean
- D) Range

**Answer: C**

---

**Q50.** The probability that two independent events A and B both occur is:
- A) P(A) + P(B)
- B) P(A) × P(B)
- C) P(A) - P(B)
- D) P(A) / P(B)

**Answer: B**

---

**Q51.** What does a skewness value of 0 indicate?
- A) The data is perfectly symmetric
- B) The data is heavily skewed to the right
- C) The data has high kurtosis
- D) The data has no variance

**Answer: A**

---

**Q52.** Which of the following is a non-parametric test?
- A) t-test
- B) ANOVA
- C) Mann-Whitney U test
- D) z-test

**Answer: C**

---

**Q53.** The eigenvalues in PCA represent:
- A) The direction of maximum variance
- B) The amount of variance explained by each principal component
- C) The mean of each feature
- D) The correlation between components

**Answer: B**

---

**Q54.** Log transformation in data preprocessing is used to:
- A) Normalize categorical data
- B) Handle right-skewed distributions and reduce the effect of outliers
- C) Increase the number of features
- D) Convert numerical to categorical data

**Answer: B**

---

**Q55.** In statistics, what is degrees of freedom?
- A) The number of data points in a dataset
- B) The number of values free to vary in a calculation
- C) The maximum value in a dataset
- D) The number of independent variables in a model

**Answer: B**

---

**Q56.** What is the median of {3, 5, 1, 8, 7}?
- A) 3
- B) 5
- C) 4
- D) 6

**Answer: B**

---

**Q57.** In a normally distributed dataset, the mean, median, and mode are:
- A) Always different
- B) Equal
- C) Skewed to the right
- D) Only mean equals mode

**Answer: B**

---

**Q58.** Regularization in machine learning is used to:
- A) Speed up training
- B) Prevent overfitting by penalizing large model coefficients
- C) Increase model complexity
- D) Improve feature engineering

**Answer: B**

---

**Q59.** L1 regularization adds which term to the loss function?
- A) Square of the weights
- B) Absolute value of the weights
- C) Fourth power of the weights
- D) Square root of the weights

**Answer: B**

---

**Q60.** The difference between L1 (Lasso) and L2 (Ridge) regularization is:
- A) L1 can produce sparse models; L2 cannot
- B) L2 can produce sparse models; L1 cannot
- C) Both produce identical results
- D) L1 penalizes the square of weights; L2 penalizes the absolute value

**Answer: A**

---

**Q61.** What is the purpose of cross-validation?
- A) To increase training data size
- B) To estimate model performance on unseen data and reduce overfitting
- C) To select features automatically
- D) To tune the learning rate

**Answer: B**

---

**Q62.** In k-fold cross-validation, the dataset is divided into:
- A) 2 folds — training and testing
- B) k equal folds; model is trained k times, each time using a different fold as validation
- C) Random subsets of equal size
- D) Only training and validation sets

**Answer: B**

---

**Q63.** Z-score standardization transforms data so that:
- A) All values fall between 0 and 1
- B) The distribution has mean=0 and standard deviation=1
- C) All outliers are removed
- D) The data follows a uniform distribution

**Answer: B**

---

**Q64.** Which scaling technique is sensitive to outliers?
- A) StandardScaler
- B) RobustScaler
- C) MinMaxScaler
- D) MaxAbsScaler

**Answer: C**

---

**Q65.** The chi-square test is used to:
- A) Compare means of two groups
- B) Test independence between two categorical variables
- C) Measure variance in continuous data
- D) Perform regression analysis

**Answer: B**

---

## 📌 SECTION 3: Supervised Learning (Q66–Q120)

**Q66.** Supervised learning requires:
- A) Labeled training data
- B) Unlabeled data
- C) No training data
- D) Only test data

**Answer: A**

---

**Q67.** Which of the following is a supervised learning algorithm?
- A) K-Means
- B) DBSCAN
- C) Support Vector Machine (SVM)
- D) Autoencoders

**Answer: C**

---

**Q68.** In linear regression, the relationship between input and output is assumed to be:
- A) Polynomial
- B) Logarithmic
- C) Linear
- D) Exponential

**Answer: C**

---

**Q69.** The cost function for logistic regression is:
- A) Mean Squared Error
- B) Binary Cross-Entropy (Log Loss)
- C) Hinge Loss
- D) Huber Loss

**Answer: B**

---

**Q70.** What is the output of a logistic regression model?
- A) A continuous value
- B) A probability value between 0 and 1
- C) A class label directly
- D) A weight vector

**Answer: B**

---

**Q71.** Which activation function is used in logistic regression?
- A) ReLU
- B) Tanh
- C) Sigmoid
- D) Softmax

**Answer: C**

---

**Q72.** In a Decision Tree, the root node is:
- A) The node with the least information gain
- B) The node with the highest information gain (most important feature)
- C) A leaf node
- D) Always a numerical feature

**Answer: B**

---

**Q73.** Information Gain in a Decision Tree is calculated using:
- A) Gini Impurity
- B) Entropy
- C) Variance
- D) Both A and B (depending on the criterion used)

**Answer: D**

---

**Q74.** Gini Impurity is 0 when:
- A) All samples belong to different classes
- B) All samples belong to the same class (pure node)
- C) The tree is at maximum depth
- D) The dataset is balanced

**Answer: B**

---

**Q75.** Which algorithm is used to build a Decision Tree?
- A) K-Means
- B) ID3 / CART / C4.5
- C) Apriori
- D) EM Algorithm

**Answer: B**

---

**Q76.** Overfitting in a Decision Tree can be reduced by:
- A) Increasing tree depth
- B) Pruning the tree
- C) Adding more features
- D) Removing the root node

**Answer: B**

---

**Q77.** K-Nearest Neighbors (KNN) is:
- A) A parametric algorithm
- B) A non-parametric, lazy learning algorithm
- C) An unsupervised algorithm
- D) A deep learning algorithm

**Answer: B**

---

**Q78.** In KNN, increasing K generally leads to:
- A) Higher variance, lower bias
- B) Lower variance, higher bias (smoother decision boundary)
- C) Overfitting
- D) No change in performance

**Answer: B**

---

**Q79.** The distance metric most commonly used in KNN is:
- A) Manhattan distance
- B) Euclidean distance
- C) Cosine similarity
- D) Hamming distance

**Answer: B**

---

**Q80.** Support Vector Machines (SVM) find the optimal hyperplane by:
- A) Minimizing the number of support vectors
- B) Maximizing the margin between the two classes
- C) Minimizing entropy
- D) Maximizing Gini impurity

**Answer: B**

---

**Q81.** Support vectors in SVM are:
- A) All data points in the training set
- B) Only the data points closest to the decision boundary (hyperplane)
- C) The centroids of each class
- D) Random selected data points

**Answer: B**

---

**Q82.** The kernel trick in SVM is used to:
- A) Speed up training on large datasets
- B) Map data into a higher-dimensional space to make it linearly separable
- C) Reduce overfitting
- D) Handle missing values

**Answer: B**

---

**Q83.** Which kernel is most commonly used in SVM for non-linear problems?
- A) Linear kernel
- B) Polynomial kernel
- C) RBF (Radial Basis Function) kernel
- D) Sigmoid kernel

**Answer: C**

---

**Q84.** Naive Bayes assumes:
- A) Features are correlated
- B) Features are conditionally independent given the class label
- C) Data follows a uniform distribution
- D) Target variable is continuous

**Answer: B**

---

**Q85.** Naive Bayes is commonly used for:
- A) Image classification
- B) Text classification and spam detection
- C) Clustering tasks
- D) Regression problems

**Answer: B**

---

**Q86.** Which metric measures the proportion of correctly predicted instances out of all instances?
- A) Precision
- B) Recall
- C) Accuracy
- D) F1-Score

**Answer: C**

---

**Q87.** Precision is defined as:
- A) TP / (TP + FN)
- B) TP / (TP + FP)
- C) (TP + TN) / (TP + TN + FP + FN)
- D) 2 × Precision × Recall / (Precision + Recall)

**Answer: B**

---

**Q88.** Recall (Sensitivity) is defined as:
- A) TP / (TP + FP)
- B) TP / (TP + FN)
- C) TN / (TN + FP)
- D) (TP + TN) / Total

**Answer: B**

---

**Q89.** The F1-Score is:
- A) The arithmetic mean of precision and recall
- B) The harmonic mean of precision and recall
- C) The geometric mean of precision and recall
- D) Precision divided by recall

**Answer: B**

---

**Q90.** When should you prefer recall over precision?
- A) When false positives are more costly (e.g., spam detection)
- B) When false negatives are more costly (e.g., cancer diagnosis)
- C) When the dataset is perfectly balanced
- D) Never; precision always matters more

**Answer: B**

---

**Q91.** ROC curve plots:
- A) Precision vs. Recall
- B) True Positive Rate (TPR) vs. False Positive Rate (FPR)
- C) Accuracy vs. Loss
- D) F1-Score vs. threshold

**Answer: B**

---

**Q92.** A model with AUC = 0.5 is:
- A) A perfect model
- B) Equivalent to random guessing
- C) A very good model
- D) Worse than random

**Answer: B**

---

**Q93.** Multiple Linear Regression differs from Simple Linear Regression in that:
- A) It uses a different cost function
- B) It involves multiple independent variables
- C) It is only for classification
- D) It cannot handle outliers

**Answer: B**

---

**Q94.** Multicollinearity in regression refers to:
- A) High correlation between the target variable and features
- B) High correlation among independent variables, which can distort coefficient estimates
- C) The presence of outliers in the data
- D) Non-linear relationships between features

**Answer: B**

---

**Q95.** Which metric is used to evaluate regression models?
- A) Accuracy
- B) F1-Score
- C) Mean Absolute Error (MAE)
- D) AUC-ROC

**Answer: C**

---

**Q96.** Which regression technique is used when the dependent variable is a count?
- A) Linear Regression
- B) Logistic Regression
- C) Poisson Regression
- D) Ridge Regression

**Answer: C**

---

**Q97.** What is the purpose of the bias term in regression?
- A) To increase model complexity
- B) To allow the regression line to not pass through the origin (intercept)
- C) To regularize the model
- D) To reduce variance

**Answer: B**

---

**Q98.** The bias-variance tradeoff states that:
- A) High bias models overfit; high variance models underfit
- B) High bias models underfit; high variance models overfit
- C) Bias and variance always move in the same direction
- D) Bias and variance are independent of model complexity

**Answer: B**

---

**Q99.** Underfitting occurs when:
- A) The model is too complex and learns noise
- B) The model is too simple and fails to capture the underlying pattern
- C) The training set is too large
- D) The number of features is too high

**Answer: B**

---

**Q100.** Which of the following is a solution to overfitting?
- A) Increase model complexity
- B) Remove regularization
- C) Use more training data or apply regularization
- D) Increase the number of epochs

**Answer: C**

---

**Q101.** In a binary classification task, the sigmoid function outputs a value between:
- A) -1 and 1
- B) 0 and 1
- C) 0 and ∞
- D) -∞ and +∞

**Answer: B**

---

**Q102.** Elastic Net regularization combines:
- A) L1 and L3 regularization
- B) L1 (Lasso) and L2 (Ridge) regularization
- C) L2 and L4 regularization
- D) Dropout and L2 regularization

**Answer: B**

---

**Q103.** Which algorithm assumes that the data separating two classes can be done with a straight line or flat hyperplane?
- A) Naive Bayes
- B) Linear SVM
- C) Decision Tree
- D) KNN

**Answer: B**

---

**Q104.** Polynomial regression is a special case of:
- A) Logistic regression
- B) Multiple linear regression
- C) Regularized regression
- D) Naive Bayes

**Answer: B**

---

**Q105.** In supervised learning, "ground truth" refers to:
- A) Model predictions
- B) The actual labeled output values in the training data
- C) Features used for training
- D) The test dataset

**Answer: B**

---

**Q106.** Stratified sampling in train/test split ensures:
- A) Equal number of samples from each feature
- B) Each split maintains the same class distribution as the original dataset
- C) No overlap between training and testing data
- D) Random selection of features

**Answer: B**

---

**Q107.** Class imbalance in classification refers to:
- A) Features with different scales
- B) Significantly more samples of one class than others
- C) High correlation between features
- D) Large number of missing values

**Answer: B**

---

**Q108.** SMOTE stands for:
- A) Supervised Model Over-Training Evaluation
- B) Synthetic Minority Over-sampling TEchnique
- C) Standard Metric Over-sampling Technique
- D) Systematic Model Optimization Training Engine

**Answer: B**

---

**Q109.** Which of the following is a solution to class imbalance?
- A) Remove minority class samples
- B) Use oversampling (SMOTE) or undersampling techniques
- C) Add more features
- D) Increase regularization

**Answer: B**

---

**Q110.** In a multiclass classification problem with 3 classes, how many binary classifiers does a One-vs-Rest strategy use?
- A) 1
- B) 2
- C) 3
- D) 6

**Answer: C**

---

**Q111.** Which of the following represents the "elbow method" in model selection?
- A) Technique to prune decision trees
- B) Technique to find optimal K in K-Means by plotting inertia vs. K
- C) Method to select regularization parameter
- D) Technique to detect overfitting

**Answer: B**

---

**Q112.** What is feature importance in a supervised model?
- A) The number of features in the dataset
- B) A score that indicates how useful each feature is for making predictions
- C) The correlation between features and each other
- D) The mean value of each feature

**Answer: B**

---

**Q113.** Which supervised learning algorithm is best suited for non-linear decision boundaries?
- A) Linear Regression
- B) Logistic Regression with linear kernel
- C) Random Forest or Kernel SVM
- D) Naive Bayes

**Answer: C**

---

**Q114.** In a confusion matrix for binary classification:
- A) Rows represent predicted classes; columns represent actual classes
- B) Rows represent actual classes; columns represent predicted classes
- C) Both rows and columns represent predicted classes
- D) Both rows and columns represent actual classes

**Answer: B**

---

**Q115.** The Specificity metric is defined as:
- A) TP / (TP + FP)
- B) TN / (TN + FP)
- C) TP / (TP + FN)
- D) (TP + TN) / Total

**Answer: B**

---

**Q116.** Grid Search in Scikit-learn is used for:
- A) Feature selection
- B) Hyperparameter tuning by exhaustively searching parameter combinations
- C) Data preprocessing
- D) Model visualization

**Answer: B**

---

**Q117.** What is a hyperparameter in machine learning?
- A) A parameter learned from data during training
- B) A parameter set before training that controls the learning process
- C) The output of the model
- D) The loss function used in training

**Answer: B**

---

**Q118.** The depth parameter in a Decision Tree controls:
- A) Number of features used
- B) How many levels the tree can have (complexity of splits)
- C) Number of training examples
- D) The learning rate

**Answer: B**

---

**Q119.** Which of the following algorithms uses a "greedy" approach at each split?
- A) SVM
- B) KNN
- C) Decision Tree (ID3/CART)
- D) Naive Bayes

**Answer: C**

---

**Q120.** A regression tree predicts:
- A) A class label
- B) The mean value of the target variable in a leaf node
- C) Probability of each class
- D) The distance between data points

**Answer: B**

---

## 📌 SECTION 4: Unsupervised Learning (Q121–Q160)

**Q121.** Unsupervised learning involves:
- A) Labeled data
- B) Finding patterns or structure in unlabeled data
- C) Predicting a target variable
- D) Minimizing a known loss function

**Answer: B**

---

**Q122.** Which of the following is an unsupervised learning algorithm?
- A) Random Forest
- B) K-Means Clustering
- C) Logistic Regression
- D) SVM

**Answer: B**

---

**Q123.** In K-Means clustering, the value of K represents:
- A) Number of features
- B) Number of clusters to form
- C) Number of iterations
- D) Distance metric used

**Answer: B**

---

**Q124.** The objective of K-Means clustering is to minimize:
- A) The number of clusters
- B) Within-cluster sum of squares (inertia)
- C) The distance between cluster centroids
- D) The number of iterations

**Answer: B**

---

**Q125.** K-Means clustering uses which type of distance by default?
- A) Manhattan distance
- B) Cosine distance
- C) Euclidean distance
- D) Hamming distance

**Answer: C**

---

**Q126.** What is a limitation of K-Means clustering?
- A) It cannot handle numeric data
- B) It requires specifying K in advance and assumes spherical clusters
- C) It is computationally too slow for small datasets
- D) It cannot handle missing values

**Answer: B**

---

**Q127.** DBSCAN stands for:
- A) Dynamic Based Spatial Clustering of Applications with Noise
- B) Density-Based Spatial Clustering of Applications with Noise
- C) Distance-Based Standard Clustering Algorithm Network
- D) Data-Based Spatial Centroid Allocation Network

**Answer: B**

---

**Q128.** DBSCAN requires which two parameters?
- A) K and distance metric
- B) Epsilon (ε) and MinPts
- C) Number of clusters and iterations
- D) Alpha and beta regularization terms

**Answer: B**

---

**Q129.** What type of clusters can DBSCAN detect that K-Means cannot?
- A) Spherical clusters
- B) Arbitrary-shaped clusters and outliers/noise
- C) Only linearly separable clusters
- D) Only high-dimensional clusters

**Answer: B**

---

**Q130.** Hierarchical clustering creates:
- A) A flat partition of data into K clusters
- B) A tree-like structure (dendrogram) showing nested clusters
- C) Probability distributions for each cluster
- D) Equal-sized clusters

**Answer: B**

---

**Q131.** A dendrogram is used to:
- A) Visualize decision boundaries in SVM
- B) Represent the merging/splitting process in hierarchical clustering
- C) Display feature importance in Random Forest
- D) Show learning curves

**Answer: B**

---

**Q132.** Agglomerative hierarchical clustering starts with:
- A) One big cluster and splits it
- B) Each data point as its own cluster and merges them iteratively
- C) K randomly initialized clusters
- D) Data sorted by feature values

**Answer: B**

---

**Q133.** Principal Component Analysis (PCA) is used for:
- A) Supervised classification
- B) Dimensionality reduction while preserving maximum variance
- C) Clustering data
- D) Missing value imputation

**Answer: B**

---

**Q134.** In PCA, the first principal component:
- A) Explains the least variance in the data
- B) Explains the most variance in the data
- C) Is orthogonal to all other principal components (True, and it explains the most)
- D) Both B and C

**Answer: D**

---

**Q135.** The Silhouette Score measures:
- A) Number of clusters in a dataset
- B) How well-separated and cohesive clusters are (ranges from -1 to 1)
- C) Distance between cluster centroids
- D) Variance within clusters

**Answer: B**

---

**Q136.** A silhouette score close to +1 indicates:
- A) Poor clustering
- B) Well-defined, separated clusters
- C) Overlapping clusters
- D) Too many clusters

**Answer: B**

---

**Q137.** Which algorithm is used in anomaly detection?
- A) K-Means
- B) Isolation Forest
- C) Logistic Regression
- D) Linear Regression

**Answer: B**

---

**Q138.** t-SNE is used for:
- A) Classification of high-dimensional data
- B) 2D/3D visualization of high-dimensional data
- C) Regression on complex datasets
- D) Feature selection

**Answer: B**

---

**Q139.** Gaussian Mixture Models (GMM) assume that data is generated from:
- A) A single normal distribution
- B) A mixture of multiple Gaussian distributions
- C) A uniform distribution
- D) A Poisson distribution

**Answer: B**

---

**Q140.** What is the EM (Expectation-Maximization) algorithm used for in unsupervised learning?
- A) Finding optimal hyperparameters
- B) Estimating parameters in probabilistic models like GMM by alternating between E and M steps
- C) Evaluating cluster purity
- D) Reducing dimensionality

**Answer: B**

---

**Q141.** Association rule learning is used to:
- A) Classify data into categories
- B) Discover interesting relationships between variables in large datasets (e.g., market basket analysis)
- C) Reduce the number of features
- D) Predict continuous values

**Answer: B**

---

**Q142.** The Apriori algorithm is used for:
- A) Decision tree building
- B) Mining frequent itemsets and association rules
- C) Clustering data
- D) Neural network training

**Answer: B**

---

**Q143.** In association rules, "support" measures:
- A) The confidence of a rule
- B) The frequency/proportion of transactions containing an itemset
- C) The lift of an itemset
- D) The number of items in a rule

**Answer: B**

---

**Q144.** "Confidence" in association rules is defined as:
- A) Support(A ∪ B) / Support(B)
- B) Support(A ∪ B) / Support(A)
- C) Support(A) × Support(B)
- D) Support(A) + Support(B)

**Answer: B**

---

**Q145.** "Lift" in association rules greater than 1 indicates:
- A) A negative association
- B) A positive association (items appear together more than by chance)
- C) No association
- D) The rule is unreliable

**Answer: B**

---

**Q146.** Which of the following is used to reduce noise in data?
- A) Increasing model complexity
- B) Autoencoders (unsupervised neural networks)
- C) Adding more features
- D) Removing cross-validation

**Answer: B**

---

**Q147.** In K-Means, what happens when two centroids are initialized at the same position?
- A) The algorithm converges immediately
- B) Both centroids compete for the same cluster and may produce poor results (initialization problem)
- C) The algorithm raises an error
- D) The centroids automatically separate

**Answer: B**

---

**Q148.** K-Means++ is an improvement over K-Means in:
- A) It handles non-spherical clusters
- B) It provides better initialization of centroids to speed up convergence
- C) It does not require specifying K
- D) It automatically removes outliers

**Answer: B**

---

**Q149.** Which clustering technique is most affected by outliers?
- A) DBSCAN
- B) Hierarchical Clustering (single linkage)
- C) K-Means
- D) Spectral Clustering

**Answer: C**

---

**Q150.** LDA (Latent Dirichlet Allocation) is used for:
- A) Image segmentation
- B) Topic modeling in text data
- C) Anomaly detection
- D) Regression analysis

**Answer: B**

---

**Q151.** Word2Vec is an unsupervised learning technique that:
- A) Classifies text documents
- B) Learns dense vector representations of words from large text corpora
- C) Performs sentiment analysis
- D) Extracts named entities

**Answer: B**

---

**Q152.** The curse of dimensionality refers to:
- A) Having too few features for effective learning
- B) Problems arising from having too many features, where data becomes sparse in high-dimensional space
- C) Overfitting due to too many training examples
- D) Underfitting due to simple models

**Answer: B**

---

**Q153.** Feature extraction differs from feature selection in that:
- A) Feature selection creates new features; feature extraction selects existing ones
- B) Feature extraction creates new representations (e.g., PCA components); feature selection picks a subset of original features
- C) They are the same process
- D) Feature extraction is only for unsupervised learning

**Answer: B**

---

**Q154.** What is the "inertia" metric in K-Means?
- A) The average silhouette score
- B) The sum of squared distances from each point to its assigned cluster centroid
- C) The number of iterations until convergence
- D) The distance between centroids

**Answer: B**

---

**Q155.** Spectral clustering works by:
- A) Using centroids to partition data
- B) Transforming data using eigenvectors of a similarity matrix and then clustering
- C) Building a tree structure of clusters
- D) Using probability distributions for each cluster

**Answer: B**

---

**Q156.** Which of the following is an application of clustering?
- A) Email spam detection
- B) Customer segmentation in e-commerce
- C) House price prediction
- D) Image classification

**Answer: B**

---

**Q157.** In DBSCAN, a "noise point" is:
- A) A core point with high density
- B) A point that doesn't belong to any cluster (isolated point, treated as outlier)
- C) A border point of a cluster
- D) The centroid of a cluster

**Answer: B**

---

**Q158.** SVD (Singular Value Decomposition) is used in:
- A) Decision tree construction
- B) Dimensionality reduction and recommendation systems
- C) Gradient boosting
- D) Naive Bayes classification

**Answer: B**

---

**Q159.** The Davies-Bouldin Index is a clustering evaluation metric where:
- A) Higher values indicate better clustering
- B) Lower values indicate better clustering (closer to 0 is ideal)
- C) Values range from 0 to 1
- D) It only works with K-Means

**Answer: B**

---

**Q160.** Non-negative Matrix Factorization (NMF) is used for:
- A) Building decision trees
- B) Topic modeling, image feature extraction, and dimensionality reduction with non-negative constraints
- C) Anomaly detection
- D) Classification problems

**Answer: B**

---

## 📌 SECTION 5: Ensemble Methods (Q161–Q200)

**Q161.** Ensemble methods improve model performance by:
- A) Using the simplest model possible
- B) Combining multiple models to produce better predictions than any single model
- C) Training a single model on more data
- D) Removing all features and retraining

**Answer: B**

---

**Q162.** Bagging (Bootstrap Aggregating) works by:
- A) Sequentially training models where each corrects the previous
- B) Training multiple models on random subsets of data (with replacement) and averaging predictions
- C) Stacking models on top of each other
- D) Using a single model on the full dataset multiple times

**Answer: B**

---

**Q163.** Random Forest is an ensemble of:
- A) Logistic regression models
- B) Decision trees trained on random subsets of data and features
- C) Support vector machines
- D) K-Means clusters

**Answer: B**

---

**Q164.** What is the key difference between Bagging and Boosting?
- A) Bagging trains models sequentially; Boosting trains them in parallel
- B) Bagging trains models in parallel; Boosting trains models sequentially with each correcting the previous
- C) Both methods are identical in training procedure
- D) Bagging is only for regression; Boosting is only for classification

**Answer: B**

---

**Q165.** AdaBoost (Adaptive Boosting) works by:
- A) Assigning equal weight to all samples
- B) Assigning higher weights to misclassified samples in each iteration
- C) Training all models simultaneously
- D) Using only the best-performing base model

**Answer: B**

---

**Q166.** Gradient Boosting builds each new tree by fitting residuals of:
- A) The first model
- B) The ensemble of all previous models
- C) The last model only
- D) A random subset of trees

**Answer: B**

---

**Q167.** XGBoost stands for:
- A) Extreme Generalized Boosting
- B) eXtreme Gradient Boosting
- C) Extended Gradient Boosting
- D) Extra Group Boosting

**Answer: B**

---

**Q168.** Which of the following is an advantage of XGBoost over standard Gradient Boosting?
- A) It is less accurate
- B) It includes regularization (L1/L2) and is computationally faster with parallel processing
- C) It cannot handle missing values
- D) It requires more hyperparameter tuning

**Answer: B**

---

**Q169.** LightGBM differs from XGBoost by using:
- A) Larger learning rates
- B) Leaf-wise tree growth (vs. level-wise in XGBoost), which can be faster and more accurate
- C) Only regression trees
- D) No regularization

**Answer: B**

---

**Q170.** CatBoost is designed to handle:
- A) Only numerical features
- B) Categorical features natively without extensive preprocessing
- C) Only time-series data
- D) High-dimensional sparse data only

**Answer: B**

---

**Q171.** Stacking (Stacked Generalization) involves:
- A) Training base models sequentially on residuals
- B) Training base models on the full dataset and using a meta-model to combine their predictions
- C) Using bootstrap sampling on a single model
- D) Averaging predictions of identical models trained on different data

**Answer: B**

---

**Q172.** In Stacking, the "meta-learner" is:
- A) The strongest base model
- B) A model trained on the predictions of base models to make the final prediction
- C) The average of all base model outputs
- D) The model with the highest cross-validation score

**Answer: B**

---

**Q173.** Voting classifier combines predictions by:
- A) Using gradient descent to weight models
- B) Aggregating predictions using majority vote (hard) or average probability (soft)
- C) Training a new model on combined outputs
- D) Selecting the single best model

**Answer: B**

---

**Q174.** Soft voting in ensemble methods uses:
- A) Majority class label from each model
- B) Averaged class probabilities across models for final prediction
- C) The model with the highest confidence only
- D) Random selection among model predictions

**Answer: B**

---

**Q175.** Which ensemble method is most likely to reduce variance?
- A) Boosting
- B) Bagging (e.g., Random Forest)
- C) Stacking with identical base models
- D) Single decision tree

**Answer: B**

---

**Q176.** Which ensemble method is most likely to reduce bias?
- A) Bagging
- B) Boosting
- C) Voting with weak models
- D) Feature selection

**Answer: B**

---

**Q177.** In Random Forest, the "max_features" parameter controls:
- A) Maximum tree depth
- B) Number of features randomly selected at each split
- C) Number of estimators (trees)
- D) Minimum samples per leaf

**Answer: B**

---

**Q178.** Out-of-Bag (OOB) error in Random Forest is:
- A) Error on the test set
- B) Error computed on samples not used in training each individual tree (built-in validation)
- C) Error on training data
- D) Cross-validation error

**Answer: B**

---

**Q179.** Which parameter in Gradient Boosting controls the contribution of each tree?
- A) n_estimators
- B) learning_rate (shrinkage)
- C) max_depth
- D) min_samples_split

**Answer: B**

---

**Q180.** The "n_estimators" parameter in Random Forest/Boosting represents:
- A) Maximum depth of each tree
- B) Number of trees in the ensemble
- C) Minimum samples required to split a node
- D) Number of features to consider at each split

**Answer: B**

---

**Q181.** Which boosting algorithm uses Newton's method (second-order gradient) for optimization?
- A) AdaBoost
- B) XGBoost
- C) Gradient Boosting (standard)
- D) LightGBM (GBDT only)

**Answer: B**

---

**Q182.** Feature importance in Random Forest is calculated based on:
- A) The correlation of each feature with the target
- B) The average reduction in impurity (Gini/entropy) from splits using that feature across all trees
- C) The number of times a feature appears in the dataset
- D) The p-value of each feature

**Answer: B**

---

**Q183.** Which of the following is a disadvantage of Boosting?
- A) High bias
- B) Sensitivity to outliers and noisy data; also computationally sequential
- C) High variance in all cases
- D) It cannot handle categorical features

**Answer: B**

---

**Q184.** What is the default number of trees in Scikit-learn's Random Forest?
- A) 10
- B) 100
- C) 500
- D) 50

**Answer: B**

---

**Q185.** Blending in ensemble methods is similar to stacking but differs in that:
- A) Blending uses more base models
- B) Blending uses a held-out validation set rather than cross-validation for the meta-model
- C) Blending is only for regression
- D) Blending doesn't use a meta-model

**Answer: B**

---

**Q186.** Which of the following is NOT an ensemble method?
- A) Random Forest
- B) AdaBoost
- C) K-Nearest Neighbors
- D) Gradient Boosting

**Answer: C**

---

**Q187.** In Gradient Boosting, what is the role of the learning rate?
- A) Controls the number of estimators
- B) Scales the contribution of each tree to prevent overfitting
- C) Controls the maximum depth of trees
- D) Determines the number of features used

**Answer: B**

---

**Q188.** Which ensemble technique builds trees on subsets of features AND subsets of data?
- A) AdaBoost
- B) Gradient Boosting
- C) Random Forest
- D) Stacking

**Answer: C**

---

**Q189.** Extra Trees (Extremely Randomized Trees) differ from Random Forest in:
- A) They use bagging; Random Forest does not
- B) They select split thresholds randomly rather than searching for the best split
- C) They only use one tree
- D) They use boosting instead of bagging

**Answer: B**

---

**Q190.** Which boosting algorithm is often used for ranking problems (e.g., search engines)?
- A) AdaBoost
- B) LambdaMART (a variant of Gradient Boosting)
- C) Random Forest
- D) Bagging

**Answer: B**

---

**Q191.** What is the key advantage of ensemble methods over single models?
- A) They always train faster
- B) They generally achieve better generalization by reducing overfitting (variance) or underfitting (bias)
- C) They require less data
- D) They are easier to interpret

**Answer: B**

---

**Q192.** Subspace sampling in Random Forest means:
- A) Sampling from time-based subspaces
- B) Randomly selecting a subset of features at each node split
- C) Sampling from different regions of the input space
- D) Using different data transformations for each tree

**Answer: B**

---

**Q193.** Which ensemble method is most interpretable?
- A) Gradient Boosting
- B) Random Forest (using feature importance)
- C) Deep stacking
- D) XGBoost with many trees

**Answer: B**

---

**Q194.** When using Boosting with a very high number of estimators and large learning rate, the model is likely to:
- A) Underfit the training data
- B) Overfit the training data
- C) Generalize well on test data
- D) Have high bias

**Answer: B**

---

**Q195.** Which of the following is a tree-based ensemble model that uses both bagging and random feature selection?
- A) AdaBoost
- B) Gradient Boosting
- C) Random Forest
- D) Logistic Regression Ensemble

**Answer: C**

---

**Q196.** HistGradientBoosting in Scikit-learn is optimized for:
- A) Small datasets
- B) Large datasets by binning continuous features into histograms
- C) Only categorical data
- D) Text classification

**Answer: B**

---

**Q197.** The subsample parameter in Gradient Boosting controls:
- A) The number of trees
- B) The fraction of training samples used to fit each tree (stochastic gradient boosting)
- C) The maximum depth
- D) The minimum samples per leaf

**Answer: B**

---

**Q198.** Which ensemble method is best for tabular data competitions (e.g., Kaggle)?
- A) Single logistic regression
- B) XGBoost / LightGBM / CatBoost (gradient boosting variants)
- C) K-Nearest Neighbors
- D) Linear SVM

**Answer: B**

---

**Q199.** In Random Forest, what is the effect of a very large number of trees?
- A) Overfitting always increases
- B) Variance decreases (diminishing returns), but computational cost increases
- C) Model accuracy decreases
- D) Bias increases significantly

**Answer: B**

---

**Q200.** Reducing max_depth in Gradient Boosting tends to:
- A) Increase overfitting
- B) Reduce overfitting by creating weaker base learners
- C) Increase bias significantly
- D) Have no effect on the model

**Answer: B**

---

## 📌 SECTION 6: Reinforcement Learning (Q201–Q230)

**Q201.** Reinforcement Learning (RL) involves an agent learning by:
- A) Using labeled training examples
- B) Interacting with an environment and receiving rewards/penalties based on actions
- C) Clustering unlabeled data
- D) Finding patterns in historical data without feedback

**Answer: B**

---

**Q202.** In RL, the "reward" is:
- A) A penalty always
- B) A scalar feedback signal indicating how good or bad an action was
- C) The number of steps taken
- D) The final state reached

**Answer: B**

---

**Q203.** In RL terminology, a "policy" is:
- A) The environment's rules
- B) A strategy that maps states to actions
- C) The reward function
- D) The set of all possible states

**Answer: B**

---

**Q204.** The goal of an RL agent is to:
- A) Minimize the number of steps taken
- B) Maximize the cumulative (long-term) reward
- C) Reach a predefined terminal state
- D) Minimize immediate reward

**Answer: B**

---

**Q205.** The "discount factor" (γ) in RL controls:
- A) The exploration rate
- B) How much future rewards are valued compared to immediate rewards
- C) The learning rate of the agent
- D) The number of episodes

**Answer: B**

---

**Q206.** Q-Learning is:
- A) A supervised learning algorithm
- B) A model-free RL algorithm that learns the value of actions in each state
- C) A clustering technique
- D) A regression method

**Answer: B**

---

**Q207.** The Q-value in Q-Learning represents:
- A) The quality of the environment
- B) The expected cumulative reward for taking an action in a given state and following the optimal policy thereafter
- C) The immediate reward for an action
- D) The probability of reaching a terminal state

**Answer: B**

---

**Q208.** The Bellman equation is used in RL to:
- A) Initialize the Q-table
- B) Provide a recursive formula for computing the value function
- C) Define the reward structure
- D) Determine the policy gradient

**Answer: B**

---

**Q209.** The exploration-exploitation tradeoff in RL refers to:
- A) Balancing training speed and accuracy
- B) The dilemma between trying new actions (exploration) vs. taking known good actions (exploitation)
- C) Balancing reward and penalty
- D) Choosing between online and offline learning

**Answer: B**

---

**Q210.** The ε-greedy strategy in RL:
- A) Always selects the action with the highest Q-value
- B) Selects a random action with probability ε; otherwise selects the best known action
- C) Selects actions based on their probability distribution
- D) Explores all actions equally

**Answer: B**

---

**Q211.** Deep Q-Network (DQN) differs from standard Q-Learning by:
- A) Using less memory
- B) Using a neural network to approximate the Q-function instead of a Q-table
- C) Being a model-based approach
- D) Not requiring an environment

**Answer: B**

---

**Q212.** SARSA (State-Action-Reward-State-Action) is:
- A) An off-policy RL algorithm
- B) An on-policy RL algorithm that updates Q-values based on the actual action taken
- C) A planning algorithm
- D) A supervised learning method

**Answer: B**

---

**Q213.** The difference between Q-Learning and SARSA is:
- A) Q-Learning is on-policy; SARSA is off-policy
- B) Q-Learning is off-policy (uses max future Q); SARSA is on-policy (uses actual next action's Q)
- C) Both are off-policy
- D) Both are on-policy

**Answer: B**

---

**Q214.** Policy Gradient methods in RL optimize:
- A) The value function directly
- B) The policy directly by computing gradients of expected reward with respect to policy parameters
- C) The Q-table
- D) The reward function

**Answer: B**

---

**Q215.** Actor-Critic methods in RL combine:
- A) Q-Learning and SARSA
- B) Policy gradient (actor) and value function estimation (critic)
- C) Supervised and unsupervised learning
- D) Model-based and model-free planning

**Answer: B**

---

**Q216.** Markov Decision Process (MDP) is characterized by:
- A) Non-stationary states
- B) A set of states, actions, transition probabilities, and rewards satisfying the Markov property
- C) Continuous action spaces only
- D) Deterministic transitions

**Answer: B**

---

**Q217.** The Markov property states that:
- A) Future states depend on all past states
- B) The future state depends only on the current state and action, not on the history of prior states
- C) Actions are independent of states
- D) Rewards are always positive

**Answer: B**

---

**Q218.** Model-based RL differs from model-free RL in that:
- A) It uses a neural network
- B) It builds an internal model of the environment's dynamics to plan
- C) It requires labeled data
- D) It doesn't use a reward function

**Answer: B**

---

**Q219.** Which famous RL algorithm mastered the game of Go?
- A) DQN
- B) AlphaGo / AlphaZero (using Monte Carlo Tree Search + RL)
- C) SARSA
- D) Q-Learning

**Answer: B**

---

**Q220.** The term "episode" in RL refers to:
- A) One update of the Q-table
- B) A complete sequence of states, actions, and rewards from start to a terminal state
- C) A single state transition
- D) One training epoch

**Answer: B**

---

**Q221.** Proximal Policy Optimization (PPO) is a popular RL algorithm because:
- A) It uses a Q-table
- B) It is stable and sample-efficient, preventing large policy updates using a clipping mechanism
- C) It works only for discrete action spaces
- D) It doesn't require a reward signal

**Answer: B**

---

**Q222.** Reward shaping in RL refers to:
- A) Changing the neural network architecture
- B) Modifying or augmenting the reward function to guide learning more effectively
- C) Changing the exploration strategy
- D) Normalizing state inputs

**Answer: B**

---

**Q223.** Multi-armed bandit problem in RL is a simplified case where:
- A) The environment has many states
- B) There is only one state, and the agent must choose among multiple actions to maximize reward
- C) The agent uses model-based planning
- D) There is no reward signal

**Answer: B**

---

**Q224.** Temporal Difference (TD) learning combines:
- A) Supervised and unsupervised learning
- B) Monte Carlo methods and dynamic programming, updating value estimates after each step
- C) Q-Learning and Policy Gradient
- D) Bagging and boosting

**Answer: B**

---

**Q225.** Inverse Reinforcement Learning (IRL) is used to:
- A) Maximize reward in reverse order
- B) Infer the reward function from observed expert behavior (imitation learning setup)
- C) Train agents without any reward
- D) Reverse the effects of an agent's actions

**Answer: B**

---

**Q226.** In RL, "environment model" refers to:
- A) The neural network used for prediction
- B) A representation of how the environment responds to actions (transition and reward dynamics)
- C) The Q-table
- D) The set of all possible rewards

**Answer: B**

---

**Q227.** Experience replay in DQN involves:
- A) Replaying old episodes from the beginning
- B) Storing past experiences in a buffer and sampling randomly to break correlations in training data
- C) Training on the most recent experience only
- D) Using a model to simulate experiences

**Answer: B**

---

**Q228.** Target network in DQN is used to:
- A) Increase the learning rate
- B) Stabilize training by providing fixed Q-value targets updated less frequently
- C) Explore new states
- D) Compute the policy gradient

**Answer: B**

---

**Q229.** Which of the following is a real-world application of Reinforcement Learning?
- A) Email classification
- B) Training robots to walk, autonomous driving, and game-playing AI
- C) Customer churn prediction
- D) Fraud detection

**Answer: B**

---

**Q230.** In RL, the value function V(s) represents:
- A) The immediate reward in state s
- B) The expected cumulative reward starting from state s, following the current policy
- C) The probability of reaching a terminal state from s
- D) The action taken in state s

**Answer: B**

---

## 📌 SECTION 7: Deep Learning & Neural Networks (Q231–Q265)

**Q231.** A neural network is inspired by:
- A) The structure of a computer processor
- B) The biological structure of the human brain (neurons and synapses)
- C) The decision tree algorithm
- D) The structure of a relational database

**Answer: B**

---

**Q232.** The activation function in a neural network:
- A) Initializes weights
- B) Introduces non-linearity, allowing the network to learn complex patterns
- C) Computes the loss
- D) Normalizes the input data

**Answer: B**

---

**Q233.** ReLU (Rectified Linear Unit) is defined as:
- A) f(x) = 1/(1+e⁻ˣ)
- B) f(x) = max(0, x)
- C) f(x) = (eˣ - e⁻ˣ)/(eˣ + e⁻ˣ)
- D) f(x) = e^x / Σe^x

**Answer: B**

---

**Q234.** The "dying ReLU" problem occurs when:
- A) Gradients become too large
- B) Neurons output 0 for all inputs and stop updating (stuck at 0 gradient)
- C) The network has too many layers
- D) The learning rate is too high

**Answer: B**

---

**Q235.** Backpropagation in neural networks is used to:
- A) Forward pass information through the network
- B) Calculate gradients of the loss with respect to weights using the chain rule
- C) Initialize weights randomly
- D) Normalize the output layer

**Answer: B**

---

**Q236.** The vanishing gradient problem occurs when:
- A) Gradients become too large during backpropagation
- B) Gradients become very small in deep networks, causing early layers to learn very slowly
- C) The learning rate is too high
- D) Too many neurons are used in the output layer

**Answer: B**

---

**Q237.** Batch normalization is used to:
- A) Increase the learning rate
- B) Normalize activations of each layer to stabilize and accelerate training
- C) Reduce the number of parameters
- D) Add noise to prevent overfitting

**Answer: B**

---

**Q238.** Dropout regularization in neural networks works by:
- A) Penalizing large weights
- B) Randomly setting a fraction of neurons to zero during training to prevent co-adaptation
- C) Normalizing layer outputs
- D) Reducing the number of epochs

**Answer: B**

---

**Q239.** A Convolutional Neural Network (CNN) is primarily used for:
- A) Tabular data classification
- B) Image recognition and computer vision tasks
- C) Natural language processing only
- D) Time-series forecasting only

**Answer: B**

---

**Q240.** In a CNN, the purpose of pooling layers is to:
- A) Increase the spatial dimensions of feature maps
- B) Reduce spatial dimensions, decrease computation, and provide some translation invariance
- C) Add non-linearity to the network
- D) Normalize pixel values

**Answer: B**

---

**Q241.** Recurrent Neural Networks (RNNs) are designed for:
- A) Image classification
- B) Sequential data (text, time-series) where order matters
- C) Clustering unlabeled data
- D) Static tabular data

**Answer: B**

---

**Q242.** LSTM (Long Short-Term Memory) solves which problem in standard RNNs?
- A) High computational cost
- B) Vanishing gradient problem, enabling learning of long-term dependencies
- C) Large number of parameters
- D) Lack of non-linearity

**Answer: B**

---

**Q243.** Transfer learning involves:
- A) Transferring data from one dataset to another
- B) Using a model pre-trained on a large dataset and fine-tuning it for a specific task
- C) Moving a model from one machine to another
- D) Converting a classification model to a regression model

**Answer: B**

---

**Q244.** Which optimizer uses adaptive learning rates for each parameter?
- A) SGD (Stochastic Gradient Descent)
- B) Adam (Adaptive Moment Estimation)
- C) Momentum
- D) Mini-batch GD

**Answer: B**

---

**Q245.** The softmax function is used in the output layer of a neural network for:
- A) Binary classification
- B) Multi-class classification (outputs probability distribution over classes)
- C) Regression
- D) Feature extraction

**Answer: B**

---

**Q246.** Generative Adversarial Networks (GANs) consist of:
- A) Encoder and Decoder
- B) Generator and Discriminator trained adversarially
- C) Policy and Value networks
- D) Convolutional and pooling layers

**Answer: B**

---

**Q247.** Autoencoders are used for:
- A) Classification
- B) Learning compressed representations of data (dimensionality reduction, anomaly detection)
- C) Regression
- D) Reinforcement learning

**Answer: B**

---

**Q248.** The number of parameters in a fully connected layer with 128 inputs and 64 neurons is:
- A) 128 × 64 = 8,192
- B) 128 × 64 + 64 (bias) = 8,256
- C) 128 + 64 = 192
- D) 64 × 64 = 4,096

**Answer: B**

---

**Q249.** Transformer architecture introduced in "Attention is All You Need" relies on:
- A) Convolutional layers
- B) Self-attention mechanism to model dependencies without recurrence
- C) LSTM cells
- D) Pooling operations

**Answer: B**

---

**Q250.** BERT (Bidirectional Encoder Representations from Transformers) is used for:
- A) Image generation
- B) Natural language understanding tasks (question answering, text classification)
- C) Reinforcement learning in robotics
- D) Time-series forecasting

**Answer: B**

---

**Q251.** Which of the following is NOT a deep learning framework?
- A) TensorFlow
- B) PyTorch
- C) Keras
- D) Scikit-learn

**Answer: D**

---

**Q252.** The epoch in neural network training refers to:
- A) A single weight update
- B) One complete pass through the entire training dataset
- C) The time taken to train
- D) A batch of data

**Answer: B**

---

**Q253.** Mini-batch gradient descent uses:
- A) The entire dataset for each update
- B) A small subset (batch) of data for each weight update
- C) Only one sample per update
- D) A random fraction of features per update

**Answer: B**

---

**Q254.** What does the "kernel" in a CNN represent?
- A) The activation function
- B) A small matrix of learnable weights that slides over the input to detect features
- C) The pooling operation
- D) The bias vector

**Answer: B**

---

**Q255.** In a neural network, weight initialization matters because:
- A) It determines the final accuracy
- B) Poor initialization can cause vanishing/exploding gradients, slowing or preventing convergence
- C) Weights must always start at 0
- D) It determines the number of epochs needed

**Answer: B**

---

**Q256.** Hyperband and Bayesian optimization are techniques for:
- A) Data preprocessing
- B) Efficient hyperparameter tuning in deep learning
- C) Model deployment
- D) Feature engineering

**Answer: B**

---

**Q257.** Attention mechanism in deep learning enables:
- A) Faster computation
- B) Models to focus on relevant parts of the input when making predictions
- C) Random feature selection
- D) Automatic data augmentation

**Answer: B**

---

**Q258.** ResNet (Residual Networks) solved the deep network training problem by introducing:
- A) Dropout layers
- B) Skip/residual connections that allow gradients to flow more easily through deep networks
- C) Larger learning rates
- D) Fewer layers

**Answer: B**

---

**Q259.** Data augmentation in deep learning refers to:
- A) Adding more features to the dataset
- B) Artificially expanding the training dataset through transformations (rotation, flipping, etc.)
- C) Removing noisy data
- D) Scaling input features

**Answer: B**

---

**Q260.** The learning rate schedule in deep learning:
- A) Keeps the learning rate constant throughout training
- B) Adjusts the learning rate during training (e.g., reducing it over time) to improve convergence
- C) Determines the batch size
- D) Controls dropout probability

**Answer: B**

---

**Q261.** Early stopping in neural network training:
- A) Stops training after a fixed number of epochs
- B) Monitors validation loss and stops training when it stops improving to prevent overfitting
- C) Stops training when training accuracy reaches 100%
- D) Resets weights after each epoch

**Answer: B**

---

**Q262.** In NLP, tokenization refers to:
- A) Encrypting text data
- B) Breaking text into individual words, subwords, or characters for model input
- C) Removing punctuation
- D) Converting text to lowercase

**Answer: B**

---

**Q263.** One-hot encoding in NLP creates:
- A) Dense vector representations
- B) Sparse binary vectors where only the index of the word is 1, rest are 0
- C) Word embeddings
- D) TF-IDF scores

**Answer: B**

---

**Q264.** TF-IDF stands for:
- A) Term Frequency — Inverse Data Fraction
- B) Term Frequency — Inverse Document Frequency
- C) Text Features — Index Document Format
- D) Token Frequency — Inverse Data Flow

**Answer: B**

---

**Q265.** Which of the following is a pre-trained language model?
- A) K-Means
- B) GPT (Generative Pre-trained Transformer)
- C) Random Forest
- D) XGBoost

**Answer: B**

---

## 📌 SECTION 8: Model Building & Evaluation (Q266–Q295)

**Q266.** The first step in building a machine learning model is:
- A) Training the model
- B) Defining the problem, collecting, and understanding the data
- C) Tuning hyperparameters
- D) Deploying the model

**Answer: B**

---

**Q267.** Exploratory Data Analysis (EDA) is performed to:
- A) Deploy the model to production
- B) Understand data distributions, relationships, and detect anomalies before modeling
- C) Train the final model
- D) Generate synthetic data

**Answer: B**

---

**Q268.** Which of the following is a typical step in the ML pipeline?
- A) Data collection → EDA → Preprocessing → Model Training → Evaluation → Deployment
- B) Model Training → Data Collection → Evaluation → Preprocessing
- C) Deployment → Training → Data Collection
- D) Evaluation → Preprocessing → EDA

**Answer: A**

---

**Q269.** Model selection refers to:
- A) Choosing training data
- B) Choosing the best algorithm and configuration based on evaluation metrics
- C) Selecting the number of features
- D) Choosing the test set size

**Answer: B**

---

**Q270.** Which metric should be used for highly imbalanced classification datasets?
- A) Accuracy
- B) F1-Score or AUC-ROC
- C) R-squared
- D) RMSE

**Answer: B**

---

**Q271.** The learning curve plots:
- A) Feature importance vs. number of features
- B) Training and validation performance vs. training set size or epochs
- C) Loss vs. regularization strength
- D) Precision vs. recall

**Answer: B**

---

**Q272.** If training accuracy is high but validation accuracy is low, the model is:
- A) Underfitting
- B) Overfitting
- C) Well-generalized
- D) Undertrained

**Answer: B**

---

**Q273.** If both training and validation accuracy are low, the model is:
- A) Overfitting
- B) Underfitting
- C) Well-generalized
- D) Correctly regularized

**Answer: B**

---

**Q274.** RMSE (Root Mean Squared Error) penalizes:
- A) Small errors more heavily
- B) Large errors more heavily (due to squaring)
- C) All errors equally
- D) Only negative errors

**Answer: B**

---

**Q275.** MAE (Mean Absolute Error) is preferred over MSE when:
- A) The data has many outliers and you want to reduce their influence
- B) You want to emphasize large errors
- C) The distribution is perfectly normal
- D) The target is a categorical variable

**Answer: A**

---

**Q276.** A model's generalization ability refers to:
- A) Its training accuracy
- B) Its performance on unseen/new data
- C) Its computational speed
- D) Its interpretability

**Answer: B**

---

**Q277.** Model deployment involves:
- A) Training the model on new data
- B) Making the trained model available for use in a production environment to serve predictions
- C) Evaluating the model's performance
- D) Preprocessing raw data

**Answer: B**

---

**Q278.** A/B testing in ML deployment is used to:
- A) Debug model errors
- B) Compare two model versions on live traffic to determine which performs better
- C) Retrain the model
- D) Tune hyperparameters

**Answer: B**

---

**Q279.** Which of the following prevents data leakage in model building?
- A) Using all available data for training
- B) Ensuring preprocessing (scaling, encoding) is fit only on training data and then applied to test data
- C) Using cross-validation with all features
- D) Including future information in features

**Answer: B**

---

**Q280.** MLflow is a tool used for:
- A) Data visualization
- B) Machine learning experiment tracking, model versioning, and deployment
- C) Feature engineering
- D) Data collection

**Answer: B**

---

**Q281.** Calibration in classification models refers to:
- A) Adjusting the model's decision threshold
- B) Ensuring that predicted probabilities reflect the true likelihood of an event
- C) Reducing the number of classes
- D) Optimizing the learning rate

**Answer: B**

---

**Q282.** Which of the following is a technique to explain black-box models?
- A) PCA
- B) SHAP (SHapley Additive exPlanations) and LIME
- C) GridSearchCV
- D) K-Means

**Answer: B**

---

**Q283.** Model monitoring after deployment involves:
- A) Continuing to train the model on old data
- B) Tracking model performance over time to detect drift, degradation, or failures
- C) Removing the model from production
- D) Adding new features retroactively

**Answer: B**

---

**Q284.** Concept drift refers to:
- A) A bug in the model code
- B) Changes in the statistical relationship between input features and the target variable over time
- C) Overfitting in production
- D) An increase in missing values

**Answer: B**

---

**Q285.** Holdout validation involves:
- A) Training on the entire dataset
- B) Reserving a portion of data as a test set, never used during training or validation
- C) Using cross-validation only
- D) Repeatedly sampling from the training set

**Answer: B**

---

**Q286.** AutoML refers to:
- A) Manually engineering features
- B) Automated machine learning pipelines that automate data preprocessing, model selection, and hyperparameter tuning
- C) Auto-labeling unlabeled data
- D) Automatic data collection

**Answer: B**

---

**Q287.** Feature engineering is the process of:
- A) Automatically selecting the best algorithm
- B) Creating new features or transforming existing ones to improve model performance
- C) Removing all features
- D) Normalizing target variables

**Answer: B**

---

**Q288.** A validation set differs from a test set in that:
- A) Validation set is used for final model evaluation; test set is used for tuning
- B) Validation set is used for model selection and tuning; test set is used for final unbiased evaluation
- C) They are the same thing
- D) Validation set is larger than the test set

**Answer: B**

---

**Q289.** Which of the following is a sign of a well-built model?
- A) 100% training accuracy
- B) Training accuracy ≈ Validation accuracy, both at acceptable levels
- C) Very low training loss and very high test loss
- D) Zero residuals on training data

**Answer: B**

---

**Q290.** Feature scaling is necessary for which algorithm?
- A) Decision Tree
- B) K-Nearest Neighbors
- C) Random Forest
- D) Naive Bayes

**Answer: B**

---

**Q291.** One-hot encoding should be used instead of label encoding for:
- A) Ordinal categorical variables
- B) Nominal categorical variables with no inherent order
- C) Continuous numerical variables
- D) Binary features

**Answer: B**

---

**Q292.** Missing value imputation using the median is preferred over mean when:
- A) Data is normally distributed
- B) Data contains outliers (median is more robust)
- C) Data is categorical
- D) There are no missing values

**Answer: B**

---

**Q293.** Which visualization is most useful for understanding feature correlations?
- A) Bar chart
- B) Heatmap of the correlation matrix
- C) Line chart
- D) Pie chart

**Answer: B**

---

**Q294.** The purpose of a learning rate scheduler is to:
- A) Fix the learning rate at a high value
- B) Gradually reduce the learning rate during training to allow finer convergence
- C) Increase the batch size
- D) Add noise to the learning rate

**Answer: B**

---

**Q295.** Precision-Recall curve is more informative than ROC curve when:
- A) Data is perfectly balanced
- B) There is a significant class imbalance in the dataset
- C) The model is a regression model
- D) The model is perfectly calibrated

**Answer: B**

---

## 📌 SECTION 9: AI Concepts & Applications (Q296–Q320)

**Q296.** Artificial Intelligence (AI) refers to:
- A) Only robotics
- B) The simulation of human intelligence in machines to perform tasks like reasoning, learning, and problem-solving
- C) Only machine learning algorithms
- D) Programming computers to follow strict rules only

**Answer: B**

---

**Q297.** Machine Learning is a subset of AI that:
- A) Programs machines with explicit rules
- B) Enables machines to learn from data without being explicitly programmed
- C) Only works with image data
- D) Requires human intervention for every decision

**Answer: B**

---

**Q298.** Deep Learning is a subset of Machine Learning that uses:
- A) Traditional statistical models
- B) Neural networks with many layers (deep architectures)
- C) Rule-based systems
- D) Decision trees only

**Answer: B**

---

**Q299.** Natural Language Processing (NLP) is used for:
- A) Image recognition
- B) Enabling machines to understand, interpret, and generate human language
- C) Training robots to walk
- D) Financial forecasting only

**Answer: B**

---

**Q300.** Computer Vision is a field of AI that:
- A) Processes audio signals
- B) Enables machines to interpret and understand visual information from images/videos
- C) Processes only tabular data
- D) Deals with text generation

**Answer: B**

---

**Q301.** Expert Systems in AI use:
- A) Neural networks
- B) A knowledge base and inference engine to mimic human expert decision-making
- C) Clustering algorithms
- D) Genetic algorithms

**Answer: B**

---

**Q302.** Turing Test is designed to assess:
- A) Processing speed of computers
- B) A machine's ability to exhibit intelligent behavior indistinguishable from a human
- C) Computer memory capacity
- D) Algorithm efficiency

**Answer: B**

---

**Q303.** Recommendation systems use which approach to suggest items based on user behavior similarity?
- A) Content-based filtering only
- B) Collaborative filtering
- C) Random recommendation
- D) Rule-based filtering

**Answer: B**

---

**Q304.** Sentiment analysis in NLP determines:
- A) The grammatical structure of text
- B) The emotional tone (positive, negative, neutral) expressed in text
- C) The topic of a document
- D) Named entities in text

**Answer: B**

---

**Q305.** Explainable AI (XAI) aims to:
- A) Make AI models more complex
- B) Make AI model decisions transparent and understandable to humans
- C) Speed up AI training
- D) Remove bias from data

**Answer: B**

---

**Q306.** Bias in AI models can arise from:
- A) Using too much data
- B) Biased training data, flawed algorithm design, or unrepresentative sampling
- C) Using ensemble methods
- D) Over-regularization

**Answer: B**

---

**Q307.** Federated Learning is an approach where:
- A) All data is centralized on one server for training
- B) Models are trained locally on decentralized devices and only model updates (not data) are shared
- C) Multiple models are combined via stacking
- D) Training is performed in the cloud with shared data

**Answer: B**

---

**Q308.** Edge AI refers to:
- A) AI running on cloud servers
- B) Running AI inference directly on edge devices (smartphones, IoT devices) to reduce latency
- C) AI for edge case detection only
- D) AI systems at the boundary of training and testing

**Answer: B**

---

**Q309.** Data privacy in AI is concerned with:
- A) Improving model accuracy
- B) Protecting sensitive personal information from being exposed, misused, or violated in AI systems
- C) Reducing computational cost
- D) Speeding up data collection

**Answer: B**

---

**Q310.** Which of the following is a real-world application of AI?
- A) Sorting files in a folder
- B) Medical diagnosis assistance, fraud detection, self-driving cars, and voice assistants
- C) Sending emails
- D) Basic arithmetic calculations

**Answer: B**

---

**Q311.** A/B testing in AI product development is used to:
- A) Train two models simultaneously
- B) Compare two versions of an AI feature/model with real users to determine which performs better
- C) Debug AI models
- D) Evaluate model bias

**Answer: B**

---

**Q312.** The difference between AI and Data Science is:
- A) They are identical fields
- B) Data Science focuses on extracting insights from data; AI focuses on building intelligent systems that can reason and act
- C) AI requires more data
- D) Data Science only uses statistics; AI only uses programming

**Answer: B**

---

**Q313.** Which Python library is specifically designed for deep learning?
- A) Pandas
- B) TensorFlow / PyTorch
- C) Scikit-learn
- D) Statsmodels

**Answer: B**

---

**Q314.** Object detection in computer vision refers to:
- A) Classifying an entire image into one category
- B) Identifying and locating multiple objects within an image using bounding boxes
- C) Generating new images
- D) Segmenting image pixels by color

**Answer: B**

---

**Q315.** What is the primary purpose of an AI Ethics framework?
- A) To make AI systems faster
- B) To ensure AI is developed and used responsibly, fairly, and without causing harm
- C) To reduce the cost of AI development
- D) To improve AI accuracy

**Answer: B**

---

**Q316.** Zero-shot learning in AI refers to:
- A) Training on zero data
- B) A model's ability to recognize or classify objects it has never seen during training
- C) Learning with zero labeled examples using traditional ML
- D) Running inference without any computation

**Answer: B**

---

**Q317.** Large Language Models (LLMs) are trained on:
- A) Small, domain-specific datasets
- B) Massive text corpora from the internet using self-supervised learning
- C) Labeled image datasets
- D) Structured tabular data only

**Answer: B**

---

**Q318.** Which of the following is an application of GANs?
- A) Predicting house prices
- B) Generating realistic synthetic images, deepfakes, and data augmentation
- C) Spam detection
- D) Sentiment analysis

**Answer: B**

---

**Q319.** The term "hallucination" in LLMs refers to:
- A) High model accuracy
- B) The model generating plausible-sounding but factually incorrect or fabricated information
- C) Slow inference speed
- D) The model refusing to answer

**Answer: B**

---

**Q320.** Prompt engineering refers to:
- A) Engineering the hardware for AI
- B) Designing effective input prompts to guide LLMs toward desired outputs
- C) Optimizing model weights
- D) Training new AI models from scratch

**Answer: B**

---

## 📌 SECTION 10: Real-World Scenario Questions (Q321–Q355)

**Q321 — Scenario.** A hospital wants to predict whether a patient has diabetes based on clinical features (glucose, BMI, age, blood pressure). Accuracy is important but missing a diabetes case (false negative) is far worse than a false alarm. Which metric should the team prioritize?

- A) Accuracy
- B) Recall (Sensitivity)
- C) Precision
- D) Specificity

**Answer: B**
*Rationale: False negatives (missing actual diabetic patients) are dangerous; recall minimizes FN.*

---

**Q322 — Scenario.** An e-commerce company wants to group customers into segments based on purchasing behavior to personalize marketing campaigns. No labels are available. Which technique is most appropriate?

- A) Logistic Regression
- B) K-Means Clustering
- C) Random Forest Classifier
- D) Linear Regression

**Answer: B**

---

**Q323 — Scenario.** A data scientist builds a fraud detection model. The dataset has 99% legitimate transactions and 1% fraudulent. The model achieves 99% accuracy by predicting all transactions as legitimate. This is an example of:

- A) Good model performance
- B) A misleading accuracy caused by class imbalance
- C) Overfitting
- D) Underfitting

**Answer: B**

---

**Q324 — Scenario.** A credit scoring company trains a model on historical loan data. The model performs well during training but poorly on new applicants. The training data was from 2010–2015, but new applicants are from 2024. What is the most likely issue?

- A) Overfitting
- B) Concept drift — the relationship between features and creditworthiness has changed over time
- C) Underfitting
- D) Data leakage

**Answer: B**

---

**Q325 — Scenario.** A movie streaming platform wants to recommend films to users. It uses information about movies (genre, director, cast) to recommend similar movies a user has liked. What type of recommendation system is this?

- A) Collaborative Filtering
- B) Content-Based Filtering
- C) Hybrid Filtering
- D) Association Rule Mining

**Answer: B**

---

**Q326 — Scenario.** A self-driving car must learn to navigate city streets by receiving a reward when it successfully avoids obstacles and reaches its destination, and a penalty when it hits an object. What type of machine learning is this?

- A) Supervised Learning
- B) Reinforcement Learning
- C) Unsupervised Learning
- D) Semi-supervised Learning

**Answer: B**

---

**Q327 — Scenario.** A data scientist adds 50 new engineered features to a dataset originally having 10. The model accuracy on training data increases dramatically but validation accuracy drops. What is the most likely problem?

- A) Underfitting due to too few features
- B) Overfitting due to too many features relative to training samples
- C) Data leakage
- D) Incorrect preprocessing

**Answer: B**

---

**Q328 — Scenario.** A retail company wants to analyze which products are frequently bought together (e.g., "people who buy bread also buy butter"). Which algorithm is best suited?

- A) K-Means
- B) Apriori Algorithm (Association Rule Mining)
- C) Decision Tree
- D) SVM

**Answer: B**

---

**Q329 — Scenario.** A bank applies Logistic Regression to predict loan default. After evaluation, the model has high precision but low recall. The bank is risk-averse and wants to catch as many potential defaulters as possible. What adjustment should be made?

- A) Increase the decision threshold
- B) Decrease the decision threshold to flag more potential defaulters (improving recall at the cost of precision)
- C) Switch to linear regression
- D) Add more features only

**Answer: B**

---

**Q330 — Scenario.** An image classification model trained on cats and dogs photos is deployed to classify wildlife images. Performance is poor. The most likely reason is:

- A) The model is too complex
- B) Domain shift — the model was trained on a different distribution than the new deployment data
- C) The learning rate is too high
- D) The model is underfitting

**Answer: B**

---

**Q331 — Scenario.** A data scientist notices that including the variable "transaction_id" in training improves accuracy significantly. What is the problem?

- A) Overfitting
- B) Data leakage — transaction_id likely encodes information about the outcome and should never be a feature
- C) Underfitting
- D) Class imbalance

**Answer: B**

---

**Q332 — Scenario.** A tech company wants to detect anomalies in network traffic to identify cybersecurity threats. Most traffic is normal; anomalies are rare. Which approach is most suitable?

- A) Multi-class classification
- B) Anomaly detection using Isolation Forest or One-Class SVM
- C) Linear Regression
- D) K-Means with K=2

**Answer: B**

---

**Q333 — Scenario.** A healthcare provider has patient data across 10 hospitals. Sharing raw patient data between hospitals is illegal due to privacy regulations. A data scientist proposes training local models at each hospital and sharing only model weights. What is this called?

- A) Transfer Learning
- B) Federated Learning
- C) Distributed Computing
- D) Active Learning

**Answer: B**

---

**Q334 — Scenario.** A Kaggle competitor trains 5 different models (XGBoost, Random Forest, SVM, Neural Network, LightGBM) and combines their predictions by averaging probabilities. This technique is called:

- A) Bagging
- B) Ensemble — specifically soft voting or model averaging
- C) Boosting
- D) Stacking

**Answer: B**

---

**Q335 — Scenario.** A business analyst notices that a customer churn prediction model performs well overall but is poor at identifying churners from a specific region. This is an example of:

- A) Overfitting
- B) Subgroup performance disparity (potential model bias on a demographic group)
- C) Data leakage
- D) Underfitting

**Answer: B**

---

**Q336 — Scenario.** A data scientist is building a text classifier for news articles into categories (politics, sports, entertainment). There are 10,000 labeled articles. Which algorithm is a strong baseline to start with?

- A) K-Means
- B) Naive Bayes or Logistic Regression (fast, effective baselines for text classification)
- C) Random Forest on raw text
- D) K-Nearest Neighbors on raw text

**Answer: B**

---

**Q337 — Scenario.** A financial company applies PCA to a dataset with 100 features and reduces it to 10 principal components that explain 95% of variance. What does this mean?

- A) 90% of the original information is lost
- B) 95% of the variance in the data is captured by just 10 dimensions, enabling training with much lower dimensionality and less computational cost
- C) The model will definitely overfit with 10 features
- D) All 100 features are equally important

**Answer: B**

---

**Q338 — Scenario.** A logistics company wants to predict the delivery time for packages (in hours). The target variable is continuous. Which type of model should they use?

- A) Classification Model
- B) Regression Model
- C) Clustering Model
- D) Association Rule Model

**Answer: B**

---

**Q339 — Scenario.** A data scientist applies StandardScaler before splitting data into train/test sets, fitting the scaler on the entire dataset. What is the problem?

- A) StandardScaler cannot handle this data
- B) Data leakage — the scaler has "seen" test data statistics (mean/std), contaminating the evaluation
- C) The model will underfit
- D) No problem; this is standard practice

**Answer: B**

---

**Q340 — Scenario.** A marketing team builds a Decision Tree to predict which customers will respond to a campaign. The tree has 50 levels and achieves 100% training accuracy but 60% on validation. What should be done?

- A) Add more data
- B) Prune the tree or reduce max_depth to prevent overfitting
- C) Switch to K-Means
- D) Add more features

**Answer: B**

---

**Q341 — Scenario.** A social media company wants to automatically flag harmful content. The cost of missing harmful content (false negative) is much higher than incorrectly flagging safe content (false positive). The metric to optimize is:

- A) Precision
- B) Recall
- C) Accuracy
- D) Specificity

**Answer: B**

---

**Q342 — Scenario.** A startup applies K-Means with K=3 to customer data. Two of the three clusters end up being almost identical, with most customers assigned to one large cluster. What is the likely cause?

- A) Too much regularization
- B) Poor centroid initialization or K=3 is not the optimal number of clusters for this data
- C) Data leakage
- D) The data has too many features

**Answer: B**

---

**Q343 — Scenario.** A researcher trains an NLP sentiment model on English movie reviews and deploys it to classify customer reviews in French. Performance is very poor. The problem is:

- A) Overfitting on English data
- B) Domain and language mismatch — the model was never exposed to French language patterns
- C) Class imbalance
- D) Incorrect loss function

**Answer: B**

---

**Q344 — Scenario.** An AI team is building a model to predict student dropout rates. After auditing, they find the model performs well for majority groups but poorly for minority ethnic groups. What is this phenomenon called?

- A) Overfitting
- B) Algorithmic bias / Fairness problem
- C) Underfitting
- D) Data leakage

**Answer: B**

---

**Q345 — Scenario.** A data scientist splits data into 70% train / 15% validation / 15% test. After tuning hyperparameters using the validation set extensively for 50 iterations, the test set performance is reported as the final result. Is this practice valid?

- A) Yes, the test set was never used for tuning
- B) Partially — if hyperparameters were selected based on validation, and final reporting is on the untouched test set, this is valid. However, the validation set is now "used up"
- C) No, the final test set performance is meaningless
- D) Yes, but only if random_state is fixed

**Answer: B**

---

**Q346 — Scenario.** A company trains a Linear Regression model to predict house prices. The model shows high training error and high test error. Which of the following would most likely fix this?

- A) Add more regularization
- B) Use a more complex model (e.g., polynomial regression, Random Forest) to capture non-linear patterns
- C) Reduce training data size
- D) Remove all features

**Answer: B**

---

**Q347 — Scenario.** A manufacturing plant uses sensor data from machines to predict equipment failures before they occur. This is called:

- A) Prescriptive Analytics
- B) Predictive Maintenance using ML
- C) Descriptive Analytics
- D) Real-time Monitoring without ML

**Answer: B**

---

**Q348 — Scenario.** A data scientist has a dataset with 1 million rows and 500 features. Training a complex neural network takes 12 hours. Which approach best addresses the computational bottleneck?

- A) Use a more complex model
- B) Apply dimensionality reduction (PCA/feature selection), use GPU acceleration, or use a faster algorithm like XGBoost on reduced features
- C) Remove half the training rows randomly
- D) Increase the number of epochs

**Answer: B**

---

**Q349 — Scenario.** A team is developing a chatbot for customer service. After deploying, they notice responses are becoming outdated as the company's products and policies change. What should they implement?

- A) Retrain the model on the original data
- B) Implement a model retraining pipeline with updated data and continuous monitoring for performance drift
- C) Switch to a rule-based system
- D) Increase the model's parameters

**Answer: B**

---

**Q350 — Scenario.** A Kaggle team notices that including the test set labels (accidentally left in the training data) gives 100% accuracy. What critical error has been made?

- A) Overfitting
- B) Data leakage — test labels in training data means the model "cheated" and learned the answers
- C) Underfitting
- D) Incorrect loss function

**Answer: B**

---

**Q351 — Scenario.** A company has 10 years of daily stock price data. They want to predict tomorrow's price. The most appropriate model type is:

- A) K-Means clustering
- B) Time series forecasting model (ARIMA, LSTM, or Prophet)
- C) Logistic Regression
- D) Random Forest without temporal features

**Answer: B**

---

**Q352 — Scenario.** A doctor wants to understand WHY a neural network predicted a patient has cancer. The team uses SHAP values. SHAP values are useful because:

- A) They improve model accuracy
- B) They quantify each feature's contribution to a specific prediction, improving explainability
- C) They reduce overfitting
- D) They speed up inference

**Answer: B**

---

**Q353 — Scenario.** An online learning platform wants to personalize course recommendations for each student. Students with similar learning histories and preferences should receive similar recommendations. Which approach is most appropriate?

- A) Content-based filtering
- B) Collaborative filtering — recommending courses based on similar users' preferences
- C) Association rule mining
- D) Linear regression

**Answer: B**

---

**Q354 — Scenario.** A retail chain collects sales data from 500 stores globally. A data scientist builds a single global regression model that predicts sales. The model performs poorly for stores in unique geographic/cultural markets. What would improve performance?

- A) Reduce the number of features
- B) Build separate regional or local models, or add geographic and cultural features to capture market-specific patterns
- C) Apply more regularization
- D) Use K-Means first

**Answer: B**

---

**Q355 — Scenario.** A data science team is tasked with reducing customer churn for a telecom company. After EDA, they find that 30% of customers churned in the last year. They train an XGBoost model achieving AUC=0.89. The business team asks "which customers are most at risk and what are the key drivers of churn?" How should the team respond?

- A) Just report the AUC score
- B) Use the model's predicted probabilities to rank customers by churn risk, and apply SHAP values to identify the top features driving churn (e.g., contract type, monthly charges, customer service calls) — then present actionable insights to business stakeholders
- C) Retrain with a simpler model
- D) Apply clustering and ignore the AUC score

**Answer: B**

---

## 📋 QUICK ANSWER KEY SUMMARY

| Q | A | Q | A | Q | A | Q | A | Q | A |
|---|---|---|---|---|---|---|---|---|---|
| 1 | B | 2 | C | 3 | C | 4 | D | 5 | C |
| 6 | B | 7 | B | 8 | C | 9 | B | 10 | C |
| 11 | B | 12 | B | 13 | B | 14 | B | 15 | B |
| 16 | B | 17 | A | 18 | C | 19 | B | 20 | B |
| 21 | B | 22 | B | 23 | C | 24 | D | 25 | B |
| 26 | B | 27 | C | 28 | B | 29 | B | 30 | B |
| 31 | C | 32 | C | 33 | B | 34 | C | 35 | B |
| 36 | C | 37 | A | 38 | A | 39 | B | 40 | B |
| 41 | B | 42 | B | 43 | B | 44 | B | 45 | B |
| 46 | C | 47 | B | 48 | B | 49 | C | 50 | B |
| 51 | A | 52 | C | 53 | B | 54 | B | 55 | B |
| 56 | B | 57 | B | 58 | B | 59 | B | 60 | A |
| 61 | B | 62 | B | 63 | B | 64 | C | 65 | B |
| 66 | A | 67 | C | 68 | C | 69 | B | 70 | B |
| 71 | C | 72 | B | 73 | D | 74 | B | 75 | B |
| 76 | B | 77 | B | 78 | B | 79 | B | 80 | B |
| 81 | B | 82 | B | 83 | C | 84 | B | 85 | B |
| 86 | C | 87 | B | 88 | B | 89 | B | 90 | B |
| 91 | B | 92 | B | 93 | B | 94 | B | 95 | C |
| 96 | C | 97 | B | 98 | B | 99 | B | 100 | C |
| 101 | B | 102 | B | 103 | B | 104 | B | 105 | B |
| 106 | B | 107 | B | 108 | B | 109 | B | 110 | C |
| 111 | B | 112 | B | 113 | C | 114 | B | 115 | B |
| 116 | B | 117 | B | 118 | B | 119 | C | 120 | B |
| 121 | B | 122 | B | 123 | B | 124 | B | 125 | C |
| 126 | B | 127 | B | 128 | B | 129 | B | 130 | B |
| 131 | B | 132 | B | 133 | B | 134 | D | 135 | B |
| 136 | B | 137 | B | 138 | B | 139 | B | 140 | B |
| 141 | B | 142 | B | 143 | B | 144 | B | 145 | B |
| 146 | B | 147 | B | 148 | B | 149 | C | 150 | B |
| 151 | B | 152 | B | 153 | B | 154 | B | 155 | B |
| 156 | B | 157 | B | 158 | B | 159 | B | 160 | B |
| 161 | B | 162 | B | 163 | B | 164 | B | 165 | B |
| 166 | B | 167 | B | 168 | B | 169 | B | 170 | B |
| 171 | B | 172 | B | 173 | B | 174 | B | 175 | B |
| 176 | B | 177 | B | 178 | B | 179 | B | 180 | B |
| 181 | B | 182 | B | 183 | B | 184 | B | 185 | B |
| 186 | C | 187 | B | 188 | C | 189 | B | 190 | B |
| 191 | B | 192 | B | 193 | B | 194 | B | 195 | C |
| 196 | B | 197 | B | 198 | B | 199 | B | 200 | B |
| 201 | B | 202 | B | 203 | B | 204 | B | 205 | B |
| 206 | B | 207 | B | 208 | B | 209 | B | 210 | B |
| 211 | B | 212 | B | 213 | B | 214 | B | 215 | B |
| 216 | B | 217 | B | 218 | B | 219 | B | 220 | B |
| 221 | B | 222 | B | 223 | B | 224 | B | 225 | B |
| 226 | B | 227 | B | 228 | B | 229 | B | 230 | B |
| 231 | B | 232 | B | 233 | B | 234 | B | 235 | B |
| 236 | B | 237 | B | 238 | B | 239 | B | 240 | B |
| 241 | B | 242 | B | 243 | B | 244 | B | 245 | B |
| 246 | B | 247 | B | 248 | B | 249 | B | 250 | B |
| 251 | D | 252 | B | 253 | B | 254 | B | 255 | B |
| 256 | B | 257 | B | 258 | B | 259 | B | 260 | B |
| 261 | B | 262 | B | 263 | B | 264 | B | 265 | B |
| 266 | B | 267 | B | 268 | A | 269 | B | 270 | B |
| 271 | B | 272 | B | 273 | B | 274 | B | 275 | A |
| 276 | B | 277 | B | 278 | B | 279 | B | 280 | B |
| 281 | B | 282 | B | 283 | B | 284 | B | 285 | B |
| 286 | B | 287 | B | 288 | B | 289 | B | 290 | B |
| 291 | B | 292 | B | 293 | B | 294 | B | 295 | B |
| 296 | B | 297 | B | 298 | B | 299 | B | 300 | B |
| 301 | B | 302 | B | 303 | B | 304 | B | 305 | B |
| 306 | B | 307 | B | 308 | B | 309 | B | 310 | B |
| 311 | B | 312 | B | 313 | B | 314 | B | 315 | B |
| 316 | B | 317 | B | 318 | B | 319 | B | 320 | B |
| 321 | B | 322 | B | 323 | B | 324 | B | 325 | B |
| 326 | B | 327 | B | 328 | B | 329 | B | 330 | B |
| 331 | B | 332 | B | 333 | B | 334 | B | 335 | B |
| 336 | B | 337 | B | 338 | B | 339 | B | 340 | B |
| 341 | B | 342 | B | 343 | B | 344 | B | 345 | B |
| 346 | B | 347 | B | 348 | B | 349 | B | 350 | B |
| 351 | B | 352 | B | 353 | B | 354 | B | 355 | B |

---

## 📚 TOPIC COVERAGE SUMMARY

| Section | Topic | Questions |
|---------|--------|-----------|
| 1 | Python & Data Science Libraries | Q1–Q25 |
| 2 | Statistics & Mathematics | Q26–Q65 |
| 3 | Supervised Learning | Q66–Q120 |
| 4 | Unsupervised Learning | Q121–Q160 |
| 5 | Ensemble Methods | Q161–Q200 |
| 6 | Reinforcement Learning | Q201–Q230 |
| 7 | Deep Learning & Neural Networks | Q231–Q265 |
| 8 | Model Building & Evaluation | Q266–Q295 |
| 9 | AI Concepts & Applications | Q296–Q320 |
| 10 | Real-World Scenario Questions | Q321–Q355 |

**Total Questions: 355**

---

*Prepared by Qasim for Data Science Lab Exam Revision | Superior University | BSAI/BSDS Program*

---

## 📌 SECTION 11: Advanced Scenario-Based Questions (Q356–Q455) [MUST REVISE THESE AT THE VERY LEAST]

> *Each question presents a real-world data science situation. Choose the most appropriate answer.*

---

**Q356 — Scenario.** A data scientist loads a CSV with 10,000 rows. After calling `df.dropna()`, only 3,000 rows remain. What is the best next step?

- A) Proceed with the 3,000 rows — dropping NaN is always safe
- B) Investigate which columns have the most missing values using `df.isnull().sum()`, then apply column-level strategies (imputation or targeted dropping) instead of row-wise deletion
- C) Duplicate the 3,000 rows to restore the original count
- D) Replace all NaN with 0 immediately

**Answer: B**

---

**Q357 — Scenario.** You train a Random Forest on a dataset and get 99% training accuracy but 61% test accuracy. Which action will most directly fix this?

- A) Increase `n_estimators`
- B) Increase `max_depth`
- C) Decrease `max_depth` and increase `min_samples_leaf` to reduce overfitting
- D) Switch to Linear Regression

**Answer: C**

---

**Q358 — Scenario.** A hospital dataset has a "Diagnosis" column with values: "Diabetic", "diabetic", "DIABETIC", "Diab3tic". Before encoding, what must you do?

- A) Apply Label Encoding directly — sklearn handles case differences
- B) Standardize all values (lowercase + fix typos) so "Diabetic" is consistently represented before encoding
- C) Drop the column — inconsistent data is unusable
- D) Apply One-Hot Encoding directly

**Answer: B**

---

**Q359 — Scenario.** You are given a dataset of 50,000 images to classify as "cat" or "dog". Which model type is most appropriate?

- A) Logistic Regression on raw pixel values
- B) Decision Tree on image histograms
- C) Convolutional Neural Network (CNN) — designed for spatial feature extraction in images
- D) K-Means clustering

**Answer: C**

---

**Q360 — Scenario.** After feature scaling with `MinMaxScaler`, a new test sample has a feature value of 1.8 (original scaler range was [0,1]). What does this indicate?

- A) The scaler is broken and should be retrained
- B) The test sample has a value outside the training data range — this is called extrapolation and can affect model predictions
- C) The model will automatically clip it to 1.0
- D) This is normal and expected behavior

**Answer: B**

---

**Q361 — Scenario.** A model predicts whether a patient has a rare disease (1% prevalence). A naive model that always predicts "No Disease" achieves 99% accuracy. Why is accuracy a misleading metric here?

- A) Accuracy is always misleading for medical data
- B) The class imbalance makes accuracy trivially high — use Recall, Precision, F1, or AUC-ROC to evaluate true performance on the minority class
- C) The model should use MSE instead
- D) 99% accuracy is excellent and no further evaluation is needed

**Answer: B**

---

**Q362 — Scenario.** You have a DataFrame `df` with a column `"Age"` containing string values like `"25 years"`, `"30 years"`. You need numeric Age values. Which code is correct?

- A) `df['Age'] = df['Age'].astype(int)`
- B) `df['Age'] = df['Age'].str.replace(' years', '').astype(int)`
- C) `df['Age'] = pd.to_numeric(df['Age'])`
- D) `df['Age'] = df['Age'].fillna(0)`

**Answer: B**

---

**Q363 — Scenario.** A data scientist applies PCA and retains components that explain 95% of variance. The original dataset had 200 features; after PCA, 12 components remain. What is the trade-off?

- A) There is no trade-off — PCA always improves models
- B) Interpretability is lost — PCA components are linear combinations of original features and cannot be directly mapped back to business-meaningful variables
- C) The model will definitely overfit with 12 components
- D) PCA increases computation time significantly

**Answer: B**

---

**Q364 — Scenario.** You want to visualize the distribution of house prices in a dataset. Which plot type is most appropriate?

- A) Scatter plot
- B) Bar chart
- C) Histogram or KDE (Kernel Density Estimation) plot — best for showing continuous variable distribution
- D) Pie chart

**Answer: C**

---

**Q365 — Scenario.** A model's Precision is 0.90 and Recall is 0.40. What does this tell you about the model's behavior?

- A) The model is predicting too many positives
- B) The model is very conservative — when it predicts positive, it is usually right (high precision), but it misses most actual positives (low recall)
- C) The model is underfitting
- D) F1 score will be close to 0.90

**Answer: B**

---

**Q366 — Scenario.** You use `cross_val_score` with `cv=5` and get scores: [0.82, 0.83, 0.81, 0.84, 0.82]. A colleague trains/tests once and gets 0.91. Whose result is more trustworthy?

- A) The colleague's — higher score is always better
- B) Yours — 5-fold cross-validation gives a more reliable estimate by testing on 5 different data splits
- C) Both are equally valid
- D) Neither — you need at least cv=10

**Answer: B**

---

**Q367 — Scenario.** A feature `"CustomerID"` has a unique value for every row. Should you include it as a feature?

- A) Yes — more features always improve the model
- B) Yes — after label encoding
- C) No — a unique identifier carries no predictive signal and will cause the model to memorize training IDs
- D) Yes — but only after normalizing it

**Answer: C**

---

**Q368 — Scenario.** After training a Decision Tree, you visualize it and find it is 47 levels deep. What is the likely consequence?

- A) The model is underfitting
- B) The model has overfit to training data — a very deep tree memorizes noise; apply `max_depth` constraint or pruning
- C) This is ideal for complex datasets
- D) The model will be very fast at inference

**Answer: B**

---

**Q369 — Scenario.** Pearson correlation shows Feature_3 has correlation 0.02 with the target. What should you do?

- A) Immediately drop Feature_3 — low correlation means useless
- B) Investigate further — low linear correlation does not rule out non-linear relationships; try tree-based feature importance or mutual information before deciding
- C) Keep all features regardless
- D) Apply PCA to combine all features

**Answer: B**

---

**Q370 — Scenario.** A regression model predicts salary. MSE = 250,000,000. Is this a good or bad result?

- A) Bad — MSE above 1,000 is always unacceptable
- B) Good — low MSE is always ideal
- C) Cannot be judged without context — RMSE = 15,811; compare against the salary range to assess relevance
- D) Good — because R-squared will be high

**Answer: C**

---

**Q371 — Scenario.** You are building a spam classifier. A false negative (spam classified as not-spam) is more costly. Which metric should you optimize?

- A) Precision
- B) Accuracy
- C) Recall — minimizing false negatives means maximizing the ability to catch all actual spam
- D) Specificity

**Answer: C**

---

**Q372 — Scenario.** After One-Hot Encoding a "Country" column with 150 unique values, the dataset grows from 3 to 152 features. What problem has occurred?

- A) Multicollinearity only
- B) Dimensionality explosion — 150 binary columns introduce sparsity and the curse of dimensionality; consider target encoding or grouping rare countries
- C) The encoding was applied incorrectly
- D) The dataset now has data leakage

**Answer: B**

---

**Q373 — Scenario.** Your Logistic Regression outputs probability 0.48. Default threshold 0.5 predicts Negative. If you lower the threshold to 0.3, what happens?

- A) The model becomes more conservative
- B) Recall increases (more positives captured) but Precision decreases (more false positives) — threshold tuning shifts the precision-recall trade-off
- C) Both Precision and Recall decrease
- D) The model's weights change

**Answer: B**

---

**Q374 — Scenario.** The `"Date"` column is stored as `object` dtype instead of `datetime`. What is the immediate problem?

- A) No problem — string dates work fine for ML
- B) You cannot extract time-based features (month, day, weekday, lag features) until converted using `pd.to_datetime()`
- C) The column must be dropped
- D) You need to encode it numerically first

**Answer: B**

---

**Q375 — Scenario.** A KNN model with K=1 achieves 100% training accuracy. What does this indicate?

- A) Perfect model — deploy it
- B) The model has memorized each training point; K=1 always predicts the nearest point's label exactly — this is extreme overfitting
- C) K=1 is always optimal
- D) The data has no noise

**Answer: B**

---

**Q376 — Scenario.** You apply `StandardScaler` to training data, then use the same fitted scaler on test data. A colleague says fit a new scaler on test data. Who is correct?

- A) Your colleague — test data needs its own scaler
- B) You — always fit the scaler only on training data and transform both sets; fitting on test data causes data leakage
- C) Both approaches give the same result
- D) The scaler should be fit on the entire dataset before splitting

**Answer: B**

---

**Q377 — Scenario.** A 1,000-row dataset has 700 Class A and 300 Class B samples. You want proportional representation in splits. Which parameter ensures this?

- A) `random_state=42`
- B) `shuffle=True`
- C) `stratify=y` — ensures class proportions are maintained in both splits
- D) `test_size=0.3`

**Answer: C**

---

**Q378 — Scenario.** An SVM trained in 2023 on customer data performs well initially, but degrades to 58% accuracy by 2026 with no code changes. What phenomenon is this?

- A) Overfitting to training features
- B) Data drift / concept drift — the statistical properties of input data changed over time, causing model degradation
- C) The RBF kernel is inappropriate
- D) The test set is too small

**Answer: B**

---

**Q379 — Scenario.** In column `"Discount"`, 95% of values are 0 and the rest range from 10-50. This column is best described as:

- A) Normally distributed
- B) Zero-inflated — a special distribution with excess zeros requiring special treatment before modeling
- C) Uniformly distributed
- D) Perfectly suitable for StandardScaler

**Answer: B**

---

**Q380 — Scenario.** `df['col'].value_counts()` shows one category appears 48,000 times while all others appear fewer than 200 times. What data quality issue is this?

- A) Missing values
- B) Dominant category / class imbalance — rare categories may need grouping; the dominant one may represent a data collection error
- C) Duplicate rows
- D) Outliers

**Answer: B**

---

**Q381 — Scenario.** A linear regression model gives R-squared = 0.15 on test data. What does this mean?

- A) The model explains 85% of variance — excellent
- B) The model explains only 15% of variance in the target — linear relationship is very weak; consider adding features or a non-linear model
- C) The model has data leakage
- D) R-squared of 0.15 is acceptable for regression

**Answer: B**

---

**Q382 — Scenario.** A `sns.pairplot` shows Feature_1 and Feature_2 with near-perfect linear alignment. What does this suggest?

- A) Both features are important and should be kept
- B) High multicollinearity — both are highly correlated; keeping both inflates variance of coefficient estimates in linear models; drop one or use PCA
- C) The dataset is too small
- D) The features need normalization

**Answer: B**

---

**Q383 — Scenario.** Fraud detection dataset: 999,000 legitimate, 1,000 fraudulent. Model catches only 20% of frauds. Which is the BEST approach?

- A) Increase model complexity
- B) Apply SMOTE, use `class_weight='balanced'`, and optimize for Recall or F1 on the minority class
- C) Collect more legitimate transaction data
- D) Use accuracy as the primary metric

**Answer: B**

---

**Q384 — Scenario.** You build a Pipeline: `[StandardScaler, PCA, LogisticRegression]`. During `GridSearchCV`, which components can you tune simultaneously?

- A) Only LogisticRegression parameters
- B) Only StandardScaler parameters
- C) All components — sklearn Pipeline exposes all step parameters via `step__param` naming (e.g., `pca__n_components`, `logisticregression__C`)
- D) Only two components at a time

**Answer: C**

---

**Q385 — Scenario.** Learning curve shows training accuracy ~0.95 and validation accuracy ~0.95 across all training sizes. What does this indicate?

- A) Overfitting
- B) Underfitting
- C) Good fit — both metrics are high and converging, suggesting the model generalizes well
- D) Data leakage

**Answer: C**

---

**Q386 — Scenario.** A trained sklearn model saved with `pickle.dump()` crashes when loaded 6 months later after a Python/sklearn upgrade. Why?

- A) Pickle files expire after 6 months
- B) Pickle is tied to specific library versions — sklearn model serialization can break across version upgrades; use `joblib` and document versions with `requirements.txt`
- C) The model weights were corrupted
- D) Pickle only works for numpy arrays

**Answer: B**

---

**Q387 — Scenario.** You calculate correlation between two features: r = -0.87. What does this mean?

- A) The features are unrelated
- B) No linear relationship exists
- C) Strong negative linear relationship — as one feature increases, the other tends to decrease significantly
- D) One feature causes the other to decrease

**Answer: C**

---

**Q388 — Scenario.** Your model achieves AUC-ROC = 0.50. What does this mean?

- A) The model is performing very well
- B) The model performs no better than random guessing — AUC=0.5 is the baseline for a random classifier
- C) The model has perfect recall
- D) The model needs more training data

**Answer: B**

---

**Q389 — Scenario.** A `"Income"` column ranges from 20,000 to 500,000,000 with extreme right skew from billionaires. What transformation is most appropriate?

- A) StandardScaler
- B) MinMaxScaler
- C) Log transformation (`np.log1p`) — reduces skewness caused by extreme outliers in right-skewed distributions
- D) Drop outlier rows

**Answer: C**

---

**Q390 — Scenario.** Analysis shows users who bought Product A also frequently bought B, C, and D together. Which technique directly models this?

- A) K-Means Clustering
- B) Association Rule Mining (Apriori/FP-Growth) — discovers frequent itemsets and rules like {A} -> {B, C, D}
- C) Collaborative Filtering
- D) Logistic Regression

**Answer: B**

---

**Q391 — Scenario.** `LabelEncoder` maps City column: Mumbai=0, Delhi=1, Kolkata=2. Linear Regression treats Delhi as twice Mumbai. What is the core problem?

- A) LabelEncoder is incorrect syntax
- B) LabelEncoder introduces false ordinal relationship — the model interprets numeric labels as having magnitude; use One-Hot Encoding for nominal categorical features
- C) Linear Regression does not accept encoded features
- D) The encoding values are in the wrong order

**Answer: B**

---

**Q392 — Scenario.** A company wants to segment customers into natural groups based on purchasing behavior, with no predefined labels. Which ML type is appropriate?

- A) Supervised classification
- B) Supervised regression
- C) Unsupervised learning — K-Means, DBSCAN, or hierarchical clustering find natural groupings without labeled data
- D) Reinforcement learning

**Answer: C**

---

**Q393 — Scenario.** Naive Bayes classifier assigns probability 0 to documents containing words unseen during training, ruining predictions. What fixes this?

- A) Increase training epochs
- B) Apply Laplace (additive) smoothing — adds a small count to all word probabilities to prevent zero-probability for unseen words
- C) Remove unseen words from test set
- D) Switch to SVM

**Answer: B**

---

**Q394 — Scenario.** Model A has RMSE=500 and Model B has RMSE=480. Your manager asks which is better. What is the correct answer?

- A) Model B is always better — lower RMSE wins
- B) Model B has lower error, but the difference (20 units) is only meaningful in context of the target variable range and business impact
- C) Model A — RMSE=500 is a rounder number
- D) They are equivalent

**Answer: B**

---

**Q395 — Scenario.** A heatmap shows Feature_5 has near-zero correlation with all other features AND the target. What is recommended?

- A) Keep it — all features are useful
- B) Flag it for removal — a feature with no relationship to the target is likely noise; verify with feature importance before final decision
- C) Apply PCA to it individually
- D) Normalize it

**Answer: B**

---

**Q396 — Scenario.** A degree-10 polynomial regression on 15 data points achieves Training MSE ~0 but very high test MSE. What is happening?

- A) Underfitting — the model is too simple
- B) Overfitting — a degree-10 polynomial passes through nearly all 15 training points, fitting noise rather than the true pattern
- C) The data is too small to evaluate
- D) MSE is the wrong metric for polynomial regression

**Answer: B**

---

**Q397 — Scenario.** A weather model includes tomorrow's actual temperature as an input to predict tomorrow's weather category. Accuracy = 100%. What is wrong?

- A) Weather data is too complex for ML
- B) Target leakage — tomorrow's temperature is derived from the target; the model has been given the answer during training and will fail completely in production
- C) The model needs more features
- D) 100% accuracy is achievable and valid

**Answer: B**

---

**Q398 — Scenario.** In DBSCAN clustering, some points are labeled -1. What does this mean?

- A) They belong to Cluster 0
- B) They are noise/outlier points — DBSCAN marks points not belonging to any dense cluster as -1
- C) They are cluster centroids
- D) An error occurred during fitting

**Answer: B**

---

**Q399 — Scenario.** You apply `GridSearchCV` and report the best cross-validation score as final model performance. Is this valid?

- A) Yes — GridSearchCV scores are unbiased
- B) Partially — the CV score is optimistic because you selected parameters based on it; evaluate the final model on a completely held-out test set never used in grid search
- C) No — GridSearchCV scores are meaningless
- D) Yes — as long as cv>=5

**Answer: B**

---

**Q400 — Scenario.** A stakeholder says "Our churn model has 85% accuracy — good enough to deploy." What is the most important question to ask first?

- A) What algorithm was used?
- B) What is the class distribution? — if 85% of customers do not churn, a model always predicting "No Churn" achieves 85% accuracy with zero predictive value
- C) How many features were used?
- D) Was it trained on normalized data?

**Answer: B**

---

**Q401 — Scenario.** You have time-series sales data. You want to train on Jan-Oct and test on Nov-Dec. Which split is correct?

- A) `train_test_split` with `shuffle=True`
- B) `train_test_split` with `random_state=42`
- C) Manual chronological split — in time-series, future data must never be used for training; random shuffling causes temporal leakage
- D) K-Fold cross-validation with 5 folds

**Answer: C**

---

**Q402 — Scenario.** `pd.get_dummies()` on a "Color" column with 3 values creates 3 binary columns. A statistician says drop one. Why?

- A) Three columns are harder to interpret
- B) Dummy variable trap — 2 columns perfectly predict the 3rd (perfect multicollinearity), inflating coefficient estimates in linear models; use `drop_first=True`
- C) sklearn models cannot handle 3 dummy columns
- D) One column always contains all zeros

**Answer: B**

---

**Q403 — Scenario.** Random Forest feature importance shows Feature_7 = 0.001. Should it be removed?

- A) Yes — any feature below 0.01 is useless
- B) Not necessarily — validate by comparing model performance with and without it, and check for multicollinearity with other features before deciding
- C) Yes — it adds computation cost
- D) No — all features must be retained

**Answer: B**

---

**Q404 — Scenario.** `df['Score'].mean()` = 75, `df['Score'].median()` = 62. What does the gap indicate?

- A) The data is normally distributed
- B) Right-skewed distribution — a few very high scores pull the mean above the median; the median is a more robust measure here
- C) The data has missing values
- D) The mean calculation is incorrect

**Answer: B**

---

**Q405 — Scenario.** You want to detect which students are likely to fail before exams using past grades, attendance, and assignment scores. How should this be framed?

- A) Unsupervised clustering
- B) Regression — predicting exact final grade
- C) Binary classification — label each student as Pass/Fail risk based on historical labeled outcomes, then predict on new students
- D) Reinforcement learning

**Answer: C**

---

**Q406 — Scenario.** A model trained in 2023 on customer data is still in production in 2026 with no updates. Performance has gradually declined. The most likely cause is:

- A) The server hardware degraded
- B) Model staleness / concept drift — customer behavior and patterns change over time; a 2023 model no longer reflects the current data distribution
- C) The features are now missing
- D) The model was never good

**Answer: B**

---

**Q407 — Scenario.** Column `"Price"` has dtype `object`. `pd.to_numeric(df['Price'])` raises an error. What is likely wrong?

- A) Pandas does not support float conversion
- B) The column likely contains non-numeric characters (e.g., "$", ",", "N/A") that must be cleaned with `str.replace()` before numeric conversion
- C) The column name is incorrect
- D) You need to use `astype(float)` instead

**Answer: B**

---

**Q408 — Scenario.** Training loss decreases steadily but validation loss starts increasing after epoch 15. What is this called and what should you do?

- A) Underfitting — add more layers
- B) Overfitting — implement early stopping at epoch 15, use dropout, or L2 regularization
- C) Learning rate too high — increase epochs
- D) The validation set is too small

**Answer: B**

---

**Q409 — Scenario.** Average purchase: $120 for males, $118 for females. A colleague claims gender is an important feature. What should you investigate?

- A) Accept the claim — any difference is meaningful
- B) Perform a statistical significance test (t-test) — a $2 difference may be statistically insignificant noise
- C) Use gender as the primary feature immediately
- D) Drop gender to avoid bias

**Answer: B**

---

**Q410 — Scenario.** K-Means with K=5 stops updating cluster assignments after 3 iterations. What has happened?

- A) An error in the algorithm
- B) The algorithm has converged — centroids no longer move because no data point changes its nearest cluster assignment
- C) K=5 is too many clusters
- D) The data is linearly separable

**Answer: B**

---

**Q411 — Scenario.** You want to reduce 50 features to 10 for visualization, preserving global structure for linear relationships. Which technique is best?

- A) t-SNE
- B) UMAP
- C) PCA — linear dimensionality reduction maximizing explained variance and preserving global structure best among linear methods
- D) Autoencoder

**Answer: C**

---

**Q412 — Scenario.** A loan approval model has 92% accuracy but rejects 40% of minority applicants vs. 12% of majority with equal creditworthiness. What problem does this highlight?

- A) Overfitting
- B) Algorithmic bias / fairness violation — high accuracy can coexist with discriminatory outcomes if training data reflects historical biases
- C) Data leakage
- D) The model needs more training data

**Answer: B**

---

**Q413 — Scenario.** You need to explain a single loan rejection prediction to a customer. Which tool is most appropriate?

- A) Cross-validation scores
- B) Global feature importance
- C) LIME or SHAP — provide local, instance-level explanations showing which features contributed to a specific individual prediction
- D) Confusion matrix

**Answer: C**

---

**Q414 — Scenario.** Dataset has 500 rows, split 80/20. A complex neural network is trained and test accuracy reported. A colleague says this evaluation is unreliable. Why?

- A) Neural networks need 70/30 splits
- B) With only 100 test samples, the accuracy estimate has high variance; use k-fold cross-validation for stable evaluation on small datasets
- C) 80/20 is always correct
- D) Neural networks cannot be evaluated with accuracy

**Answer: B**

---

**Q415 — Scenario.** `df.duplicated().sum()` returns 1,500 on a 10,000-row dataset. After `drop_duplicates()`, what must you verify?

- A) Nothing — `drop_duplicates` always produces clean data
- B) Whether duplicates were exact copies (safe to drop) or near-duplicates / temporal duplicates (same entity, different timestamps) that should be retained
- C) That the dtypes have not changed
- D) That the index was reset

**Answer: B**

---

**Q416 — Scenario.** A regression model predicts 0 or negative house prices in some cases. What is the most direct fix?

- A) Apply MinMaxScaler to the target
- B) Apply log transformation to target during training (`np.log(y)`), then exponentiate predictions (`np.exp(y_pred)`) — constrains predictions to positive values
- C) Use accuracy as the metric
- D) Remove negative predictions from the training set

**Answer: B**

---

**Q417 — Scenario.** You compare 10 algorithms and pick the one with the best test set score. A senior DS flags this as a problem. Why?

- A) You should only compare 3 algorithms maximum
- B) Testing multiple models on the same test set causes implicit data leakage — you effectively tuned model selection to the test set
- C) The test set should only be used for the final chosen model
- D) Both B and C are correct

**Answer: D**

---

**Q418 — Scenario.** Ordinal Encoding on `"Employment_Status"`: Employed=0, Unemployed=1, Self-Employed=2, Student=3, Retired=4. What false assumption does this introduce?

- A) No assumption — ordinal encoding is neutral
- B) It implies a magnitude/ranking relationship where none exists for nominal categories; use One-Hot Encoding unless true order exists
- C) It increases model complexity
- D) It reduces model accuracy

**Answer: B**

---

**Q419 — Scenario.** A boxplot of `"Salary"` shows many points above the upper whisker. What do these represent?

- A) Normal variation in the data
- B) Statistical outliers — points beyond 1.5xIQR from Q3; may be genuine extreme salaries or data errors; investigate before removing
- C) Measurement errors that must be deleted
- D) Duplicate rows

**Answer: B**

---

**Q420 — Scenario.** Monthly sales data for 3 years shows a clear upward trend and seasonal spikes every December. Best model for forecasting 6 months ahead?

- A) K-Nearest Neighbors
- B) Random Forest without time features
- C) SARIMA or Facebook Prophet — specifically designed for time-series with trend and seasonal components
- D) Logistic Regression

**Answer: C**

---

**Q421 — Scenario.** Dataset has: `Age`, `Tenure`, `MonthlyCharges`, `TotalCharges` where `TotalCharges = Tenure x MonthlyCharges` exactly. What issue exists with keeping all four?

- A) Four features is too many
- B) `TotalCharges` is perfectly derived from the other two — perfect multicollinearity; it adds no new information and inflates variance in linear models
- C) Only `TotalCharges` should be kept
- D) There is no issue — derived features always help

**Answer: B**

---

**Q422 — Scenario.** K-Means K=3 gives inertia=450. K=4 gives inertia=449. What does this minimal drop indicate?

- A) K=4 is clearly better
- B) The elbow has been passed — adding a 4th cluster provides negligible inertia reduction; K=3 is likely optimal based on the elbow method
- C) K should be increased further
- D) The data has exactly 3 clusters

**Answer: B**

---

**Q423 — Scenario.** A content-based movie recommender only recommends action movies to a user who only watched action movies. This is known as:

- A) Cold start problem
- B) Data sparsity
- C) Filter bubble / over-specialization — content-based systems trap users in narrow loops; hybrid methods combining collaborative filtering address this
- D) Overfitting

**Answer: C**

---

**Q424 — Scenario.** Neural network with ReLU activations: many Layer 2 neurons always output 0 regardless of input. What is this called?

- A) Vanishing gradient
- B) Exploding gradient
- C) Dying ReLU — neurons stuck at 0 due to large negative inputs; use Leaky ReLU, ELU, or lower the learning rate
- D) Overfitting

**Answer: C**

---

**Q425 — Scenario.** `df.merge(df2, on='UserID', how='left')` produces NaN in columns from df2 for some rows. What does this indicate?

- A) A bug in the merge operation
- B) UserIDs in df that have no matching records in df2 — a left join keeps all left rows and fills unmatched right-side values with NaN
- C) The UserID column has duplicates
- D) df2 is empty

**Answer: B**

---

**Q426 — Scenario.** You run 50 experiments testing different neuron counts, each time evaluating on the same test set. What is the fundamental flaw?

- A) 50 experiments is too many
- B) Repeated evaluation on the same test set inflates apparent performance — the test set has effectively become a validation set; use nested CV or a truly held-out final test set
- C) Neuron count should be fixed at 128
- D) There is no flaw

**Answer: B**

---

**Q427 — Scenario.** After deployment, you discover column D in your training features was collected after the event that target E describes. What is this problem?

- A) Overfitting
- B) Temporal/target leakage — using data not available at prediction time; column D must be removed or its timing adjusted
- C) Underfitting
- D) Multicollinearity

**Answer: B**

---

**Q428 — Scenario.** `sns.histplot(df['Age'])` shows a bimodal distribution with peaks at 25 and 65. What could explain this?

- A) The data is incorrect
- B) Two distinct subpopulations (e.g., young adults and retirees) — segmenting the data or adding a group indicator feature may improve model performance
- C) Age data should always be normally distributed
- D) Normalization will fix this

**Answer: B**

---

**Q429 — Scenario.** Sentiment analysis model performs well on straightforward reviews but poorly on sarcasm ("Oh great, another broken product"). What limitation does this expose?

- A) The model is overfitting
- B) Inability to understand pragmatic/contextual meaning — standard NLP models treat sarcasm as positive due to positive keywords; requires training on labeled sarcastic examples or contextual models (BERT, GPT)
- C) The vocabulary is too small
- D) The model needs more layers

**Answer: B**

---

**Q430 — Scenario.** You encounter a production model with `accuracy_score = 0.9999`. What is the FIRST thing to investigate?

- A) Celebrate — near-perfect accuracy is the goal
- B) Suspect data leakage — such unusually high scores almost always indicate the target or a proxy has leaked into the feature set
- C) Deploy it immediately
- D) Check if the learning rate is correct

**Answer: B**

---

**Q431 — Scenario.** `np.corrcoef(X, Y)` returns r = 0.03. A colleague concludes X and Y are independent. Is this valid?

- A) Yes — r near 0 always means independence
- B) No — Pearson correlation only measures linear relationships; X and Y could have a strong non-linear relationship (e.g., quadratic) that r fails to capture
- C) Yes — 0.03 is statistically significant independence
- D) Yes — but only for continuous variables

**Answer: B**

---

**Q432 — Scenario.** A `"Temperature"` column shows strong seasonality. How should missing values be imputed?

- A) Mean imputation across all rows
- B) Median imputation globally
- C) Group-based imputation by month or season — preserves the seasonal pattern rather than distorting it with a global statistic
- D) Drop all rows with missing Temperature

**Answer: C**

---

**Q433 — Scenario.** A deployed Gradient Boosting REST API receives a request with one feature missing. How should the API handle this?

- A) Return an error and reject the request
- B) Silently fill with 0
- C) Apply the same imputation strategy used during training (e.g., median from training set) and log the missing feature for monitoring
- D) Retrain the model without that feature

**Answer: C**

---

**Q434 — Scenario.** Linear regression uses features: `Rooms`, `Area_sqft`, `Area_sqm` where `Area_sqm = Area_sqft / 10.764`. What problem exists?

- A) Too few features
- B) Perfect multicollinearity — `Area_sqft` and `Area_sqm` carry identical information; the design matrix becomes singular; remove one
- C) Rooms is a categorical variable
- D) Linear regression cannot use area features

**Answer: B**

---

**Q435 — Scenario.** Predicted vs. actual residuals form a funnel shape (larger errors for larger predictions). What does this indicate?

- A) Overfitting
- B) Heteroscedasticity — variance of errors is not constant; violates linear regression assumptions; try log-transforming the target or using weighted regression
- C) The model is underfitting
- D) The test set is too small

**Answer: B**

---

**Q436 — Scenario.** A data science intern uses `fit_transform` on the test set instead of `transform`. Why is this a critical error?

- A) `fit_transform` is slower than `transform`
- B) `fit_transform` recalculates scaling parameters from the test set, causing data leakage — always `fit` on train only, then `transform` on both
- C) `fit_transform` does not work on test data syntactically
- D) The results will be identical

**Answer: B**

---

**Q437 — Scenario.** Three models: Model A = 0.82+-0.15 F1, Model B = 0.84+-0.02, Model C = 0.79+-0.01. Which is most reliable for deployment?

- A) Model B — highest mean F1
- B) Model C — lower mean but tiny variance (+-0.01) indicates very consistent, stable performance across all folds
- C) Model A — high variance means it can sometimes achieve very high scores
- D) Model B — mean score is the only relevant metric

**Answer: B**

---

**Q438 — Scenario.** Dataset has 1,000 rows but `df.dropna()` returns only 8. What caused this?

- A) The dataset is corrupted
- B) Missing values are spread across different columns — each row is missing one different feature; column-level imputation is far more appropriate
- C) `dropna()` has a bug
- D) The dataset should be discarded

**Answer: B**

---

**Q439 — Scenario.** After `MinMaxScaler`, a feature's values are all clustered near 0 except one value = 1.0. What does this suggest?

- A) The feature was already normalized
- B) An extreme outlier was the maximum value — MinMaxScaler is sensitive to outliers; use RobustScaler (IQR-based) instead
- C) The scaler was applied incorrectly
- D) This is expected and normal

**Answer: B**

---

**Q440 — Scenario.** Random Forest with 500 trees takes 2 seconds per prediction. Real-time system needs <50ms. Best approach?

- A) Use 1000 trees for better accuracy
- B) Increase depth of each tree
- C) Reduce `n_estimators`, use a faster model (XGBoost with fewer trees), or distill the ensemble into a single shallow model
- D) Use GPU acceleration only

**Answer: C**

---

**Q441 — Scenario.** Feature `"ZipCode"` has thousands of unique values. Most sophisticated encoding approach?

- A) Label Encoding
- B) One-Hot Encoding — creating thousands of binary columns
- C) Target encoding (mean encoding) — replace each zip code with the mean target value for that zip code, capturing geographic signal without dimensionality explosion, with cross-validation to prevent leakage
- D) Drop the column entirely

**Answer: C**

---

**Q442 — Scenario.** Model evaluation: Accuracy=0.88, Precision=0.45, Recall=0.91, F1=0.60. What pattern does this suggest?

- A) The model is performing poorly overall
- B) The model is aggressive at predicting positives — catches most actual positives (high recall) but generates many false positives (low precision); classifier threshold may need raising
- C) The model is underfitting
- D) Accuracy and F1 are contradicting each other

**Answer: B**

---

**Q443 — Scenario.** Bag-of-words on 50,000 unique words creates 50,000-dimensional sparse vectors. What technique best reduces this?

- A) StandardScaler
- B) TF-IDF with `max_features` limit, or word embeddings (Word2Vec, GloVe) mapping words to dense low-dimensional vectors capturing semantic meaning
- C) PCA alone
- D) Label Encoding

**Answer: B**

---

**Q444 — Scenario.** `df.describe()` shows `"Age"` column with min=-5 and max=250. What data quality issue is evident?

- A) The column is right-skewed
- B) Invalid domain values — age cannot be negative or 250; these are data entry errors or sentinel values that must be treated as missing and imputed or removed
- C) The column needs normalization
- D) These are statistical outliers to be kept

**Answer: B**

---

**Q445 — Scenario.** ROC curve dips below the diagonal (AUC < 0.5). What is happening?

- A) The model is random
- B) The model's class predictions are systematically inverted — flipping predicted labels (swapping 0s and 1s) would give AUC > 0.5; check if labels were accidentally swapped during training
- C) The model needs more data
- D) AUC < 0.5 is impossible

**Answer: B**

---

**Q446 — Scenario.** A business analyst says "Add all available features — more data always helps." When is this advice wrong?

- A) Never — adding features always helps
- B) When features are irrelevant, redundant, or highly correlated — adding noise features increases model complexity, overfitting risk, and inference cost
- C) Only for neural networks
- D) Only when n < 100

**Answer: B**

---

**Q447 — Scenario.** `PolynomialFeatures(degree=2)` is applied to 5 features. How many features result (including bias term)?

- A) 10
- B) 15
- C) 21 — formula: 1 + n + n(n+1)/2 = 1 + 5 + 15 = 21 features
- D) 25

**Answer: C**

---

**Q448 — Scenario.** IoT sensor generates 1 reading per millisecond. Training on every raw millisecond reading is impractical. What preprocessing solves this?

- A) Remove 90% of data randomly
- B) Rolling window aggregations (mean, std, min, max over 1-second windows) — reduces dimensionality while capturing temporal patterns relevant to failure prediction
- C) Normalize the readings
- D) Apply PCA to the raw readings

**Answer: B**

---

**Q449 — Scenario.** `df.isnull().sum()` shows 60% of `"Last_Login_Date"` values are missing. Best handling strategy?

- A) Drop the column — too many missing values
- B) Impute with mean
- C) Investigate missingness — 60% missing may be informative (users who never logged in); create a binary indicator feature `"Has_Login_History"` and decide based on whether the 40% has predictive value
- D) Fill all missing with today's date

**Answer: C**

---

**Q450 — Scenario.** You want to compare if two models have statistically significantly different performance across 10 cross-validation folds. Most appropriate test?

- A) T-test on a single test set
- B) Paired t-test or Wilcoxon signed-rank test on the 10 paired fold scores — comparing fold-by-fold performance accounts for data correlation
- C) Chi-squared test
- D) ANOVA across all folds independently

**Answer: B**

---

**Q451 — Scenario.** User clickstream data has variable-length sequences of page visits before purchasing or leaving. Which model handles variable-length sequential input most naturally?

- A) Random Forest on flattened sequences
- B) Logistic Regression on first 10 clicks only
- C) Recurrent Neural Network (RNN) or LSTM — designed to process variable-length sequences while maintaining temporal context
- D) K-Means on average session length

**Answer: C**

---

**Q452 — Scenario.** `model.predict(X_test)` returns 0s and 1s. A new requirement needs prediction probabilities. What do you call instead?

- A) `model.predict(X_test, proba=True)`
- B) `model.score(X_test, y_test)`
- C) `model.predict_proba(X_test)` — returns probability estimates for each class; use `[:, 1]` to extract positive class probability
- D) `model.decision_function(X_test)`

**Answer: C**

---

**Q453 — Scenario.** After fitting Lasso Regression, 7 out of 10 feature coefficients become exactly 0. What has Lasso done?

- A) Caused underfitting by removing too many features
- B) Performed automatic feature selection — Lasso's L1 penalty drives irrelevant feature coefficients to exactly zero, selecting only the 3 most predictive features
- C) Overfit to the training data
- D) Applied PCA internally

**Answer: B**

---

**Q454 — Scenario.** A production ML model suddenly gives very different predictions for inputs it previously handled well. No code changes. Most likely cause?

- A) A hardware failure
- B) Data drift — the statistical distribution of incoming data has shifted (new demographics, seasonal patterns, external events); requires monitoring pipelines and retraining triggers
- C) The model was overfit
- D) A random seed changed

**Answer: B**

---

**Q455 — Scenario.** You are building an end-to-end pipeline for predicting employee attrition. What is the correct order of steps?

- A) Model training -> EDA -> Data collection -> Feature engineering -> Deployment
- B) Deployment -> Data collection -> EDA -> Model training -> Feature engineering
- C) Data collection -> EDA -> Feature engineering -> Model training and evaluation -> Deployment and monitoring
- D) Feature engineering -> Data collection -> EDA -> Deployment -> Model training

**Answer: C**

---

## ANSWER KEY — SECTION 11 (Q356–Q455)

| Q | A | Q | A | Q | A | Q | A | Q | A |
|---|---|---|---|---|---|---|---|---|---|
| 356 | B | 357 | C | 358 | B | 359 | C | 360 | B |
| 361 | B | 362 | B | 363 | B | 364 | C | 365 | B |
| 366 | B | 367 | C | 368 | B | 369 | B | 370 | C |
| 371 | C | 372 | B | 373 | B | 374 | B | 375 | B |
| 376 | B | 377 | C | 378 | B | 379 | B | 380 | B |
| 381 | B | 382 | B | 383 | B | 384 | C | 385 | C |
| 386 | B | 387 | C | 388 | B | 389 | C | 390 | B |
| 391 | B | 392 | C | 393 | B | 394 | B | 395 | B |
| 396 | B | 397 | B | 398 | B | 399 | B | 400 | B |
| 401 | C | 402 | B | 403 | B | 404 | B | 405 | C |
| 406 | B | 407 | B | 408 | B | 409 | B | 410 | B |
| 411 | C | 412 | B | 413 | C | 414 | B | 415 | B |
| 416 | B | 417 | D | 418 | B | 419 | B | 420 | C |
| 421 | B | 422 | B | 423 | C | 424 | C | 425 | B |
| 426 | B | 427 | B | 428 | B | 429 | B | 430 | B |
| 431 | B | 432 | C | 433 | C | 434 | B | 435 | B |
| 436 | B | 437 | B | 438 | B | 439 | B | 440 | C |
| 441 | C | 442 | B | 443 | B | 444 | B | 445 | B |
| 446 | B | 447 | C | 448 | B | 449 | C | 450 | B |
| 451 | C | 452 | C | 453 | B | 454 | B | 455 | C |

---

*Section 11 — 100 Advanced Scenario MCQs | Q356–Q455 | Superior University BSAI*
