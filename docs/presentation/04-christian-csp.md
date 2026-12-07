# Part 4: CSP Formulation and Solver

**Speaker:** Christian Nayre

## Formulation

For chores, we wrote assignment as a CSP.

- The variables are the chores.
- Each chore's domain is the housemates.

### Hard constraints

- **C1:** a must-do-now chore can only go to someone who is Home.
- **C2:** nobody gets more than their share in one round.

### Soft goals (turned into a cost)

- **S1, balance:** square each person's open tasks plus new effort, and add them up. So busy people get less.
- **S2, rotation:** a penalty for repeating last round's chore.
- Chores have effort weights, so fair means fair in effort.

## Solver

We solve it with backtracking search, plus four improvements from Russell and Norvig.

- **MRV:** assign the chore with the fewest options first, so dead ends appear early.
- **Value ordering:** try the cheapest housemate first.
- **Forward checking:** when someone is full, remove them from the other chores. Backtrack as soon as a chore has no options.
- **Branch and bound:** skip any branch whose lower bound can't beat the best answer so far. That bound never overestimates, so the answer is guaranteed optimal.

If the rules can't all be met, the solver relaxes capacity and tells the user.

## Demo: Chore Roulette

- One housemate sets their status to "I'm Out."
- I open Chore Roulette and tap "Fair Assign All (AI)."
- Each chore is listed with who gets it and why.
- The must-do-now chores, trash and counters, went only to people at home.
- Nobody got more than their share.
- One tap on "Add All to Maintenance Tasks" makes them real tasks.
