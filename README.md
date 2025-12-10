# IMDB Sentiment Analysis

A simple MLP for classifying IMDB movie reviews as positive or negative using PyTorch.

## Setup

```bash
pip install -r requirements.txt
```

## Usage

Place `imdb_data.csv` in the `data/` folder, then:

```bash
python train.py
```

## Dataset Format

CSV with columns:
- `review`: Review text
- `label`: 0 (negative) or 1 (positive)