# Semana 5 – Modelos de meta-análisis: combinación de efectos y heterogeneidad

## Objetivo de la semana
Al terminar esta semana vas a entender los modelos de efectos fijos y efectos aleatorios, vas a saber cuantificar la heterogeneidad (Q, I², τ²) y vas a poder leer e interpretar un forest plot.

## ¿Qué vamos a ver?
Una vez que tenemos tamaños del efecto los combinamos. El modelo que elijamos depende de si creemos que todos los estudios estiman un mismo efecto verdadero o una distribución de efectos verdaderos. Esta semana comparamos los dos modelos principales y aprendemos a describir la variabilidad entre estudios.

## Guía paso a paso para esta semana

### Paso 1: Entender el modelo de efectos fijos (45 min)
1. Lee la definición: hay un solo efecto verdadero y las diferencias observadas se deben solo al error muestral.
2. Escribe con tus palabras: ¿qué supone este modelo sobre los estudios incluidos?
3. Identifica una situación clínica o de tu área donde este supuesto pudiera ser razonable.

### Paso 2: Entender el modelo de efectos aleatorios (45 min)
1. Lee la definición: los efectos verdaderos varían entre estudios, y las diferencias observadas reflejan error muestral más varianza entre estudios (τ²).
2. Compara el modelo de efectos aleatorios con el de efectos fijos usando la imagen `REML VS FIXED.jpg`.
3. Escribe una analogía con tus palabras: por ejemplo, medir la estatura en varias escuelas.

### Paso 3: Decidir cuándo usar cada modelo (30 min)
1. Revisa las discusiones del artículo sobre métodos para estimar la varianza entre estudios.
2. Escribe una regla práctica: cuando los estudios difieren en población, intervención o diseño, el modelo de efectos aleatorios suele ser más apropiado.
3. Anota una excepción: cuando todos los estudios son idénticos en diseño y población, el modelo de efectos fijos puede usarse.

### Paso 4: Aprender el estadístico Q y su p-valor (30 min)
1. Lee la fórmula del estadístico Q.
2. Interpreta su p-valor: si es pequeño, hay evidencia de heterogeneidad.
3. Calcula Q a mano con un ejemplo de tres estudios.
4. Reflexiona: ¿por qué Q tiene limitaciones cuando hay pocos estudios?

### Paso 5: Aprender I² (30 min)
1. Lee la fórmula de I².
2. Interpreta los valores típicos: 25 % baja, 50 % moderada, 75 % alta.
3. Escribe una interpretación propia de I² sin copiar frases.
4. Discute: ¿un I² alto invalida el meta-análisis?

### Paso 6: Aprender τ² (30 min)
1. Lee qué representa τ²: la cantidad absoluta de varianza entre estudios.
2. Compara τ² con I²: uno es absoluto y el otro relativo.
3. Lee sobre los métodos de estimación de τ²: DL, REML, ML, PM, SJ.
4. Anota cuándo se recomienda REML.

### Paso 7: Leer e interpretar un forest plot (30 min)
1. Observa un forest plot compartido por el instructor.
2. Identifica:
   - el efecto de cada estudio,
   - el intervalo de confianza de cada estudio,
   - el peso asignado a cada estudio,
   - el efecto combinado y su intervalo,
   - el diamante que representa el efecto combinado.
3. Escribe un párrafo interpretando el gráfico.

### Paso 8: Introducir intervalos de predicción (20 min)
1. Lee qué es un intervalo de predicción bajo un modelo de efectos aleatorios.
2. Compara el intervalo de confianza del efecto combinado con el intervalo de predicción.
3. Reflexiona: ¿por qué el intervalo de predicción suele ser más ancho?

## Recursos recomendados
- Lectura: [Doing Meta-Analysis in R – Pooling effect sizes](https://bookdown.org/MathiasHarrer/Doing_Meta_Analysis_in_R/pooling.html) y [Between-study heterogeneity](https://bookdown.org/MathiasHarrer/Doing_Meta_Analysis_in_R/heterogeneity.html).
- Lectura: [Methods to estimate the between-study variance and to calculate uncertainty in the estimated overall effect](../resources/Methods%20to%20estimate%20the%20between-study%20variance%20and%20to%20calculate%20uncertainty%20in%20the%20estimated%20ove.pdf).
- Lectura: [Heterogeneity in meta-analyses: an unavoidable challenge worth exploring](https://pmc.ncbi.nlm.nih.gov/articles/PMC12326561/).
- Imagen: `REML VS FIXED.jpg` en este repositorio.

## Tarea corta para reforzar
1. Escribe un párrafo corto explicando con tus palabras la diferencia entre los supuestos de efectos fijos y efectos aleatorios.
2. Dado un forest plot compartido por el instructor, identifica el efecto combinado, su intervalo de confianza, el valor de I² y los pesos de los estudios.
3. Discute con un compañero: si I² es 75 %, ¿significa que el meta-análisis no sirve? ¿Por qué sí o por qué no?

## Tiempo estimado de estudio fuera de clase
Entre 3.5 y 4.5 horas distribuidas durante la semana.

## Consejo de la semana
Un I² alto te dice que busques fuentes de heterogeneidad; no significa automáticamente que debas descartar el meta-análisis.
