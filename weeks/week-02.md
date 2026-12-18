# Week 2 – R from scratch (2/3): Data handling in R

## Goal of the week
By the end of this session you will be able to import a data set, select and filter variables, create new variables, summarise grouped data, and arrange rows using the `dplyr` package.

## Introduction
Before we can meta-analyse studies we need clean, well-organised data. This week we learn the most common data-manipulation verbs in R so that you can transform a raw data set into a tidy analysis-ready table.

## What you need to know
- How to import CSV and Excel files: `read.csv()`, `readr::read_csv()` and `readxl::read_excel()`.
- The tidyverse philosophy: one row per observation, one column per variable.
- The main `dplyr` verbs: `filter()`, `select()`, `mutate()`, `summarise()`, `arrange()`, `group_by()` and `rename()`.
- The pipe operator `|>` (or `%>%`) for chaining commands.
- How to handle missing values with `is.na()` and `na.rm = TRUE`.
- How to save a cleaned data frame with `write.csv()` or `readr::write_csv()`.

## Best resources to reach the goal
- Reading: [R for Data Science – Data transformation](https://r4ds.had.co.nz/transform.html).
- Reading: [dplyr cheatsheet](https://rstudio.github.io/cheatsheets/data-transformation.pdf) (keep it open while coding).
- Practice: [DataCamp – Introduction to the Tidyverse](https://www.datacamp.com/courses/introduction-to-the-tidyverse) (free parts).
- Practice exercises: [Introduction to R and Python GitHub course](https://github.com/NotLui5/Introduction-to-R-and-python) (linked in main README).

## Short task to reinforce knowledge
1. Download the small example data set shared by the instructor (or create a 20-row CSV with columns `study`, `year`, `group`, `mean`, `sd`, `n`).
2. Import it into R.
3. Use `dplyr` to:
   - select only `study`, `year` and `mean`;
   - filter rows where `n` is greater than 30;
   - create a new variable `se = sd / sqrt(n)`;
   - group by `group` and calculate the mean of `mean` and the total `n`.
4. Save the cleaned data frame as `data_clean.csv`.

## Tip for the week
When a command becomes long, break it into several piped lines. Readability matters for reproducibility.
