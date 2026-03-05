# Sentimental Analysis Using Amazon Reviews

## 📌 Project Overview
Sentiment analysis is the process of identifying feelings and emotions expressed in words through Artificial Intelligence. In business, this empowers companies to spot negative or positive sentiments about their products or services with precision and take necessary steps to address those areas. 

This project applies Natural Language Processing (NLP) techniques and Machine Learning to analyze and classify customer sentiment from Amazon product reviews. 

## 🎯 Business Problem
This dataset contains product reviews and metadata from Amazon for the product with the most comments in the electronics category. The primary aim of this notebook is to accurately classify the positive and negative reviews of the customers and build a robust supervised learning model capable of polarizing large amounts of incoming reviews.

## 🗄️ Dataset
* **Source:** `amazon_reviews.csv` 
* **Details:** Contains 4,915 electronic product reviews.
* **Key Features:**
  * `reviewText`: The raw customer feedback and review.
  * `overall`: The star rating given by the customer.
  * `summary`: A brief summary of the review.

## 🛠️ Tech Stack & Libraries
This project is built using Python and relies on the following libraries for data processing, NLP, and machine learning:
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`, `wordcloud`, `PIL`
* **Natural Language Processing (NLP):** * `nltk` (WordNetLemmatizer, Stopwords, SentimentIntensityAnalyzer)
  * `spacy`
  * `textblob`
* **Machine Learning:** `scikit-learn`
  * `RandomForestClassifier`
  * `LogisticRegression`
  * Evaluation Metrics: `classification_report`, `roc_auc_score`, `accuracy_score`, `roc_curve`

## ⚙️ Methodology Pipeline
1. **Exploratory Data Analysis (EDA):** Understanding the distribution of reviews and identifying frequent word patterns.
2. **Text Preprocessing:** Cleaning the raw `reviewText` by removing noise, applying tokenization, extracting root words using Lemmatization, and removing stopwords.
3. **Sentiment Polarity Scoring:** Utilizing tools like NLTK's `SentimentIntensityAnalyzer` and `TextBlob` to gauge the inherent sentiment of the text.
4. **Model Building & Training:** Training supervised learning models (`RandomForestClassifier` and `LogisticRegression`) to automatically classify review sentiment.
5. **Model Evaluation:** Testing the models against unseen data using Accuracy and ROC-AUC scores.

## 🚀 How to Run the Notebook

### Prerequisites
Ensure you have Python 3.8+ installed along with Jupyter Notebook or JupyterLab.

### Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/nejood/Sentimental-Analysis-Using-Amazon-Reviews.git](https://github.com/nejood/Sentimental-Analysis-Using-Amazon-Reviews.git)
   cd Sentimental-Analysis-Using-Amazon-Reviews
