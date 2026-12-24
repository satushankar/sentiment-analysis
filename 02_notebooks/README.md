# 02_notebooks: train and test the model

One job: turn the reviews into numbers, train a classifier and measure it.

## Inputs
- `../01_data/sentiment labelled sentences/*_labelled.txt` (downloaded by the first cell)
- Optional, for section 8 only: an `ANTHROPIC_API_KEY` in a `.env` file in this folder or a parent folder

## Steps in [sentiment_analysis.ipynb](sentiment_analysis.ipynb)
1. Get the data and join the 3 files
2. Look at the labels (1,500 positive, 1,500 negative)
3. Stratified 80/20 train/test split
4. TF-IDF: text to numbers
5. Train a `Pipeline` of TF-IDF (1-2 word n-grams) and Logistic Regression
6. Accuracy, classification report, confusion matrix and the mistakes
7. Predict new sentences
8. Compare with an LLM (Claude Haiku) on 20 test sentences

## Outputs
Saved inside the notebook. The charts are also in [`../03_results/figures/`](../03_results/figures/).

## Check
Run all cells from top to bottom. Accuracy should be `0.818`.
