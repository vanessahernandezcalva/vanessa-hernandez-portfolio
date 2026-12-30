# Stock Market News Sentiment Analysis

**In one sentence:** A classifier that labels stock news articles Positive, Neutral, or Negative, so financial analysts can read market sentiment faster and make more informed decisions.

| | |
|---|---|
| **Type** | Course project — UT Austin Post Graduate Program in Generative AI for Business Applications |
| **Course** | Generative AI Foundations |
| **Result** | 60 / 60 |
| **Tools** | pandas · scikit-learn · Word2Vec (gensim) · Sentence Transformers · TensorFlow / Keras · Random Forest · Neural Networks |
| **Built in** | Visual Studio Code / Google Colab |

## The problem
Analysts cannot read every news article about a stock. An automated first pass — is this news positive, neutral, or negative for the company? — turns a pile of articles into a signal they can act on.

## What I built
- Worked with **Stock News.csv — 418 rows of news articles about a NASDAQ-listed company, Jan–Apr 2019**
- **Exploratory data analysis and preprocessing** of the article text and sentiment labels
- A **time-based 80/20 train/test split** (train on the past, test on the future — no leaking tomorrow's news into training)
- Two ways of turning text into numbers: **Word2Vec embeddings** and **Sentence Transformer embeddings**
- Two model families compared head-to-head: **Random Forest** and a **Neural Network**, evaluated mainly on **weighted F1-score**

## Result
Scored **60/60**. Best model: **Neural Network + Sentence Transformer embeddings — accuracy 0.789, weighted F1 0.785**.

An honest finding worth keeping: both Random Forest models hit a **training F1 of 1.0** — a classic sign of overfitting. Reporting that, instead of only reporting the best score, is part of doing analysis properly.

*Note on accuracy: this project is stock-market news only. It does not use Netflix reviews, DistilBERT, LSTM, or Streamlit — do not describe it that way.*

## What I learned
- The embedding choice mattered as much as the model choice — how you represent the text decides what the model can learn
- A perfect training score is a warning, not a win
- A time-based split is the honest way to test on news data, even though it usually gives a lower score than a random split

## What I would do next
- Test on a larger, more recent news set and check whether the model's edge holds up
- Add a simple analyst-facing summary: sentiment trend by week, with the articles driving it

## Files to add here before publishing
- [ ] Cleaned notebook or `.py` file — **no API keys anywhere in the file or its history**
- [ ] Chart of model comparison (accuracy / weighted F1 by model + embedding)
- [ ] Screenshot of example articles with predicted vs. actual sentiment
