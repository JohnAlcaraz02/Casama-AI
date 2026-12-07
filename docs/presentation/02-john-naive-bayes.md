# Part 2: Multinomial Naive Bayes

**Speaker:** John Alcaraz

## Why Naive Bayes

For task titles, we used Multinomial Naive Bayes. We chose it for four reasons.

1. Titles are short, and Naive Bayes is a strong baseline for short text.
2. It learns well from small data.
3. It's explainable. We can list the words behind each class, like "bili" and "ubos" for Restock.
4. The model is just a 200-kilobyte table, so it runs on the phone with no internet.

It also gives probabilities, so the app knows when it's unsure.

## How it works

Naive Bayes uses Bayes' rule.

- The probability of a class given the words is proportional to the class prior times the probability of each word in that class.
- The "naive" part is assuming words are independent given the class.
- Laplace smoothing stops unseen words from zeroing a class.
- We work in log space to avoid underflow.

## Tokenizer

- Before scoring, the tokenizer lowercases the title and splits it into words.
- It removes English and Filipino stop-words like "sa" and "ang."
- It adds word pairs like "ubos_na."
- We train two classifiers: one for category, one for urgency.
