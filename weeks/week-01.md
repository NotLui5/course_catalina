# Semana 1 – R desde cero (1/3): Instalación, RStudio y objetos básicos

## Objetivo de la semana
Al terminar esta semana vas a tener R y RStudio instalados (o una cuenta en Posit Cloud), vas a saber qué son los proyectos, y vas a poder crear y manipular vectores, matrices y data frames. También vas a saber cómo pedir ayuda dentro de R.

## ¿Qué vamos a ver?
R es un lenguaje pensado para estadística e investigación reproducible. En esta primera semana nos familiarizamos con la interfaz de RStudio y aprendemos a escribir y ejecutar comandos, porque a partir de la semana 2 vamos a empezar a trabajar con datos reales.

## Guía paso a paso para esta semana

### Paso 1: Instalar R y RStudio (30-45 min)
1. Ve al sitio oficial de [CRAN](https://cran.r-project.org/) y descarga la última versión de R para tu sistema operativo.
2. Instálalo con las opciones por defecto.
3. Ve a [posit.co/downloads](https://posit.co/downloads/) y descarga RStudio Desktop (versión gratuita).
4. Abre RStudio y verifica que en la consola aparezca la versión de R.

### Paso 2: Crear un proyecto en RStudio (15 min)
1. En RStudio, ve a `File → New Project → New Directory → New Project`.
2. Nombra el proyecto `course_catalina` y guárdalo en una carpeta que recuerdes.
3. Dentro del proyecto crea dos carpetas: `data/` y `scripts/`.
   - `data/` va a guardar los archivos originales (que no editarás a mano).
   - `scripts/` va a guardar tu código de R.

### Paso 3: Conocer los paneles de RStudio (15 min)
- **Source**: donde escribes y guardas tus scripts.
- **Console**: donde se ejecutan los comandos.
- **Environment/History**: variables y comandos recientes.
- **Files/Plots/Packages/Help**: archivos, gráficos, paquetes y ayuda.

### Paso 4: Aprender la sintaxis básica (45-60 min)
1. Abre un nuevo script (`File → New File → R Script`) y guárdalo como `scripts/01_intro.R`.
2. Practica asignación con `<-`, funciones, argumentos y comentarios con `#`.
3. Crea estos objetos y revisa su clase con `class()`:
   - un vector numérico de 5 valores,
   - un vector de texto con 5 nombres,
   - un vector lógico,
   - una matriz pequeña,
   - un data frame con al menos dos columnas.
4. Usa `str()`, `head()`, `summary()`, `length()`, `nrow()` y `ncol()` para inspeccionar los objetos.

### Paso 5: Saber pedir ayuda (15 min)
1. Lee la ayuda de una función con `?mean` o `help(mean)`.
2. Busca el error exacto en Google o en foros como Stack Overflow.
3. Guarda en un documento de texto los tres atajos de ayuda que más te sirvan.

## Recursos recomendados
- Lectura: [R for Data Science – Introducción](https://r4ds.had.co.nz/) (gratis en línea).
- Lectura: [Posit Cloud – Primeros pasos con R y RStudio](https://posit.cloud/learn/primers/1.2).
- Video: [Instructions to start coding in R](https://www.youtube.com/watch?v=sV5lwAJ7vnQ).
- Práctica: paquete `swirl`, curso “R Programming” (`install.packages("swirl")`).

## Tarea corta para reforzar
1. Instala R y RStudio (o abre Posit Cloud).
2. Crea el proyecto `course_catalina` y las carpetas `data/` y `scripts/`.
3. En un script, crea un vector numérico, un vector de texto y un data frame que los combine.
4. Calcula la media del vector numérico y usa `?mean` para leer la ayuda.
5. Toma una captura de tu consola o guarda el script como evidencia de avance.

## Tiempo estimado de estudio fuera de clase
Entre 2 y 3 horas distribuidas durante la semana.

## Consejo de la semana
Guarda cada comando en un script. La reproducibilidad empieza el primer día.
