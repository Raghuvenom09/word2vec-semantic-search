# Word2Vec Semantic Search

Simple NLP project to train a Word2Vec model and run semantic word similarity search from a news-style dataset.

## Features

- Dataset validation (`src/check.py`)
- Word2Vec training with Gensim (`src/train.py`)
- Interactive CLI similarity search (`src/inference.py`)
- Basic word analogy check (`king - man + woman`)

## Project Structure

```text
word2vec-semantic-search-main/
├── data/
│   └── FA-KES-Dataset.csv
├── models/
│   └── word2vec.model
├── src/
│   ├── check.py
│   ├── train.py
│   └── inference.py
├── requirements.txt
└── README.md
```

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Run

From project root:

```bash
cd src
python check.py
python train.py
python inference.py
```

## Dataset Format

`data\FA-KES-Dataset.csv` must exist and include this column:

- `article_content`

Example minimal CSV:

```csv
article_content
The city police investigated the bombing attack in the capital city.
```

## Notes

- Current training tokenization is whitespace-based (`text.split()`).
- If `data\FA-KES-Dataset.csv` is missing, scripts will fail with file-not-found errors.
