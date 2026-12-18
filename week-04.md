# Week 4 – Meta-analysis fundamentals: Effect sizes and measures

## Goal of the week
By the end of this session you will understand what an effect size is, know when to use mean difference, standardised mean difference, odds ratio and risk ratio, and be able to calculate confidence intervals.

## Introduction
A meta-analysis pools the results of several studies. Before we can pool anything we need a common metric: the effect size. This week we learn the most common effect-size measures and how to choose among them.

## What you need to know
- Why we cannot simply pool p-values or raw means across studies.
- The difference between continuous and dichotomous outcomes.
- Mean difference (MD) and when it is appropriate (same scale across studies).
- Standardised mean difference (SMD, Cohen’s d / Hedges’ g) and when it is appropriate (different scales).
- Odds ratio (OR) and risk ratio (RR) for binary outcomes.
- How to calculate a standard error and a 95 % confidence interval for each effect size.
- The difference between a direction of effect and its magnitude.

## Best resources to reach the goal
- Reading: [Doing Meta-Analysis in R – Effect sizes](https://bookdown.org/MathiasHarrer/Doing_Meta_Analysis_in_R/effects.html) (linked in main README).
- Reading: [Viechtbauer, metafor.pdf](https://github.com/NotLui5/course_catalina/blob/main/Viechtbauer%2C%20metafor.pdf) – sections on effect-size measures.
- Reading: [A guide to appropriately planning and conducting meta-analyses: part 2](https://esskajournals.onlinelibrary.wiley.com/doi/10.1007/s00167-023-07328-9) (linked in main README).
- Video: Lecture slides “Assignment Effect size.pptx” in this repository.

## Short task to reinforce knowledge
1. Open the `Assignment Effect size.pptx` slides and review the formulas for MD, SMD, OR and RR.
2. For a continuous example, calculate by hand (or in R) Hedges’ g from a mean, standard deviation and sample size in two groups.
3. For a binary example, calculate an odds ratio and its log-transformed standard error from a 2×2 table.
4. Write one sentence explaining when you would prefer SMD over MD.

## Tip for the week
Every effect size must be accompanied by a measure of precision (standard error or variance). You cannot pool a point estimate alone.
