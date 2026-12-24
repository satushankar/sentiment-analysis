<p align="center">
  <img src="_assets/banner.svg" alt="Sentiment Analysis: TF-IDF and Logistic Regression, 81.8% accuracy" width="100%">
</p>

# Sentiment Analysis

Is a short review positive or negative? This is my first machine learning project. I train a classic text classifier on 3,000 real reviews from Amazon, Yelp and IMDB, check where it goes wrong, and then compare it with a large language model on the same sentences.

**Open the notebook:** [02_notebooks/sentiment_analysis.ipynb](02_notebooks/sentiment_analysis.ipynb)

## How it works

```mermaid
flowchart LR
    A[3,000 labelled reviews] --> B[80/20 split]
    B --> C[TF-IDF<br/>text to numbers]
    C --> D[Logistic Regression]
    D --> E[Evaluate on 600<br/>unseen reviews]
    E --> F[Compare with an LLM]
```

1. **Data:** 1,000 reviews each from Amazon, Yelp and IMDB. Exactly half are positive.
2. **TF-IDF** gives every word (and word pair) a score: high when it is frequent in this review but rare in the others.
3. **Logistic Regression** learns one weight per word. Words like "great" push toward positive, words like "worst" push toward negative.
4. The model stores those weights, not the reviews.

## Results

Accuracy on 600 test reviews: **81.8%**. Precision and recall are both about 0.82 for each class, so the model is not biased to one side.

<p align="center">
  <img src="03_results/figures/confusion_matrix.png" alt="Confusion matrix" width="420">
</p>

Where it fails: sarcasm, negation ("not good") and rare words. A bag-of-words model sees "good" and does not understand the "not" in front of it.

| Sentence | Prediction | Chance of positive |
|---|---|---|
| This phone is amazing, I love it! | positive | 0.84 |
| Worst service ever. Never coming back. | negative | 0.18 |
| The movie was not good. | negative | 0.23 |
| It was okay, nothing special. | negative | 0.27 |

**Compared with an LLM** on 20 test sentences: my model got 0.80, Claude Haiku got 0.90. The LLM understands context better, but my model is free, instant and runs offline.

All numbers: [03_results/README.md](03_results/README.md)

## Project structure

```
sentiment-analysis/
├── 01_data/          raw reviews (downloaded by the notebook, not in git)
├── 02_notebooks/     the notebook, step by step
├── 03_results/       scores and figures
├── _assets/          README banner
└── requirements.txt
```

The numbers show the order: data, then the notebook, then the results. Each folder has its own README with its inputs, steps, outputs and a check.

## Run it

```bash
git clone https://github.com/satushankar/sentiment-analysis.git
cd sentiment-analysis
pip install -r requirements.txt
jupyter notebook 02_notebooks/sentiment_analysis.ipynb
```

The first cell downloads the data. Section 8 (the LLM comparison) is optional and needs an `ANTHROPIC_API_KEY` in a `.env` file. The rest runs without any key.

## Data

[Sentiment Labelled Sentences](https://archive.ics.uci.edu/dataset/331/sentiment+labelled+sentences), UCI Machine Learning Repository, CC BY 4.0. Kotzias et al., KDD 2015.

## My ML projects

1. **Sentiment Analysis** (this one): text, supervised
2. [Online Shoppers Intention](https://github.com/satushankar/online-shoppers-intention): tabular, supervised, imbalanced classes
3. [Customer Segmentation](https://github.com/satushankar/customer-segmentation): unsupervised, K-Means
4. [Digit Recognition](https://github.com/satushankar/digit-recognition): computer vision, deep learning, CNN
