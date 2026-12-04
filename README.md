# spam-message-classification
Classifies SMS messages as spam or ham using TF-IDF and three machine learning models, with text analysis and word clouds.

## Data
SMS Spam Collection dataset from Kaggle: 5,576 text messages labeled ham or spam. After removing 403 duplicates, 5,173 unique messages remain (4,519 ham and 654 spam). Download it from Kaggle and save it as `spam.csv` in the same folder as the notebook.

## What it does
- Cleans the data (removes empty columns and duplicates, standardizes labels).
- Analyzes message length by characters, words and sentences, and shows word clouds for spam and ham.
- Prepares the text: lowercase, removes stop words and punctuation, stems words.
- Converts the text to TF-IDF features (3,000 features).
- Trains three models on 80% of the data and measures accuracy on the other 20%.

## Results
| Model | Accuracy |
|---|---|
| Naive Bayes | 97.7% |
| Random Forest | 97.6% |
| Logistic Regression | 96.0% |

## Tools
Python, Pandas, NumPy, Scikit-learn, NLTK, WordCloud, Matplotlib, Seaborn

## How to run
1. Put `spam.csv` in the same folder as the notebook.
2. Install: `pip install pandas numpy scikit-learn nltk wordcloud matplotlib seaborn`
3. Open the notebook in Jupyter and choose Restart and Run All. The notebook downloads the NLTK data it needs.
