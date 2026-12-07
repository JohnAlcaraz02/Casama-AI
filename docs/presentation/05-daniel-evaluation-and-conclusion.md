# Part 5: Benchmarks, Testing, Limitations, and Conclusion

**Speaker:** Daniel Villanueva

## Benchmarks

We simulated one thousand random households and compared three strategies.

- The old random roulette broke a hard rule in 85.5 percent of rounds.
- Greedy got that to 8 percent.
- Our CSP: zero.

It's fairer too.

- The spread of workload dropped from 2.63 to 0.85.
- Repeated chores fell from about 14 percent to 2.6.
- It's also fast: a quarter of a millisecond on average.
- Without branch and bound, the search visited about 32 times more nodes. So the heuristics really matter.

## Testing

We have 16 automated tests.

- They check that the app's Dart code matches our Python trainer.
- They test each CSP rule.
- They confirm branch and bound matches brute force on 200 random cases.

## Limitations and next steps

- Our limits: the dataset was written by our team, not real users. And urgency needs more context.
- Next, we'd retrain on labels users actually choose, with consent.
- We'd also use calendars, not only who is home now.

## Conclusion

- To sum up: Naive Bayes reads what you type and fills in the task.
- The CSP splits chores fairly, with rules random could never guarantee.
- Both are built from scratch. Both run right on the phone.

That's Casama AI. Thank you for watching!
