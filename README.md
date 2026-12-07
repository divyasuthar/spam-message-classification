# Spam Message Classification

I trained models to tell spam text messages from normal ones (ham), and looked at how the two kinds of messages are different.

## Data
SMS Spam Collection dataset from Kaggle: 5,576 text messages labeled ham or spam. Download it from Kaggle and save it as `spam.csv` in the same folder as the notebook.
- I removed the empty columns.
- 403 messages were exact duplicates, so I removed them. That leaves 5,173 unique messages (4,519 ham and 654 spam). I did this so the same message could not end up in both the training and the test data.
- Some labels were written "Spam" and others "spam". I made them all the same.

## What I did
- Looked at message length in characters, words and sentences, and made word clouds for spam and ham.
- Cleaned the text: lowercase, removed stop words and punctuation, and stemmed the words.
- Turned the text into numbers with TF-IDF (3,000 features).
- Trained three models on 80% of the data and measured accuracy on the other 20%.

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
