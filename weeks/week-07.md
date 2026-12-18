# Semana 7 – Meta-análisis en R: el paquete `metafor`

## Objetivo de la semana
Al terminar esta semana vas a poder ajustar modelos de meta-análisis de efectos fijos y efectos aleatorios en R usando el paquete `metafor`, producir forest plots y funnel plots, y realizar análisis de subgrupos y meta-regresión.

## ¿Qué vamos a ver?
El paquete `metafor` de Wolfgang Viechtbauer es la herramienta más flexible para hacer meta-análisis en R. Esta semana pasamos de los cálculos a mano al código reproducible, para que tu análisis final pueda compartirse y publicarse.

## Guía paso a paso para esta semana

### Paso 1: Instalar y cargar `metafor` (15 min)
1. Abre RStudio y tu proyecto `course_catalina`.
2. Ejecuta en la consola:
   ```r
   install.packages("metafor")
   ```
3. Carga el paquete en tu script:
   ```r
   library(metafor)
   ```
4. Verifica la versión instalada con `packageVersion("metafor")`.

### Paso 2: Calcular tamaños del efecto con `escalc()` (45 min)
1. Carga los datos de ejemplo incluidos en `metafor`:
   ```r
   data(dat.bcg, package = "metafor")
   ```
2. Calcula log risk ratios y sus varianzas:
   ```r
   dat <- escalc(measure = "RR",
                 ai = tpos, bi = tneg,
                 ci = cpos, di = cneg,
                 data = dat.bcg)
   ```
3. Inspecciona el objeto resultante con `head(dat)` y `str(dat)`.
4. Prueba otras medidas: `"SMD"`, `"OR"`, `"MD"`.
5. Interpreta las columnas `yi` y `vi`.

### Paso 3: Ajustar modelos con `rma()` (45 min)
1. Ajusta un modelo de efectos fijos:
   ```r
   res.fe <- rma(yi, vi, data = dat, method = "FE")
   summary(res.fe)
   ```
2. Ajusta un modelo de efectos aleatorios:
   ```r
   res.re <- rma(yi, vi, data = dat, method = "REML")
   summary(res.re)
   ```
3. Compara ambas salidas y localiza:
   - el efecto combinado,
   - el intervalo de confianza,
   - el estadístico Q,
   - I²,
   - τ².
4. Escribe una interpretación de cada modelo con tus palabras.

### Paso 4: Crear e interpretar un forest plot (30 min)
1. Genera un forest plot básico:
   ```r
   forest(res.re)
   ```
2. Personaliza etiquetas de estudios:
   ```r
   forest(res.re, slab = paste(dat.bcg$author, dat.bcg$year))
   ```
3. Añade un título y ajusta el formato.
4. Guarda el gráfico con `png()`/`dev.off()` o con `ggplot2` si prefieres.

### Paso 5: Evaluar sesgo de publicación con funnel plot (30 min)
1. Genera un funnel plot:
   ```r
   funnel(res.re)
   ```
2. Interpreta el gráfico: simetría, estudios pequeños, vacíos.
3. Realiza la prueba de Egger con `regtest(res.re)`.
4. Escribe una conclusión sobre la presencia o ausencia de asimetría.

### Paso 6: Explorar heterogeneidad con subgrupos y meta-regresión (45 min)
1. Ajusta un modelo con un moderador:
   ```r
   res.sub <- rma(yi, vi, mods = ~ alloc, data = dat)
   summary(res.sub)
   ```
2. Interpreta el valor de I² dentro y entre subgrupos.
3. Prueba una meta-regresión continua, por ejemplo con `year`:
   ```r
   res.reg <- rma(yi, vi, mods = ~ year, data = dat)
   summary(res.reg)
   ```
4. Reflexiona: ¿la heterogeneidad se explica por la variable moderadora?

### Paso 7: Preparar un script reproducible (20 min)
1. Agrega comentarios que expliquen cada paso.
2. Registra la versión de R, `metafor` y otros paquetes.
3. Guarda el script como `scripts/07_metafor.R`.
4. Asegúrate de que otra persona pueda ejecutarlo desde cero.

## Recursos recomendados
- Sitio oficial: [metafor package website](https://www.metafor-project.org/).
- Lectura: [Viechtbauer, metafor.pdf](../resources/Viechtbauer%2C%20metafor.pdf).
- Lectura: [Doing Meta-Analysis in R – metafor](https://bookdown.org/MathiasHarrer/Doing_Meta_Analysis_in_R/metafor.html).
- Datos de práctica: `dat.bcg` y otros conjuntos incluidos en `metafor`.

## Tarea corta para reforzar
1. Instala `metafor` y carga `dat.bcg`.
2. Calcula log risk ratios con `escalc()`.
3. Ajusta un modelo de efectos aleatorios con `rma()` e imprime el resumen.
4. Crea un forest plot con etiquetas de estudios.
5. Genera un funnel plot y ejecuta `regtest()`.
6. Ajusta un modelo por subgrupos usando `alloc` e interpreta I² dentro y entre subgrupos.

## Tiempo estimado de estudio fuera de clase
Entre 4 y 5 horas distribuidas durante la semana.

## Consejo de la semana
Reporta siempre las llamadas exactas a las funciones de `metafor` y la versión del paquete en tu sección de Métodos, para que otros puedan reproducir el análisis.
