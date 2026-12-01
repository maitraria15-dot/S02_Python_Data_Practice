1. First load the data.
2. Then see the shape, size, column names, data types, fill rate in each col, the count of nan values.
3. See which columns are numerical and categorical.
4. See the distributions of numerical cols and frequency and unique counts of categorical column.
5. Start data engineering - fix the datatypes, datecolumn, extract, month , quarter ,year.
6. Learn groupby() and merge() and concat()
7. for strings - split(), strip(), upper(), lower(), title(), re.sub(), replace(), join(), concat(), 
8. for function - lambda(), def, map(), apply(), join()
9. slicig - iloc, loc,
10. how to do filtering.
11. how to get rows matching a particular word.
12. ranking, orderby in python.
15. Duplicate rows
16. How to convert nan values to zero
17. How to drop nan values
18. What is shallow copy and deep copy
19. drop_duplicate(), duplicated()
20. sort_values()

* Data Loading
  *Loading data from CSV, Excel, SQL databases, APIs, or other sources
* Data Quality Checks - (Check if the data is complete, valid, consistent, and reliable)
  * Shape, columns names, data types
  * Missing values: isnull().sum()
  * Duplicates: duplicated().sum()
  * Unique values, invalid values, unexpected categories
  * Data range and business-rule validation
* Exploratory Data Analysis (EDA)
  * Descriptive statistics: describe()
  * Frequency analysis: value_counts()
  * Distribution and skewness
  * Outlier analysis using boxplots and IQR
  * Correlation analysis -- how to do correlation analysis?
  * Univariate, bivariate, and multivariate analysis -- How to do all of these three?
  * Target variable distribution and class imbalance -- is class imbalance only look for target variable?
* Define the metrics for which model is getting optimized -- how to do this?
* **Feature Engineering:**
  * Create meaningful predictors and select useful features.
  * Data Imputation:
    * Mean imputation: Use when a numerical feature is reasonably symmetric and extreme values are not a major concern. Eg: filling a small number of missing values in a roughly symmetric measurement
    * Median imputation: Often preferable for numerical data with skewness or outliers because the median is less sensitive to extreme values. Eg. customer income or loan amount with a long right tail.

  * Derived columns, ratios, aggregates, interaction terms
  * Date-based featres and customer beaviour features
  * Domain-specific features
  * Remove irrelevant or redundant features -- How to do this?
  * Correlation checks and features importance -- How to do this?
  * Methods such as RFE. or redundant features -- Recursive Feature Elimination. repeatedly trains a model, removes the least important features, and repeats the process until a specified number of features remains.
* **Data Pre-processing:**
  * Missing values: mean, median, mode, constant, or more advanced imputation
  * Categorical encoding: one-hot encoding, ordinal encoding -- is ordinal and level encoding the same thing?
    * label encoding - assign an integer to each category, commonly used for target labels. eg: No = 0, Yes = 1
    * Ordinal encoding - Assign values that reflect a meaningful order among input categories. Eg: low =1, medium = 2, high = 3
    * One-hot encoding - Create a separate binary column for each category. eg: city-delhi, city_mumbai, city_pune
      * Use ordinal encoding when the categories have a genuine order. For nominal categories, one-hot encoding is often a suitable starting point. Label encoding is commonly used for classification targets, scikit-learn's labelEncoder is intended for target labels
  * Skewness correction: Skewness describes asymmetry in a distribution.
    * Positive skew: a long right tail, a few values are much larger than most observations.
    * Negative skew: along left tail.
For example, customer income often has positive skew because a small number of customers earn substantially more than the majority.
       Common transformation:
       * log e.g np.log1p(x) -- compresses large positive values strongly, often useful for right- skewed, non-negative data
       * Square root e.g np.sqrt(x) -- compresses large values more gently than a log transformation
       * Box-Cox -- estimates a power transformation for strictly positive values 
         * Do not transform every skewed feature automatically. check if the transformation improves the model, helps satisfy model assumptions, or makes relationships easier to learn. Tree-based models often need less distributional transformation than linear models.
         * Also, skewness correction and scaling solve different problems; a log transformation changes the distribution's shape, whereas a scaler changes the feature's scale.
  * Outlier treatment: An outlier is an observation unusually far from the rest of the data. it might represent an error, a rare legitimate event, or an important risk case.
    * common methods:
     * validation and correction
     * IQR rule - flag values below or above 1st and 2nd quartiles respectively
     * Capping/ winsorization : Replace extreme values with chosen lower and upper bounds
     * Log transformation: Compress large positive values
     * Removal: Exclude observations only when justified, such as confirmed data errors.
  * Scaling:  Scaling changes the numerical range or distribution of features so that their magnitudes are more comparable. Eg:- Suppose income ranges from $100000 to $1000000 while age ranges from 18 to 75. Some algorithms can be influenced by these different scales.
    * StandardScaler, MinMaxScaler, RobustScaler
  * Class imbalance: class weights, undersampling, or SMOTE
    * Class weights: Assign ahigher penalty to mistakes on the minority class. For example, Logistic Regression supports class_weight = "balanced". It adjusts class weights inversely to their frequencies in the training labels.Advantage: retains all training observation.
    * Undersampling: Reduce the number of observations in the majority class. Example: reduce the number of non-defaulters to make the training classes more balanced.
    Advantage: faster training and less dominance by the majority class. Risk: valuable information may be discarded.
    * SMOTE - Synthetic Minority Over-sampling Technique
      * Generates synthetic minority-class examples by interpolating between minority class observations and their nearest neighbours.
      * Advantage: increases minority-class representation without simply duplicating every observation. Risk: synthetic examples may be unrelaistic or overlap with other classes.
* **PCA** 
  * PCA stands for Principal Component Analysis: It is a dimensionality reduction technique that transforms a large set of potentially correlated numerical features into smaller set of new features called principal components.
     * Imagine you have these customer features:
       * Annual income
       * Monthly income
       * Total debt
       * Monthly loan payment
       * Credit utilization
        * Some features may carry overlapping information. PCA tries to capture as much of the variation in the original data as possible using fewer components. For eaxmple PC! might combine income, debt, and payment variables into a direction that captures a large portion of the dataset's variation.
* **Split the data into training and test data sets:**
* **Model selection:**
* **Initial Model Evaluation**
  * Classififcation: precision, recall, F1-score, ROC-Aoc
  * Regression: MAE, RMSE,R2
  * Compare training and validation scores to diagnose overfitting and underfitting.
* **Model validation:**
  * Model validation assesses whether the model is learning meaningful patterns or merely memorizing the training data.
  * **Overfitting**
    * Training performance is very good, validation performance is poor.
      * The model learns noise or overly specific patterns.
       * Example: training accuracy = 99%, validation accuracy = 82%
        * Potential remedies: simplify the model, regularize, reduce leakage and overly complex features, collect more data, or use cross-validation.
 * **Underfitting**
   * Both training and validation performance are poor
     * The model may be too simple or fail to capture important patterns.
      * Potential remedies: engineer better features, use a more sutable model, reduce excessive regularization, or improve data quality.
 * **Good Generalization**
   * Training and validation performance are both satisfactory, with an acceptable gap.
    * The model learns useful patterns that transfer reasonably well to unseen observations.
* **Cross Validation**
  * Kfold
  * StratifiedKFold
  * Cross_val_score()
  * cross_validate()
    * For examle , 5 fold cross-validation trains and validates the model across five different folds. preprocessing should be included in a pipeline leakage.
* **Hyperparameter Tuning**
  * Find the best model configuration
    * GridSearchCV: systematically tests specified combinations
    * RandomizedSearchCv: samples combinations from specified distributions
    * Optimize a suitable metric such as recall, F1-score, ROc-AUC or RMSE

* **What is data leakage:**
  * Data leakage occurs when information that would not legitimately be available to the model at prediction time influence model training or evaluation. 
   * eg: Consider a bank building a model to predict if a borrower will default at the time of loan approval. 
   * Suppose the dataset includes a column is used to predict default at loan approval,the model has access to future information. That is target leakage.

* **What is data drift**
  * Data drift is a change in the characteristics of data over time compared with data the model was trained on.
    * Eg: Imagine you built a loan-default model usng customers from 2024. In 2026, interest rates rise, customer demographics change, and more borrowers have variable-rate loans. The new incoming data may look different from the training data. A model that performed well previously may no longer perform as expected.

### **Statistics**
 * **Descriptive**
   * Mean, Median, Mode -- These shows the distribution of data
     * When Mean > Median -- data is positively skewed
     * When Mean < Median -- data is negatively skewed
     * When Mean = Median = Mode -- its a normal distribution and its std = 1 and variance = 1.
     * Properties of standard deviation
       * 68% of the data fall with 1 standard deviation of the mean (std +_ 1 variance)
       * 95% of the data falls within 2 standard deviations of mean (std +- 2 variance)
       * 99.7% of the data falls within 3 standard deviations of the mean (std +- 3 variance)

 * **Z Score**
   * A Z-score measures how many standard deviations a specific data point is away from the mean of a dataset. It is a way to standardize different types of data so they can be directly compared.
   * **How to Interpret a Z -Score**
    * The value of a Z-score: The data point is above (greater than) the mean (e.g. a Z- score of +1.5 means the value is 1.5 standard deviations above average)
    * **Negative Z -score** 
     * The data point is below (less than) the mean. (e.g a Z-score of -2.0 means the value is 2 standard deviations below avaerage)
    * **Z-score of 0:**
     * z- score of 0: the data point is exactly equal to the mean.

 * **Inferential statistics**
  * it is a branch of statistics that uses data from a sample to make predictions, generalizations, or decisions about a larger population. Instead of just describing the data you have, it allows you to draw conclusions and test hypotheses about data you cannot directly measure.
  * The two main types of inferential statistics are estimation and hypothesis testing:
   * **Estimation**
    * Point Estimation: Uses a single value calculated from sample data (like the sample mean) to serve as the best guess for an unknown population parameter.
    * Interval Estimation (Confidence Intervals): Creates a range of values within which the true population parameter is expected to fall, along with a specific probability or confidence level

**Hypothesis tesing**
 * Parametric Tests: Statistical tests (like T-tests and ANOVA) that make strict assumptions about the underlying population parameters, usually requiring the data to foloow a normal distribution
 * Non-Parametric Tests: Alternative statistical tests (like the Mann-Whitney U test or Chi-Square test) used when data does not meet the assumptions of a normal distribution or involves ordinal/norminal data

### **Log**

* To understand a log, think of it as a counting machine for multiplications.It tells you exactly how many times you need to multiply a base number by itself to reach a specific target number.
  * Example 1: Finding log 10 (100)
    * The Questions: How many tens do you multiply tgether to get 100?
    * The Math: 10 X 10 = 100(which is 10**2)
    * The Answer: log 10 (100) = 2
  * Example 2: Finding log 10 (1000)
    * THe Question: How many tens do you multiply together to get 1000?
    * The Math: 10 x 10 x 10 = 1000 (which is 10**3)
    * The Answer: log 10 (1000) = 3
  * Example 3: Finding log 2 (8)(Base 2)
    * The Question: How many twos do you multiply together to get 8?
    * The Math: 2 x 2 x 2 = 8(which is 2**3)
    * the Answer: log 2(8) =3
    
### **Real-World Application Examples**
  * Data Science (Salary vs. Spending):
    * If you plot the income of everyday citizens alongside billionaires like Elon Musk on a normal linear graph, the everyday citizens will all look like they make $0 because the billionaire's bar is so tall. Taking the log of the incomes squashes the graph so you can clearly see and comapre both groups at the same time.

### **Linear Regression**

Linear regression model is used where we want to predict continuous variable. Like sales numbers etc.
The formula of is called the cost function, which is the formula of a straight line. y= a + bx, where y is the target variable. 
 Here we try to find the best fit line with the following metrics.
 * Main Error Metrics (Lower is better)
   * Mean Absolute Error (MAE)
   * Mean Squared Error (MSE)
   * Root Mean Squared Error (RMSE)
 * Goodness of Fit Metrics (Higher is better)
   * R -squared : The proportion of the variance in the target variable that the model explains. It ranges from 0 to 1. (though it can be negative the model performs worse than a horizontal baseline)
   * Adjusted R- squared: A modified version of R2 that penalizes you for adding irrelevant features to the model. It only increase if a new feature actually improves the model more than expected by chance.

**What is Bias?**
* Bias is the error made by model when it is not able to learn the patterns, it is too simple.
* More Bias leads to underfitting where the model performs poorly on both training and test data.
* It is like trying to fit a straight line through data that clearly curves like a wave.

**What is Variance?**
* Variance happens when the model learns the noise and random fluctuations in the training data rather than the actual pattern.
* It leads to overfitting, where the model performs incredibly well on training data but fails completely on new test data.
* Analogy : memorising every exact question in a practice exam instead of learning the concepts, then failing the final exam.

**Hyper parameter tuning of regression model is called regularization**
* Ridge : 
  * it reduces the coefficients but not exactly 0. 
  * if you have many features that all contribute a small amount to the prediction, or when your features are highly correlated.
  * It keeps all features in the model, so it doesn't help with feature selection.

* Lasso:
  * It forces the coefficients of less important features to become exactly zero.
  * Best used when you have a lot of features and suspect only a few of them actually matter.
  * It acts as a built-in feature selection tool by completely eliminating irrelevant features.

### **Logistic regression**
* Logistic regression is used when we want to predict a categorical variable instead of a continuous one. 
* While linear regression uses a straight-line equation, logistic regression maps that straight line into a probability using the **Sigmoid function**

* **The Sigmoid Function**:
To force the output to be between 0 and 1, we pass the linear equation through the activation function: $$P(y=1|x) = \sigma(z) = \frac{1}{1 + e^{-z}}$$
where z is the standard linear regression formula:$$z = \beta_0 + \beta_1x_1 + \beta_2x_2 + \dots + \beta_nx_n$$
* **The Log-Odds (Logit) Form**
If you reaarange the sigmoid formula to isolate the liner equation, you get the Logit function, which represents the log of the odds of success:

* **The Cost Function(Log Loss/ Binary Cross-Entropy)**
We cannot use Mean Squared Error (MSE) here because the Sigmoid function turns the error curve into a wavy, non-convex shape with many local minimumns. Instead, we use **Log Loss**.
  * If the actual label y = 1 and the model predicts P =1, the loss is 0.
  * If the actual label y = 1 and the model predicts P =0, the loss goes to **infinity**

#### **Trick: Predicting 4 Outcomes**
Standard logistic regression is strictly binary (0 or 1). If you have 4 distinct outcomes (e.g., predicting if an image is a Cat, Dog, Bird or Fish), standard logistic regression fails.

To solve this, logistic regression adapts using one of two major strategies:
**Strategy 1: Multinomial Logistic Regression (THe Softmax Approach)**
Instead of the Sigmoid function, the model upgrades to the **Softmax function**
 * THe model computes a raw linear score (z) for all 4 classes.
 * THe Softmax function turns these scores into a probability distribution where all 4 probabilities add up to exactly 1.
 * How it works: it handles all 4 classes simultaneously in a single model. THe class with the highest probability wins.
**Strategy 2: Heuristic Splitting (One-vs_rest / One-vs-All)**
If you do not change the underlying binary algorithm, your machine learning library (like scikit-learn) will automatically split your 4-class problem into 4 separately binary mini-models:
 * Model 1: Cat vs. (Dog, Bird, Fish)
 * Model 2: Dog vs. (Cat, Bird, Fish)
 * Model 3: Bird vs (Cat, Dot, Fish)
 * Model 4: Fish vs. (Cat, Dog, Bird)
 * How it works: Each model runs independently and outputs its own probability. The final prediction goes to whichever model yields the highest confidence score.

### **The Logit Function**
The logit function is the mathematical link that allows logistic regression to map infinite real numbers into a clean probability between 0 and 1.
* In simple terms, the logit function is the logarithm of the odds of an event happening.
**Step-by-step mathematical Derivation**
To understand the logit function, it helps to build it from the ground up using three concepts: probability, odds, and log-odds.
1. Probability (P)
Probanility is the chance that event happens out of all possible outcomes. it is strictly bounded.
 * Range: Always between 0 and 1.
2. The Odds Ratio
odds represent the ratio of the probability that an event will happen to the probability that it will not happen.
 * Range Aways between 0 and positive infinity [(0,infity)]
 * Eg: If a horse has an 80% chance (P= 0.8) of winning, the odds are 0.8/0.2 = 4. We say the odds are 4 to 1
3. The Logit (Log odds)
because linear regression equations can output any number from negatively infinity to positively infinity([-infinity, +infinity])
To fix this, we take the natural logarithm (ln) of the odds. This is the Logit function
* Range: Unbounded, from neagtive infinity to positive infinity

### **Evaluation Metrics for Logistic Regression**
* **Accuracy:** The proportion of total correct predictions out of all samples.
$$\text{Accuracy} = \frac{TN + TP}{TN + TP + FN + FP}$$
 * **When to use**: Good for balanced datasets, but highly misleading if you have imbalanced classes (e.g., 99% legitimate emails vs 1% spam)
* **Precision:** Out of all instances the model predicted as positive, how many are actually positive?
$$\text{Precision} = \frac{TP}{TP + FP}$$
 * **When to use:** use this when the cost of a False Positive is high (e.g., classifying a safe email as spam or a healthy person as sick)
* **Recall(Sensitivity)** Out of all the actual positive instances in the dataset, how many did the model capture?
 $$\text{Recall} = \frac{TP}{TP + FN}$$
 * **When to use**: Use this when the cost of a False Negative is high (e.g., missing a cancer diagnosis or failing to flag a fraudulent credit card transaction)
* **F1-Score:** The harmonice mean of Precision and Recall. It gives a balanced measure of the both metrics in a single score.
$$\text{F1-Score} = 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}} = \frac{2TP}{2TP + FP + FN}$$
 * **When to use:** Best overall metric when working with imbalanced datasets 

### **Realistic Ideal Ranges by Context**
**High-Stakes Environments (Medical, Legal, Autonomous Vehicles)**
 * Target: o.95 to 0.99
 * Why: In medical diagnoses (e.g., cancer screening), missing a positive case(False Negative) can be fatal, so **Recall** must be prioritized as close to 1.0 humanly possible.

**Highly Complex or Noisy problems (Stock Market prediction, Fraud Detection)**
 * Taget: 0.60 to 0.75
 * Why: Because financial markets and sophisticated fraudsters constantly evolve, even a model with 65% Precision or Accuracy can be incredibly profitable and considered an excellent result.



