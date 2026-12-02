![Level 7 Movie Recommendation System](./Level%207.png?raw=true)

# Movie Recommendation System — Level 7

## System Architecture

```mermaid
flowchart TD
  N1["MovieLens 32M"]
  N2["Temporal split"]
  N3["Training ratings"]
  N4["Item similarity"]
  N5["Top 10 ranking"]
  N6["Popularity and hybrid candidates"]
  N7["Offline comparison"]
  N8["Protected test"]
  N9["Final evaluation"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N3 --> N6
  N6 --> N7
  N5 --> N7
  N2 --> N8
  N5 --> N9
  N8 --> N9
```

The protected test is reserved for final evaluation. This repository publishes lightweight artifacts and evaluation evidence.

## Overview

A multi-model movie recommendation system developed using the MovieLens
32M dataset.

## Final Model

**Item-Based Collaborative Filtering**

The final model was selected after comparing:

1. Popularity Baseline
2. Item-Based Collaborative Filtering
3. Hybrid Recommender

## Final Offline Validation

| Metric | Score |
|---|---:|
| Precision@10 | 0.007487 |
| Recall@10 | 0.074866 |
| Hit Rate@10 | 0.074866 |
| Mean Metric | 0.052406 |

## Hybrid Model

The Hybrid Recommender used:

- CF weight: 0.5
- Content weight: 0.3
- Popularity weight: 0.2

The Hybrid model was evaluated independently and was not selected as the
final model.

## Test-Set Protection

The protected test set was intentionally reserved for final evaluation.

It was not used for:

- model training
- CF matrix construction
- similarity construction
- candidate generation
- ranking
- hyperparameter tuning
- model selection

## Repository Contents

This package contains lightweight project artifacts, final evaluation
results, selected model artifacts, figures, and release documentation.

The raw MovieLens 32M dataset is intentionally excluded.

Large generated matrices and the large training ratings file are also
excluded to keep the repository package practical.

## Source Status

No `.py` or `.ipynb` source file was found in the Movie Recommendation
System project directory during final packaging verification.

No source code has been fabricated for this release.

## Release Integrity

The final release evidence package was verified using SHA-256:

- 12 package files
- 12 matching hashes
- 0 mismatches
