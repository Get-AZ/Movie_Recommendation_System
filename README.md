![Level 7 Movie Recommendation System](./Level%207.png?raw=true)

# Movie Recommendation System — Level 7

## System Architecture

```mermaid
flowchart TD
  N1["`**Partition MovieLens ratings by time**
The workflow sets aside protected test interactions before comparing ranking methods.`"]
  N2["`**Build recommendation candidates from training**
ratings The workflow compares popularity, item-based collaborative filtering, and a hybrid of collaborative, content, and popularity scores.`"]
  N3["`**Select item-based collaborative filtering**
The selected method uses movie similarities and a user's rating history to produce a top-ten list.`"]
  N4["`**Evaluate recommendation quality**
The protected interactions supply the final ranking metrics after selection.`"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
```

Item-based collaborative filtering builds movie-to-movie similarity from training ratings and ranks candidates using a user's rating history. The hybrid candidate combines collaborative, content, and popularity scores. The protected test stays outside similarity construction, ranking, tuning, and model selection. The public release provides lightweight artifacts and evaluation evidence.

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
