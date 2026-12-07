# Part 3: Dataset, Training, and Classifier Results

**Speaker:** Paul Alcaraz

## Dataset

We built our own dataset.

- It has 417 task titles, labelled by hand.
- They are in English, Filipino, and Taglish, like "Leaking faucet sa CR."

## Training

- We trained in Python with an 80/20 stratified split.
- We used five-fold cross-validation on the training part to choose the smoothing value.
- Then we tested once on unseen data.
- Finally, we retrained on everything and exported the model for the app.

## Results

- On the 84 test titles, category accuracy is 86.9 percent.
- Always guessing the most common class gets only 38.1.
- When the model is at least 60 percent confident, accuracy rises to 92.2 percent.
- That covers about three in four titles.
- That's why the app only auto-fills above that level.
- Urgency is harder: 57.1 percent, against a 41.7 baseline.
- Urgency depends on context the title doesn't have.
- So low-confidence guesses are labelled "unsure."
- And the AI never overrides a choice the user made.

## Demo: Maintenance tasks

- In Maintenance, I add a task and type "Gas leak smell near the stove."
- The "Cas AI suggests" card appears: Landlord and Urgent, with confidence scores. It is applied automatically.
- Now in Filipino: "Ubos na ang gasul."
- It switches to Restock and Urgent.
- If I pick the urgency myself and keep typing, the AI leaves my choice alone.
- All of this runs on the phone.
