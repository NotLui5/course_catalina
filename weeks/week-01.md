# Week 1 – R from scratch (1/3): Introduction to R and RStudio

## Goal of the week
By the end of this session you will be able to install R and RStudio, create a project, understand the basic R objects (vectors, matrices and data frames), and know where to look for help.

## Introduction
R is a free language designed for statistics and reproducible research. In this first hour we get comfortable with the RStudio interface and learn how to write and run commands so that next week we can start handling real data sets.

## What you need to know
- What R and RStudio are and why we use them in meta-analysis.
- The four RStudio panes: Source, Console, Environment/History, Files/Plots/Packages/Help.
- How to create a new RStudio project (`File → New Project`) and why projects keep your work organised.
- Basic R syntax: assignment (`<-`), functions, arguments and comments (`#`).
- R object types: numeric/character/logical vectors, matrices, data frames and lists.
- How to inspect objects with `class()`, `str()`, `head()`, `summary()` and `length()`/`nrow()`/`ncol()`.
- How to read R help pages (`?function`) and how to search online effectively.

## Best resources to reach the goal
- Reading: [R for Data Science – Introduction and Whole game](https://r4ds.had.co.nz/) (free online).
- Reading: [Posit Cloud – Get started with R and RStudio](https://posit.cloud/learn/primers/1.2).
- Video: [Instructions to start coding in R](https://www.youtube.com/watch?v=sV5lwAJ7vnQ) (linked in the main README).
- Practice: [ swirl R package – “R Programming” course ](https://swirlstats.com/students.html) (install with `install.packages("swirl")`).

## Short task to reinforce knowledge
1. Install R and RStudio (or open Posit Cloud).
2. Create a new project called `course_catalina`.
3. In a new script, create three objects: a numeric vector with 5 values, a character vector with 5 names, and a small data frame that combines both.
4. Run the script line by line and check the Environment pane.
5. Use `?mean` to read the help page and then calculate the mean of your numeric vector.

## Tip for the week
Keep every command in a script. Reproducibility starts on day one.
