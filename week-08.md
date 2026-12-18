# Week 8 – From analysis to publication: Writing and presenting results

## Goal of the week
By the end of this session you will have drafted a short, publication-ready meta-analysis report (introduction, methods, results, discussion) based on a mini student project, and you will know the main reporting guidelines and submission steps.

## Introduction
The course ends by turning code and plots into a coherent manuscript. We review how to report methods and results transparently, how to choose a journal, and how to respond to reviewers.

## What you need to know
- How to structure a manuscript: Title, Abstract, Introduction, Methods, Results, Discussion, References.
- What to report in the Methods section: search dates, databases, PICO/PECO, inclusion/exclusion criteria, risk-of-bias tool, effect-size measure, pooling model, heterogeneity statistics, software and packages.
- What to report in the Results section: PRISMA flow diagram, study characteristics table, forest plot, heterogeneity statistics, subgroup/sensitivity analyses, publication-bias assessment.
- How to write a reproducible Methods section using R Markdown or Quarto.
- How to prepare figures and tables following journal guidelines (resolution, fonts, file formats).
- The basics of choosing a target journal, authorship and data sharing.

## Best resources to reach the goal
- Reading: [PRISMA 2020 for Abstracts checklist](http://prisma-statement.org/Extensions/Abstracts.aspx).
- Reading: [Doing Meta-Analysis in R – Reporting and interpretation](https://bookdown.org/MathiasHarrer/Doing_Meta_Analysis_in_R/reporting.html).
- Reading: [Viechtbauer, metafor.pdf](https://github.com/NotLui5/course_catalina/blob/main/Viechtbauer%2C%20metafor.pdf) – example write-ups.
- Tool: R Markdown or Quarto to combine text, code and output in one document.

## Short task to reinforce knowledge (mini project)
1. Choose a small data set (the instructor will provide one, or use `dat.bcg` from `metafor`).
2. Write a one-page protocol with your PICO/PECO question and inclusion criteria.
3. In R/R Markdown:
   - calculate effect sizes;
   - fit and report a random-effects model;
   - produce a forest plot and a funnel plot;
   - run one subgroup or sensitivity analysis.
4. Draft a 4-section report (Introduction, Methods, Results, Discussion) of no more than 1,500 words.
5. Share your report with a peer for feedback before submitting it to the instructor.

## Final goal of the course
By the end of Week 8 you should feel confident using R for data cleaning and visualisation, understand the core concepts and mathematics of meta-analysis, know how to follow PRISMA guidelines, and be able to use the `metafor` package to produce a reproducible analysis that can be submitted for publication.

## Tip for the week
Your first draft does not need to be perfect; it needs to be complete and transparent. Revisions come later.
