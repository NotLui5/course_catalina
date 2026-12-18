# Week 5 – Meta-analysis models: Pooling effect sizes and heterogeneity

## Goal of the week
By the end of this session you will understand fixed-effect and random-effects models, know how to quantify heterogeneity (Q, I², τ²), and be able to read and interpret a forest plot.

## Introduction
Once we have effect sizes we pool them. The pooling model we choose depends on whether we believe all studies estimate one true effect or a distribution of true effects. This week we compare the two main models and learn how to describe the variability between studies.

## What you need to know
- Fixed-effect model: one true effect size, observed differences are due to sampling error only.
- Random-effects model: true effects vary across studies, observed differences reflect both sampling error and between-study variance (τ²).
- When to prefer each model in practice.
- The Q statistic and its p-value for testing heterogeneity.
- I²: percentage of variability due to heterogeneity rather than chance.
- τ²: the absolute amount of between-study variance.
- How a forest plot displays individual study effects, weights and pooled estimate.
- Prediction intervals under a random-effects model.

## Best resources to reach the goal
- Reading: [Doing Meta-Analysis in R – Pooling effect sizes](https://bookdown.org/MathiasHarrer/Doing_Meta_Analysis_in_R/pooling.html) and [Between-study heterogeneity](https://bookdown.org/MathiasHarrer/Doing_Meta_Analysis_in_R/heterogeneity.html).
- Reading: [Methods to estimate the between-study variance and to calculate uncertainty in the estimated overall effect](https://pmc.ncbi.nlm.nih.gov/articles/PMC4950030/) (linked in main README).
- Reading: [Heterogeneity in meta-analyses: an unavoidable challenge worth exploring](https://pmc.ncbi.nlm.nih.gov/articles/PMC12326561/) (linked in main README).
- Image: `REML VS FIXED.jpg` in this repository for a visual comparison of the two models.

## Short task to reinforce knowledge
1. Write a short paragraph explaining in your own words the difference between fixed-effect and random-effects assumptions.
2. Given a forest plot shared by the instructor, identify the pooled estimate, its confidence interval, the I² value and the study weights.
3. Discuss with a peer: if I² is 75 %, does that mean the meta-analysis is invalid? Why or why not?

## Tip for the week
A high I² tells you to look for sources of heterogeneity; it does not automatically mean you should discard the meta-analysis.
