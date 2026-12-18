# Women's Apparel Customer Sentiment Analysis

## Table Content

## Project Overview
## Business Objective
## Key Performance Indicators
## Dataset
## Technology Stack
## Project Workflow
## Exploratory Data Analysis
## Sentiment Distribution
## Recommendations
## Future Scope
## Author & Contact 


## Project Overview


This project analyzes customer reviews for women's apparel to understand overall customer sentiment, review characteristics, product/department performance, ratings, and frequently discussed product attributes.

The project combines **Exploratory Data Analysis (EDA), Natural Language Processing (NLP), TF-IDF feature extraction, and Machine Learning** to classify customer reviews as **Positive** or **Negative**.

A lightweight prediction feature is also included to classify new customer reviews using the trained model.

---

## Business Objective

The primary objectives of this project are to:

- Measure the distribution of positive and negative customer reviews.
- Understand customer satisfaction through ratings and recommendations.
- Identify product attributes associated with positive and negative feedback.
- Compare different machine-learning models for sentiment classification.
- Identify potential causes of customer dissatisfaction.
- Build a reusable prediction function for new customer reviews.

---

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Sales / Records reported | 23,486 |
| Positive Reviews | 81.8% |
| Negative Reviews | 18.2% |
| Average Customer Rating | 4.18 |
| Most Frequent Review Words | Dress, Love |

## Dataset

The analysis uses a **Women's Apparel customer review dataset** containing information such as:
- Customer name
- division name
- department name 
- Customer review text
- Customer ratingx
- Recommendation information
- Department/category attributes
- Product/class information

The cleaned review data is used for both exploratory analysis and machine-learning sentiment classification.

---

## Technology Stack

### Programming & Data Analysis
- Python
- Pandas
- NumPy

### Data Visualization
- Matplotlib
- Seaborn

### Natural Language Processing
- NLP
- Text cleaning and preprocessing
- Stop-word removal
- Punctuation removal
- Link and emoji removal
- Count Vectorization
- TF-IDF Vectorization

### Machine Learning
- Scikit-learn
- Multinomial Naive Bayes
- Logistic Regression
- Random Forest
- Linear SVM

### Model Evaluation
- Accuracy
- Precision
- Recall
- F1-score
- Cross-validation
- Confusion Matrix
- ROC Curve
- ROC-AUC

---

## Project Workflow

```text
Raw Customer Reviews
        |
        v
Data Collection
        |
        v
Data Cleaning & Transformation
        |
        v
Exploratory Data Analysis
        |
        v
Text Preprocessing
        |
        v
Feature Extraction
(Count Vectorization / TF-IDF)
        |
        v
Train Machine Learning Models
        |
        v
Hyperparameter Tuning
        |
        v
Model Evaluation
        |
        v
Model Comparison
        |
        v
Error Analysis
        |
        v
New Review Prediction
```

---

## Research Methodology

### 1. Data Collection

The project uses women's apparel customer review data containing review text, rating, recommendation information, and product-category attributes.

### 2. Data Cleaning

The dataset is cleaned and transformed before performing exploratory analysis and machine-learning modeling.

### 3. Text Preprocessing

Customer review text is prepared for NLP by removing unnecessary textual elements, including:

- Punctuation
- Stop words
- Links
- Emojis

The cleaned text is then converted into a format suitable for machine-learning algorithms.

### 4. Feature Extraction

Two text-vectorization approaches are considered:

- Count Vectorization
- TF-IDF Vectorization

TF-IDF is used as the primary feature representation for the reported model.

### 5. Model Training

Four classification algorithms are compared:

1. Multinomial Naive Bayes
2. Logistic Regression
3. Random Forest
4. Linear SVM

### 6. Hyperparameter Tuning

Hyperparameter tuning is performed to identify a stronger model configuration. The report identifies **alpha = 1.0** as the best reported parameter in the tuning process, with approximately **88% validation accuracy**.

### 7. Model Evaluation

Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Cross-validation
- Confusion Matrix
- ROC-AUC

The reported ROC-AUC is **0.91**.

---

# Exploratory Data Analysis

## Sentiment Distribution

The dataset contains a substantially larger proportion of positive reviews than negative reviews:

- **Positive: 81.8%**
- **Negative: 18.2%**

This indicates generally favorable customer feedback, while the smaller negative segment provides an opportunity to investigate recurring customer problems.

---

## Review Length Analysis

Review lengths vary considerably.

Important observations include:

- Many reviews extend to approximately 500 units in the visualization.
- A notable group of reviews falls within the 200–300 range.
- Positive reviews are more frequent across the analyzed review-length ranges.
- Both positive and negative reviews occur among shorter reviews.

Review length can therefore provide additional context about how customers describe their product experience.

---

## Department-Level Sentiment

### Tops
- High volume of both positive and negative reviews.
- The large volume may reflect demand, broad product coverage, or customer experience.

### Jackets & Trends
- Predominantly positive reviews are observed.
- Negative feedback is still present and can be investigated further.

### Bottoms
- Comparatively higher share of negative reviews.
- This department should be monitored for recurring customer concerns.

---

## Average Rating by Department

The report identifies the following patterns:

- **Bottoms, Jackets, and Intimates:** approximately 4.26–4.29 average rating.
- **Dresses and Tops:** approximately 4.14–4.16.
- **Trends:** approximately 3.86, the lowest reported department average.

These differences provide useful direction for department-level customer-experience analysis.

---

## Ratings & Recommendations

The analysis shows a strong relationship between customer ratings and recommendations:

- Customers giving **4–5 star ratings** are substantially more likely to recommend the product.
- Customers giving **1–3 star ratings** are generally less likely to recommend it.
- Some outliers suggest that recommendation decisions may also involve perceived value, brand loyalty, and individual expectations.

---

# Customer Feedback Analysis

## Positive Review Keywords

Frequently occurring positive-review terms include:

- Dress
- Love
- Top
- Fit
- Fabric
- Look
- Color
- Perfect
- Comfortable
- Flattering
- Great
- Quality

The positive feedback primarily highlights:

- Fit
- Comfort
- Fabric quality
- Product appearance
- Design
- Overall product quality

---

## Negative Review Keywords

Important negative-review terms include:

- Fit
- Size
- Small
- Large
- Tight
- Short
- Boxy
- Fabric
- Material
- Quality
- Return
- Returned
- Look
- Style
- Design

The analysis indicates that common dissatisfaction areas include:

- Sizing and fit
- Fabric/material quality
- Product durability
- Difference between online presentation and received product
- Product returns

An important NLP observation is that words such as **"love"** can occur in negative reviews in contexts such as expressing disappointment despite liking the design. This demonstrates why contextual text classification is important.

---

# Machine Learning Model Comparison

The report compares four machine-learning classifiers.

| Model | Accuracy | Precision | Recall | F1 / CV Information |
|---|---:|---:|---:|---|
| Multinomial Naive Bayes | 88.43% | 91.83% | — | CV ≈ 82% |
| Logistic Regression | ~88.66% | 89.79% | 97.17% | F1 ≈ 93.33% |
| Linear SVM | **88.71%** | **91.16%** | **95.42%** | F1 ≈ 93.24%; CV ≈ 88.13% |
| Random Forest | ~84.16% | 83.99% | 99.60% | F1 ≈ 91.13% |

---

# Selected Model: Linear SVM

The report identifies **Linear SVM with TF-IDF features** as the primary model.

Reported performance includes:

- Accuracy: **88.71%**
- Precision: **91.16%**
- Recall: **95.42%**
- F1-score: **93.24%**
- Cross-validation score: **88.13%**
- ROC-AUC: **0.91**

The model is used to classify new customer reviews into Positive or Negative sentiment.

---

# Confusion Matrix

The reported confusion matrix contains:

| Actual / Predicted | Positive | Negative |
|---|---:|---:|
| Positive | 3,066 | 147 |
| Negative | 297 | 423 |

This indicates:

- 3,066 positive reviews were correctly classified.
- 423 negative reviews were correctly classified.
- 297 negative reviews were classified as positive.
- 147 positive reviews were classified as negative.

The results show stronger classification performance for the positive class, while the smaller negative class remains an important area for improvement.

---

# ROC-AUC Analysis

The reported ROC-AUC is **0.91**.

The ROC curve evaluates the ability of the model to distinguish between Positive and Negative reviews across classification thresholds.

The curve remains well above the random-classifier reference line, indicating strong reported discriminative performance.

Further validation on an independent test set is recommended to assess generalization.

---

# Error Analysis

Error analysis is used to inspect model predictions and understand classification behavior.

The displayed examples in the report were correctly classified as positive/recommended. These examples therefore represent **True Positives rather than model errors**.

The confusion matrix provides the primary quantitative view of classification errors, particularly the negative reviews incorrectly classified as positive.

---

# New Customer Review Prediction

A lightweight inference function is implemented to process new reviews.

The prediction workflow is:

```text
New Customer Review
        |
        v
Text Cleaning
        |
        v
TF-IDF Transformation
        |
        v
Trained Linear SVM
        |
        v
Positive / Negative Prediction
```

Example output format:

```text
Review: "The fabric is soft and the dress fits perfectly."

Prediction: 😊 Positive (Recommended)
```

The project also includes a Logistic Regression inference approach that can return a confidence score through `predict_proba`.

---

# Key Business Insights

### Customer Satisfaction
The high proportion of positive reviews indicates generally favorable customer feedback.

### Fit & Sizing
Fit and sizing repeatedly appear in negative feedback, making them important areas for customer-experience investigation.

### Fabric & Quality
Fabric, material, and quality are frequently discussed in both positive and negative reviews, suggesting that material quality has a strong relationship with customer perception.

### Product Appearance
Customers frequently discuss design, color, style, look, and appearance.

### Department Opportunity
The reported average rating for Trends is lower than the other departments and can be investigated further.

### Returns
References to returns and returning products suggest that dissatisfaction around fit, quality, or product appearance may contribute to returns.

---

# Recommendations

Based on the analysis:

1. Investigate recurring **fit and sizing issues**.
2. Analyze negative reviews by product and department.
3. Monitor **fabric/material quality** complaints.
4. Compare product images/descriptions with customer expectations.
5. Track negative-review themes alongside return behavior.
6. Continue monitoring department-level ratings and sentiment.
7. Improve minority-class detection for negative reviews in future model iterations.

---

# Future Scope

The report identifies several possible improvements:

### 1. Class Imbalance Handling

Potential approaches include:

- `class_weight='balanced'`
- Oversampling
- SMOTE
- Threshold tuning

These methods may improve negative-class recall.

### 2. N-gram Features

Adding bigrams and trigrams could improve recognition of contextual phrases.

For example:

```text
"love the fabric"
"fit was off"
"too small"
"very comfortable"
```

### 3. Contextual Embeddings

A future version could explore contextual embedding approaches such as transformer-based sentence encoders.

These approaches may better capture contrastive statements such as:

```text
"I love the fabric but the fit was off."
```

### 4. Production Deployment

The prediction function can be wrapped behind:

- REST API
- Batch scoring pipeline
- Web application
- Customer-feedback monitoring system

---

# Project Structure

A recommended repository structure is:

```text
womens-apparel-sentiment-analysis/
│
├── data/
│   └── Women_Dresses_Reviews_Dataset.csv
│
├── notebooks/
│   └── sentiment_analysis.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── feature_extraction.py
│   ├── model_training.py
│   └── prediction.py
│
├── models/
│   └── trained_model/
│
├── reports/
│   └── Professional_Sentiment_Analysis_Report.pdf
│
├── requirements.txt
└── README.md
```

---

# Installation

Clone the repository:

```bash
git clone <your-repository-url>
cd womens-apparel-sentiment-analysis
```

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn nltk jupyter
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open the project notebook and run the analysis sequentially.

---

# Example Prediction

```python
review = "I love the dress. The fabric is soft and the fit is perfect."

prediction = predict_customer_review(review)

print(prediction)
```

Expected format:

```text
😊 Positive (Recommended)
```

---

# Project Outcome

This project demonstrates an end-to-end **NLP and Machine Learning sentiment-analysis workflow**:

**Data → Cleaning → EDA → NLP Preprocessing → TF-IDF → Model Training → Hyperparameter Tuning → Evaluation → Error Analysis → Prediction**

It combines technical machine-learning skills with business-oriented customer-feedback analysis to identify both **what customers like** and **where customer dissatisfaction occurs**.

---

## Skills Demonstrated

- Python
- Pandas
- NumPy
- Exploratory Data Analysis
- Data Cleaning
- Natural Language Processing
- Text Preprocessing
- Feature Engineering
- TF-IDF
- Count Vectorization
- Machine Learning
- Classification
- Hyperparameter Tuning
- Model Evaluation
- Confusion Matrix
- ROC-AUC
- Error Analysis
- Business Insights
- Customer Sentiment Analysis

---

## Author & Contact

**Mohan Saini**
**Data Analysis
**Email mohan1486saini@gmail.com
 [Linkedin] (https://www.linkedin.com/in/mohan-saini-69727828b/)
