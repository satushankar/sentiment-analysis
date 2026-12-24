# 01_data: raw reviews

The notebook downloads the dataset here on its first run. The data files are not in git, only this README.

## Source
- [Sentiment Labelled Sentences](https://archive.ics.uci.edu/dataset/331/sentiment+labelled+sentences), UCI Machine Learning Repository
- Kotzias et al., "From Group to Individual Labels using Deep Features", KDD 2015
- Licence: CC BY 4.0

## What lands here
| Path | What it is |
|---|---|
| `sentiment.zip` | the downloaded archive |
| `sentiment labelled sentences/amazon_cells_labelled.txt` | 1,000 Amazon product reviews |
| `sentiment labelled sentences/yelp_labelled.txt` | 1,000 Yelp restaurant reviews |
| `sentiment labelled sentences/imdb_labelled.txt` | 1,000 IMDB movie reviews |

Each line is `sentence<TAB>label`, where `1` = positive and `0` = negative. 1,500 of each.

## Check
The first notebook cell lists these files. The second cell prints `(3000, 3)`.
