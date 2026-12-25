# Spam Detection

A small web app that tells spam from normal messages. Paste an email or text message, press **Predict**, and it answers "Spam" or "Not Spam".

## Run it

```bash
git clone https://github.com/lakshyaIsCool/spam-detection.git
cd spam-detection
pip install streamlit nltk scikit-learn
python -m nltk.downloader punkt_tab stopwords
streamlit run app.py
```

The trained model is included, so there is nothing to train first.

## How it works

1. The message is put in lower case and split into words.
2. Punctuation and common words such as "the" are removed, and the rest are cut to their stems.
3. TF-IDF turns the words into numbers, using the 3,000 most common words.
4. A Multinomial Naive Bayes model decides.

## Results

The data has 5,572 labelled messages, or 5,169 after removing duplicates. One fifth (1,034 messages) was kept aside for testing.

| Model | Accuracy | Precision |
|---|---|---|
| Multinomial Naive Bayes (used in the app) | 97.1% | 100% |
| Bernoulli Naive Bayes | 98.4% | 99.2% |
| Gaussian Naive Bayes | 87.3% | 51.6% |

The app uses the model with the best precision, because marking a real message as spam is worse than missing some spam. In the test it marked no normal message as spam, and it found 108 of the 138 spam messages (78%).

The notebook also tries other models, including SVC, random forest and a voting classifier.

## Files

| File | Purpose |
|---|---|
| `app.py` | The web app |
| `sms-detection.ipynb` | Data cleaning, charts, training and comparison of the models |
| `model.pkl`, `vectorizer.pkl` | The trained model and the TF-IDF vectorizer |

The notebook reads the messages from `spam.csv`, which is not in this repository.
