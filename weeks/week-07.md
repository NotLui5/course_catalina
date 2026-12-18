# Week 7 – Meta-analysis in R: The `metafor` package

## Goal of the week
By the end of this session you will be able to fit fixed-effect and random-effects meta-analysis models in R using the `metafor` package, produce forest and funnel plots, and conduct subgroup and meta-regression analyses.

## Introduction
Wolfgang Viechtbauer’s `metafor` package is the most flexible tool for meta-analysis in R. This week we move from hand calculations to reproducible code so that your final analysis can be shared and published.

## What you need to know
- How to install and load `metafor`: `install.packages("metafor")` and `library(metafor)`.
- How to calculate effect sizes with `escalc()`: `measure = "SMD"`, `"OR"`, `"RR"`, `"MD"`, etc.
- How to fit models with `rma()` and `rma.uni()`.
- How to interpret the output: pooled estimate, confidence interval, Q, I², τ², p-values.
- How to draw a forest plot with `forest()` and customise labels.
- How to assess publication bias with `funnel()` and `regtest()`.
- How to explore heterogeneity with subgroup analyses (`mods`) and meta-regression.

## Best resources to reach the goal
- Reading: [metafor package website](https://www.metafor-project.org/) and documentation.
- Reading: [Viechtbauer, metafor.pdf](https://github.com/NotLui5/course_catalina/blob/main/Viechtbauer%2C%20metafor.pdf) (linked in main README).
- Reading: [Doing Meta-Analysis in R – metafor chapters](https://bookdown.org/MathiasHarrer/Doing_Meta_Analysis_in_R/metafor.html).
- Practice data: `dat.bcg` and other example data sets included in `metafor`.

## Short task to reinforce knowledge
1. Install `metafor` and load the built-in data set `dat.bcg` (`data(dat.bcg, package = "metafor")`).
2. Use `escalc()` to calculate log risk ratios and their variances.
3. Fit a random-effects model with `rma()` and print the summary.
4. Create a forest plot with study labels and a pooled diamond.
5. Draw a funnel plot and run `regtest()` to test for funnel-plot asymmetry.
6. Fit a subgroup model by `alloc` (allocation method) and interpret I² within and between subgroups.

## Tip for the week
Always report the exact `metafor` function calls and package version in your Methods section so others can reproduce the analysis.
