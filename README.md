# Text Clustering with Word2Vec

Built for the **ENSAM Casablanca** Text Mining module.

We compared K-Means and hierarchical clustering on English SMS messages and Arabic tweets. Each document is represented by a TF-IDF weighted average of its Word2Vec vectors.

[Notebook](main.ipynb) · [Report](report/main.pdf) · [Slides](report/presentation.pptx)

## Results

K-Means produced clusters that matched the reference labels more closely on both datasets. The difference was larger for SMS spam detection than for tweet sentiment.

| Dataset       | K-Means ARI | Hierarchical ARI |
| ------------- | ----------: | ---------------: |
| English SMS   |      0.6001 |           0.4419 |
| Arabic tweets |      0.0581 |           0.0305 |

The adjusted Rand index (ARI) measures agreement with the reference labels. A score of 1 means perfect agreement, while 0 corresponds to chance.

## Quick Start

Run these commands in PowerShell from the project folder with Python 3.12 or 3.13.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install jupyterlab pandas numpy scipy matplotlib seaborn wordcloud scikit-learn gensim nltk
New-Item -ItemType Directory -Force figures | Out-Null
jupyter lab main.ipynb
```

Run the cells in order. NLTK downloads stop words and WordNet on first use. The Arabic word clouds use Arial on Windows. On other systems, set `arabic_font` to a font file that supports Arabic.

## Datasets

- **English SMS** · `spam.csv` contains 5,572 messages from the [Kaggle CSV](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset). Almeida and Hidalgo published the original [SMS Spam Collection](https://doi.org/10.24432/C5CC84) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Arabic tweets** · `arabic-tweets.csv` is a [modified subset](arabic-tweets.csv.license) of [Motaz Saad’s corpus](https://www.kaggle.com/datasets/mksaad/arabic-sentiment-twitter-corpus), distributed under [CDLA Sharing 1.0](https://cdla.dev/sharing-1-0/). We used 10,001 training rows per class and all test rows, for a total of 31,753 tweets.

---

<p align="center">Made with ❤️ by <a href="https://rabraghib.com/">Rabyâ RAGHIB</a> &amp; <a href="https://github.com/Hiba-20">Hiba HANI</a></p>
