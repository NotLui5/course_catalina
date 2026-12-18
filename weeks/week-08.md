# Semana 8 – Matemáticas y extensiones del meta-análisis

## Objetivo de la semana
Al terminar esta semana vas a conocer con más profundidad las matemáticas detrás del meta-análisis, incluyendo la estimación de τ², los modelos bayesianos, el meta-análisis de datos individuales y los modelos de varianza robusta, para que puedas elegir el método adecuado según tu pregunta de investigación.

## ¿Qué vamos a ver?
Esta semana profundizamos en los métodos avanzados que complementan el meta-análisis estándar. No es necesario dominar todos los cálculos a mano, pero sí entender cuándo y por qué se usan estas extensiones.

## Guía paso a paso para esta semana

### Paso 1: Estimación de τ² y sus métodos (45 min)
1. Lee sobre los métodos de estimación de τ²: DerSimonian-Laird (DL), REML, ML, Hunter-Schmidt (HS), Hedges (HE), Sidik-Jonkman (SJ), Paul-Mendel (PM).
2. Compara las propiedades de cada método con muestras pequeñas y grandes.
3. Identifica por qué REML es frecuentemente recomendado.
4. Lee el artículo: [Methods to estimate the between-study variance and to calculate uncertainty in the estimated overall effect](../resources/Methods%20to%20estimate%20the%20between-study%20variance%20and%20to%20calculate%20uncertainty%20in%20the%20estimated%20ove.pdf).
5. En R, prueba cambiar el método en `rma()` con `method = "DL"`, `method = "REML"`, `method = "SJ"` y compara los resultados.

### Paso 2: Meta-análisis bayesiano (45 min)
1. Lee qué es un meta-análisis bayesiano y en qué se diferencia del frecuentista.
2. Entiende los conceptos de prior, verosimilitud y posterior.
3. Lee el artículo: [Bayesian hypothesis testing and estimation under the marginalized random-effects meta-analysis model](https://pmc.ncbi.nlm.nih.gov/articles/PMC8858292/).
4. Opcional: instala el paquete `metaBMA` o `brms` y explora un ejemplo.
5. Reflexiona: ¿cuándo tiene sentido usar un enfoque bayesiano?

### Paso 3: Meta-análisis de datos individuales (IPD) (45 min)
1. Lee qué es un meta-análisis de datos individuales (IPD) y cuándo es preferido al agregado.
2. Lee el artículo: [An Introduction to Individual Participant Data Meta-analysis](https://pmc.ncbi.nlm.nih.gov/articles/PMC10256124/).
3. Identifica las ventajas: análisis consistentes, subgrupos con más poder, modelos más flexibles.
4. Identifica las desventajas: obtención de datos más difícil, más tiempo, más complejidad.
5. Escribe una pregunta de investigación donde IPD sería claramente mejor que datos agregados.

### Paso 4: Modelos de varianza robusta (30 min)
1. Lee sobre Robust Variance Estimation (RVE) para meta-análisis con efectos correlacionados.
2. Lee el artículo: [Meta-analysis with Robust Variance Estimation: Expanding the Range of Working Models](https://pubmed.ncbi.nlm.nih.gov/33961175/).
3. Identifica situaciones donde RVE es útil: múltiples resultados por estudio, múltiples comparaciones.
4. Opcional: explora el paquete `robumeta` en R.

### Paso 5: Otros tipos de meta-análisis (30 min)
1. Lee sobre meta-análisis de estudios de series temporales interrumpidas:
   - [Evaluation of statistical methods used to meta-analyse results from interrupted time series studies: A simulation study](https://pmc.ncbi.nlm.nih.gov/articles/PMC10946504/).
   - [Comparison of statistical methods used to meta-analyse results from interrupted time series studies: an empirical study](https://pmc.ncbi.nlm.nih.gov/articles/PMC10858609/).
2. Lee sobre meta-análisis de modelos de predicción:
   - [A framework for meta-analysis of prediction model studies with binary and time-to-event outcomes](https://journals.sagepub.com/doi/10.1177/0962280218785504).
   - [A guide to systematic review and meta-analysis of prediction model performance](https://www.bmj.com/content/356/bmj.i6460).
3. Anota qué tipo de meta-análisis se acerca más a tu área de interés.

### Paso 6: Discutir limitaciones y próximos pasos (15 min)
1. Escribe una lista de las limitaciones del meta-análisis que has aprendido.
2. Identifica qué métodos necesitas aprender más a fondo.
3. Prepara preguntas para la sesión interactiva del sábado.

## Recursos recomendados
- Lectura: [Methods to estimate the between-study variance and to calculate uncertainty in the estimated overall effect](../resources/Methods%20to%20estimate%20the%20between-study%20variance%20and%20to%20calculate%20uncertainty%20in%20the%20estimated%20ove.pdf).
- Lectura: [Bayesian hypothesis testing and estimation under the marginalized random-effects meta-analysis model](https://pmc.ncbi.nlm.nih.gov/articles/PMC8858292/).
- Lectura: [An Introduction to Individual Participant Data Meta-analysis](https://pmc.ncbi.nlm.nih.gov/articles/PMC10256124/).
- Lectura: [Meta-analysis with Robust Variance Estimation: Expanding the Range of Working Models](https://pubmed.ncbi.nlm.nih.gov/33961175/).
- Artículos opcionales sobre series temporales interrumpidas y modelos de predicción (ver arriba).

## Tarea corta para reforzar
1. Ajusta un modelo de efectos aleatorios con `method = "DL"` y `method = "REML"` usando `dat.bcg`.
2. Compara el τ² estimado, I² y el efecto combinado entre ambos métodos.
3. Elige uno de los temas avanzados (bayesiano, IPD o RVE) y resume en 5 líneas cuándo se usa.

## Tiempo estimado de estudio fuera de clase
Entre 4 y 5 horas distribuidas durante la semana.

## Consejo de la semana
No necesitas ser experto en todos los métodos avanzados, pero sí saber que existen y cuándo pedir ayuda especializada.
