# Part 1: Introduction and Problem Definition

**Speaker:** Theodore Bunquin

## Opening

Hi everyone!

- This is Casama AI, our Artificial Intelligence final project.
- Casama is a shared-living app for people in dorms and apartments.
- We added two AI algorithms to it. Both are written from scratch.
- Let's see what they do, how they work, and how well they perform.

## App context

- Casama helps people who share a home stay coordinated.
- The dashboard shows who is home and who is out.
- There are boards for parcels and cash-on-delivery, lost and found, and maintenance.
- Maintenance covers repairs and supplies to restock.
- There's a group chat with meet-ups, Chore Roulette, and Kasama Points for helping out.
- For AI, we focused on two places where people still did work a computer could do better.

## Problem one: task classification

- Creating a task needed three decisions.
- You type a title, then pick a category and an urgency.
- The defaults were always DIY and Medium.
- So "gas leak smell near the stove" could be saved as a medium-priority DIY chore.
- But the title already says what kind of task it is.
- That's a text classification problem.

## Problem two: fair chore assignment

- Chore Roulette was random, and random isn't fair.
- It could give "take out the trash now" to someone at class.
- Or give more work to whoever is already busiest.
- That calls for a constraint satisfaction problem, or CSP.
