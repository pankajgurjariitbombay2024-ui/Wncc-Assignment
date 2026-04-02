# Wncc-Assignment

## Design Choices — Mentor Scoring System

The goal was to design a score that reflects mentor quality as fairly and holistically as possible. A mentor who only scores well on one axis shouldn't necessarily rank at the top. We wanted the system to reward genuine, well-rounded mentorship


### 1. Responsiveness Score — R(t_avg)

**Formula used:**

 R=2−t/6
where t is the mentor's average response time in hours.

Why Exponential Decay?
The key insight is that the penalty for slow responses should accelerate, not scale linearly. A linear penalty like R = max(0, 1 − t/24) treats all delays equally — a 1-hour delay and a 12-hour delay are penalised at the same rate. That doesn't reflect reality. The difference between replying in 1 hour vs 6 hours matters far more to a stuck student than the difference between 20 hours and 25 hours. Exponential decay captures this naturally: it penalises very slow responses harshly while still rewarding moderate speed reasonably.

Why Base 2 and a Half-Life of 6 Hours?

At t = 0 hrs → R = 1.0 ( perfect)
At t = 6 hrs → R = 0.5 ( half life )
At t = 24 hrs → R ≈ 0.063 (penalised for late reply )
The half-life of 6 hours was chosen specifically for a coding mentorship context, where students working on technical problems often need timely unblocking. Waiting more than 6 hours starts meaningfully disrupting their momentum.

since our function is always +ve and less than (or equals to ) 1 , for all t>=0, therefore the score is bounded between [0,1]

### 2. Justification for Weights (w1, w2, w3, w4)

```
W1 = 0.40  → Student Progress (P)
W2 = 0.15  → Responsiveness (R)
W3 = 0.15  → Engagement (E)
W4 = 0.30  → Feedback (F)
```

Progress carries the highest weight of 0.40 because a mentor's primary job is to get students across the finish line, if milestones aren't being completed, no amount of meetings or quick replies can compensate for that failure. It is the most direct and objective outcome-based signal the scoring system has access to.

Feedback is weighted at 0.30 because students are the ones being mentored and their lived experience of whether they felt genuinely supported and guided is irreplaceable data. It sits slightly below Progress not because it matters less in principle, but because feedback scores can be noisy and subjective, a student who didn't put in effort might rate unfairly low, which is why bias is handled separately in the scoring logic.

Responsiveness and Engagement are each weighted at 0.15 because both are process metrics, they measure how a mentor works, not whether it is actually working. A mentor who responds slowly but is extremely effective when they do engage shouldn't be unfairly penalised, just as a mentor who floods students with high-frequency but low-value check-ins shouldn't be rewarded simply for volume. A mentor could reply within the hour and hold 20 meetings yet still leave students stuck on milestone 1 for weeks, which is precisely why these signals, while meaningful, are supporting indicators rather than primary drivers. Equal weights felt appropriate since neither carries a decisive edge over the other.

---

### 3. How Feedback Bias Is Handled

Student ratings are 1–5, and they can sometimes be outliers — a student who got a bad grade might rate their mentor harshly, or a friend might give a 5 without real basis.

Two mechanisms are used:

**Step 1 — Z-score based down-weighting:**
For each rating, I calculate how far it is from the group average in terms of standard deviations (z-score). If a rating is more than 2 standard deviations away from the mean, it's treated as suspicious and its weight is reduced to 0.1 (instead of the normal 1.0). It doesn't get thrown out entirely — that felt too aggressive — but its influence is reduced.

**Step 2 — Bayesian shrinkage toward 3.0:**
If a mentor only has 1 or 2 students giving feedback, a single extreme rating (like a 1 or a 5) can dominate the score unfairly. To handle this, I pull the weighted average toward 3.0 (the midpoint of the scale) using a prior with strength k=3. This means a mentor with few ratings gets pulled toward "average" rather than getting an extreme score based on minimal data. As the number of ratings increases, the actual data dominates and the prior fades.

This approach is inspired by basic Bayesian reasoning: don't trust small samples too much.

---

### 4. Normalisation Across Mentors

The main concern here is that a mentor with 10 students shouldn't be compared unfairly to one with 2 students.

- **Progress (P):** Already normalised — it's a ratio of total completed to total assigned, so cohort size doesn't change the formula.
- **Engagement (E):** Uses per-student averages (total meetings / number of students, etc.), so a mentor with more students isn't penalised for having more total interactions.
- **Responsiveness (R):** Based on average response time, which isn't affected by student count.
- **Feedback (F):** Uses Bayesian shrinkage, which explicitly accounts for sample size.


---
### 5. Assumptions Made During Implementation
- A mentor's `Projects` field in the CSV is semicolon-separated (e.g., `P01;P03`). The code splits on `";"` and strips whitespace.
- Each row in `interactions.csv` represents one mentor-student pair. The `AvgResponseTime` in that row is averaged across all rows for that mentor to get their overall average.
- If a mentor appears in `mentors.csv` but has no entries in `interactions.csv`, their response time defaults to 24 hours. This is a conservative assumption, absence of data is treated as slow performance.
- The `feedback.csv` file is separate from the other files (not in the original three CSVs listed). It's assumed to have `MentorID` and `Rating` columns.
- Expected benchmarks for engagement (6 meetings, 3.5 code reviews, 25 messages per student) were set based on what a reasonably active mentor would do over a semester-length programme. These can be adjusted if the actual programme norms are known.
