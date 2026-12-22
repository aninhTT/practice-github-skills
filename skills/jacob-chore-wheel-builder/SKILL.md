# Jacob Chore Wheel Builder

## What It Does

Turns a list of household chores and the people who share the home into a fair, rotating weekly chore wheel. It estimates how much effort each chore takes, balances the total effort each person gets per week, rotates the chores nobody wants so no one is stuck with them for long, and respects simple constraints like "Sam is away on weekends." It finishes with a short explanation of why the split is fair, so nobody has to take it on faith.

## When To Use It

Use this skill when a group of roommates, housemates, or a made-up family keeps arguing about who did the dishes last, or when one person quietly ends up doing everything. It is most useful when chores happen at different frequencies (trash twice a week, bathroom once a week, fridge clean-out once a month) and a simple "take turns" list stops feeling even.

## Inputs

- The names of the people sharing the chores (fictional names only).
- The list of chores, with how often each one needs doing (daily, weekly, every other week, monthly).
- An optional rough effort rating for each chore (quick, medium, big), or let the skill estimate one.
- Chores each person strongly prefers or strongly dislikes.
- Availability limits, such as days someone is away or chores someone physically cannot do.
- How many weeks the wheel should cover before it repeats.

## Output

- A week-by-week table showing who does which chore on which day.
- An effort total per person per week, so the balance is visible at a glance.
- A note on how the disliked chores rotate, so each one comes back around to the same person as rarely as possible.
- A one-paragraph plain-language summary of why the split is fair.
- A simple swap rule the household can use when someone needs to trade a chore without breaking the balance.

## Example Prompt

```text
Build a 4-week chore wheel for three housemates: Priya, Marco, and Sam.
Chores: dishes (daily), trash and recycling (twice a week), vacuum the
living room (weekly), clean the bathroom (weekly), water the plants
(twice a week), and clean out the fridge (monthly). Nobody likes the
bathroom. Sam is away every weekend. Marco loves vacuuming. Keep the
weekly effort as even as you can and show me the totals.
```

## Safety Notes

This is a fictional practice skill. Use invented names, made-up households, and sample chore lists only. Do not include personal files, private notes, real addresses, company or customer information, internal workflows, credentials, or anything copied from a real workplace document. The chore wheel is a lighthearted planning aid, not a way to settle serious household disputes, and anyone with health or mobility limits should decide for themselves which chores they can safely do.
