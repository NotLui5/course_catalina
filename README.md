# Curso de Meta-Análisis y R desde Cero

**Luis A. Figueroa, Oscar Ponce**

*Aviso: este no es un curso oficial de ninguna institución o autor mencionado.*

Programa de **9 sábados con sesiones interactivas de 1 hora**. Partimos desde los conceptos básicos de R, pasamos por la limpieza y manejo de datos, y llegamos a los fundamentos, aplicaciones y matemáticas del meta-análisis, incluyendo las guías PRISMA y el paquete `metafor` de Wolfgang Viechtbauer.

Cada semana incluye un objetivo claro, una guía paso a paso, recursos recomendados, una tarea corta y una estimación del tiempo de estudio fuera de clase. El contenido se revisa durante la semana; la sesión del sábado se usa para resolver dudas y reforzar los conceptos más difíciles.

## Estructura del curso

| Semana | Sesión del sábado | Tema | Enfoque principal |
|:---|:---|:---|:---|
| [Semana 1](weeks/week-01.md) | R desde cero (1/3) | Introducción a R y RStudio | Instalación, proyectos, objetos básicos, paneles de RStudio y cómo pedir ayuda |
| [Semana 2](weeks/week-02.md) | R desde cero (2/3) | Manejo de datos en R | Importar, filtrar, seleccionar, transformar y resumir datos con `dplyr` |
| [Semana 3](weeks/week-03.md) | R desde cero (3/3) | Limpieza y visualización de datos | Valores faltantes, factores, recodificación, `ggplot2` y Git |
| [Semana 4](weeks/week-04.md) | Fundamentos del meta-análisis | Tamaños del efecto y precisión | Diferencia de medias, SMD, OR, RR, error estándar e intervalos de confianza |
| [Semana 5](weeks/week-05.md) | Modelos de meta-análisis | Combinación de efectos y heterogeneidad | Efectos fijos vs. aleatorios, Q, I², τ², forest plots e intervalos de predicción |
| [Semana 6](weeks/week-06.md) | Revisión sistemática | PRISMA y selección de estudios | Checklist PRISMA 2020, protocolo, búsqueda, cribado, riesgo de sesgo y diagrama de flujo |
| [Semana 7](weeks/week-07.md) | Meta-análisis en R | El paquete `metafor` | `escalc()`, `rma()`, forest plots, funnel plots, subgrupos y meta-regresión |
| [Semana 8](weeks/week-08.md) | Matemáticas y extensiones | Métodos avanzados | Estimación de τ², meta-análisis bayesiano, IPD, varianza robusta y otras extensiones |
| [Semana 9](weeks/week-09.md) | Del análisis a la publicación | Redacción y proyecto final | Reporte PRISMA, R Markdown/Quarto, figuras, tablas y mini proyecto publicable |

## Recursos principales

### Sobre R

- Libro base: [Doing Meta-Analysis in R: A Hands-on Guide](https://bookdown.org/MathiasHarrer/Doing_Meta_Analysis_in_R/effects.html#es-correction)
- Curso complementario: [Introduction to R and Python](https://github.com/NotLui5/Introduction-to-R-and-python)
- Video: [Instructions to start coding in R](https://www.youtube.com/watch?v=sV5lwAJ7vnQ)

### Meta-análisis y paquetes de R

- Documentación del paquete `metafor`: [metafor-project.org](https://www.metafor-project.org/)
- Artículo de referencia: [Viechtbauer, metafor.pdf](resources/Viechtbauer%2C%20metafor.pdf)

### Artículos recomendados

- [A guide to appropriately planning and conducting meta-analyses—Part 1: indications, assumptions and understanding risk of bias](https://esskajournals.onlinelibrary.wiley.com/doi/full/10.1007/s00167-022-07304-9)
- [A guide to appropriately planning and conducting meta-analyses: part 2—effect size estimation, heterogeneity and analytic approaches](https://esskajournals.onlinelibrary.wiley.com/doi/10.1007/s00167-023-07328-9)
- [Methods to estimate the between-study variance and to calculate uncertainty in the estimated overall effect](https://pmc.ncbi.nlm.nih.gov/articles/PMC4950030/)
- [An Introduction to Individual Participant Data Meta-analysis](https://pmc.ncbi.nlm.nih.gov/articles/PMC10256124/)
- [Estimation of heterogeneity variance based on a generalized Q statistic in meta-analysis of log-odds-ratio](https://pmc.ncbi.nlm.nih.gov/articles/PMC10946484/)
- [Evaluation of statistical methods used to meta-analyse results from interrupted time series studies: A simulation study](https://pmc.ncbi.nlm.nih.gov/articles/PMC10946504/)
- [Comparison of statistical methods used to meta-analyse results from interrupted time series studies: an empirical study](https://pmc.ncbi.nlm.nih.gov/articles/PMC10858609/)
- [Systematic review and meta-analyses: What has the application of Mendelian randomization told us about the causal effect of adiposity on health outcomes?](https://pmc.ncbi.nlm.nih.gov/articles/PMC11225060/)
- [Heterogeneity in meta-analyses: an unavoidable challenge worth exploring](https://pmc.ncbi.nlm.nih.gov/articles/PMC12326561/)
- [Bayesian hypothesis testing and estimation under the marginalized random-effects meta-analysis model](https://pmc.ncbi.nlm.nih.gov/articles/PMC8858292/)
- [A penalization approach to random-effects meta-analysis](https://pmc.ncbi.nlm.nih.gov/articles/PMC8792303/)
- [Jointly pooling aggregated effect sizes and their standard errors from studies with continuous clinical outcomes](https://onlinelibrary.wiley.com/doi/10.1002/bimj.202100108)
- [Heterogeneity estimation in meta-analysis of standardized mean differences when the distribution of random effects departs from normal: A Monte Carlo simulation study](https://pmc.ncbi.nlm.nih.gov/articles/PMC9843903/)
- [Meta-analysis with Robust Variance Estimation: Expanding the Range of Working Models](https://pubmed.ncbi.nlm.nih.gov/33961175/)
- [A Direct Variance Estimation (DiVE) for Meta-Analysis of Median Differences](https://arxiv.org/html/2605.23208v2)
- [Software to Conduct a Meta-Analysis and Network Meta-Analysis](https://pubmed.ncbi.nlm.nih.gov/34550594/)
- [RIMeta: An R shiny tool for estimating the reference interval from a meta-analysis](https://pmc.ncbi.nlm.nih.gov/articles/PMC10164051/)

## Otros temas de interés

### Meta-análisis de modelos de predicción

- [A framework for meta-analysis of prediction model studies with binary and time-to-event outcomes](https://journals.sagepub.com/doi/10.1177/0962280218785504)
- [A guide to systematic review and meta-analysis of prediction model performance](https://www.bmj.com/content/356/bmj.i6460)

### Análisis de supervivencia en R

- [Playlist de YouTube sobre análisis de supervivencia](https://www.youtube.com/playlist?list=PLqzoL9-eJTNDdnKvep_YHIwk2AMqHhuJ0)

### Modelos de predicción en R

- Libros de Frank E. Harrell Jr.: [hbiostat.org](https://hbiostat.org/)

### LLMs desde cero (Python)

- Libro: *Build a Large Language Model* de Sebastian Raschka ([PDF en este repositorio](resources/LLMs%20from%20scratch.pdf))
- Repositorio del libro: [LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)

### Curso de limpieza de datos

- [Data Cleaning en Coursera](https://www.coursera.org/learn/data-cleaning)
