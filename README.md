# LLM-Generated Synthetic Data for Low-Resource Tweet Emotion Classification

## Research question
<!-- One or two sentences, written BEFORE running any experiment. -->

## Hypothesis
<!-- What you expect to happen, and why. It is fine if it turns out wrong. -->

## Data
- Dataset: TweetEval, `emotion` subset
- Splits and sizes: <!-- fill after EDA -->
- Classes and balance: <!-- fill after EDA -->

## Method (planned)
1. Baselines on real data: majority class, TF-IDF + Logistic Regression, LightGBM
2. Fine-tuned transformer on real data
3. LLM-generated synthetic tweets per class, with quality checks
4. Low-resource experiments: N real examples per class x real / synthetic / mixed
5. Error and distribution-shift analysis

Metric: <!-- choose after EDA and explain why -->

## Results
<!-- Table + 2-3 sentences. Filled at the end. -->

## How to run
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/01_eda.ipynb
```

## Project structure
```
data/        raw and processed data (not committed)
notebooks/   exploration
src/         reusable code (data loading, metrics)
reports/     figures and the final report
```
