# Week 03 – Semantic Document Search Engine

## Objective
Create an independent search engine for eight fictional workshop descriptions. Compare lexical matching with a synonym-aware semantic-search baseline, calculate vector similarities, document OpenAI/Gemini embedding workflows, and design vector database records.

## Files
- `semantic_search_engine.ipynb` – complete notebook and explanations
- `workshops.csv` – eight fictional records
- `evaluation.csv` – actual test results from the local test run
- `outputs/search_results.csv` – detailed query results
- `outputs/vector_space.png` – two-dimensional vector illustration

## Dependencies
Python 3.9+, pandas, numpy, matplotlib, scikit-learn, Jupyter.

Install:
```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

## Run
1. Open this folder in VS Code or Jupyter.
2. Run `jupyter notebook`.
3. Open `semantic_search_engine.ipynb`.
4. Run all cells from top to bottom.
5. Review `evaluation.csv` and the `outputs/` folder.

The local demonstration requires no API key and no external dataset. OpenAI and Gemini indexing/querying are pseudocode; live use requires provider credentials and a compatible vector database.

## Data provenance
All eight workshop records are fictional and were created specifically for this assignment.

## Key observations
1. Lexical matching can miss paraphrases when the query uses different words.
2. Synonym expansion helps selected cases but cannot understand arbitrary context.
3. Cosine similarity compares direction, while Euclidean distance compares absolute coordinate distance.

## Limitations
This is an educational prototype, not production semantic search. The synonym map is manually defined and is not a trained embedding model. The threshold is illustrative and should be tuned using a larger independently labelled test set.

## Evaluation
The evaluation table is generated from observed query results; it is not prefilled as passed.

### Actual test results from the generated local run

| case_id   | query                                                  | expected_topic                   | highest_scoring_result           |   score | should_display   | actual_display   | result   |
|:----------|:-------------------------------------------------------|:---------------------------------|:---------------------------------|--------:|:-----------------|:-----------------|:---------|
| Q1        | I need a workshop to build predictive AI models        | Building Machine Learning Models | Building Machine Learning Models |  0.5636 | True             | True             | PASS     |
| Q2        | How can I keep a computer network safe from attacks?   | Cybersecurity Essentials         | Cybersecurity Essentials         |  0.1562 | True             | True             | PASS     |
| Q3        | Teach me to create graphs and visual reports from data | Data Visualization with Python   | Data Visualization with Python   |  0.462  | True             | True             | PASS     |
| Q4        | What is the best recipe for mango pickle?              | No workshop should match         | Python for Data Analysis         |  0      | False            | False            | PASS     |
