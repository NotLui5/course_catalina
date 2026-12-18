# Week 3 – R from scratch (3/3): Cleaning and visualising data

## Goal of the week
By the end of this session you will be able to clean a real data set (missing values, factors, recoding), produce basic plots with `ggplot2`, and set up a reproducible workflow with Git.

## Introduction
Raw data are rarely ready for analysis. This week we cover the last R skills we need before moving to meta-analysis: cleaning messy variables, visualising patterns, and tracking changes with version control.

## What you need to know
- How to identify and handle missing values (`NA`, `NaN`, empty strings).
- How to work with factors: `factor()`, `levels()`, `fct_recode()`, `fct_relevel()`.
- How to recode numeric or character variables with `ifelse()` or `case_when()`.
- The grammar of graphics in `ggplot2`: `ggplot()`, `aes()`, `geom_point()`, `geom_histogram()`, `geom_boxplot()`, `labs()`, `theme_minimal()`.
- How to save a plot with `ggsave()`.
- The basics of Git: `commit`, `push`, `pull`, and why version control protects your work.

## Best resources to reach the goal
- Reading: [R for Data Science – Data tidy and visualise](https://r4ds.had.co.nz/) (chapters 5, 12 and 15).
- Reading: [ggplot2 cheatsheet](https://rstudio.github.io/cheatsheets/data-visualization.pdf).
- Reading: [Happy Git and GitHub for the useR](https://happygitwithr.com/) (chapters 1–9).
- Video: [Coursera – Getting and Cleaning Data](https://www.coursera.org/learn/data-cleaning) (linked in main README).

## Short task to reinforce knowledge
1. Take the `data_clean.csv` from Week 2.
2. Convert one categorical column to a factor with meaningful levels.
3. Create a new binary variable using `ifelse()` or `case_when()`.
4. Build a scatter plot of `mean` versus `year` and colour points by `group`.
5. Save the plot as `plot_week3.png`.
6. Commit your script and plot to a Git repository (GitHub or GitLab).

## Tip for the week
Always keep a raw-data folder that you never edit, and a script that documents every cleaning decision.
