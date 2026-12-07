# Casama AI: Video Presentation Script

Narration script for the Casama AI final project video, split by speaker.

| Part | Speaker | Topic |
|---|---|---|
| [1](01-theodore-introduction.md) | Theodore Bunquin | Introduction, app context, and problem definition |
| [2](02-john-naive-bayes.md) | John Alcaraz | Multinomial Naive Bayes and tokenization |
| [3](03-paul-dataset-and-results.md) | Paul Alcaraz | Dataset, training, classifier results, and maintenance-task demo |
| [4](04-christian-csp.md) | Christian Nayre | CSP formulation, solver, and Chore Roulette demo |
| [5](05-daniel-evaluation-and-conclusion.md) | Daniel Villanueva | Benchmarks, testing, limitations, and conclusion |

## Source of the numbers

Every figure quoted in the script comes from the project's own evaluation outputs:

- Naive Bayes results: [`ai/results/naive_bayes_results.md`](../../ai/results/naive_bayes_results.md)
- CSP results: [`ai/results/csp_results.md`](../../ai/results/csp_results.md)

To regenerate them, re-run `ai/naive_bayes/train_classifier.py` and `tool/evaluate_csp.dart`.
