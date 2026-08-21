# Movie Recommendation System — Level 7

## Final Model

**Item-Based Collaborative Filtering**

The final model was selected after comparing:

1. Popularity Baseline
2. Item-Based Collaborative Filtering
3. Hybrid Recommender

Item-Based Collaborative Filtering achieved the best offline validation performance.

## Final Offline Performance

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

The Hybrid model was evaluated independently and was not selected as the final model.

## Final Test Evaluation

The protected test set was intentionally loaded only during final evaluation.

The test set was not used for:

- model training
- CF matrix construction
- similarity construction
- candidate generation
- ranking
- hyperparameter tuning
- model selection

## Release Package

The release package contains:

- finalized evaluation results
- model comparison results
- model selection results
- final performance report
- performance visualization
- release documentation

The protected test dataset is intentionally excluded.

## Project Status

Final model selected.

Offline validation completed.

Final test evaluation completed.

Release artifacts validated.

No model retraining was performed during release packaging.