# Semana 2 – R desde cero (2/3): Importar, transformar y resumir datos

## Objetivo de la semana
Al terminar esta semana vas a poder importar datos, seleccionar y filtrar variables, crear nuevas columnas, resumir datos agrupados y ordenar tablas usando el paquete `dplyr`.

## ¿Qué vamos a ver?
Antes de hacer un meta-análisis necesitamos datos limpios y bien organizados. Esta semana aprendemos los verbos principales de `dplyr` para pasar de una tabla cruda a una tabla lista para analizar.

## Guía paso a paso para esta semana

### Paso 1: Instalar y cargar los paquetes que vamos a usar (15 min)
1. Abre RStudio y tu proyecto `course_catalina`.
2. En la consola ejecuta:
   ```r
   install.packages("tidyverse")
   install.packages("readxl")
   ```
3. Al inicio de tu script escribe:
   ```r
   library(tidyverse)
   library(readxl)
   ```

### Paso 2: Importar datos (30 min)
1. Descarga el archivo de ejemplo que compartirá el instructor (o crea un CSV con las columnas: `estudio`, `año`, `grupo`, `media`, `de`, `n`).
2. Guárdalo en la carpeta `data/` sin modificarlo.
3. Practica dos formas de importar:
   - Datos CSV con `read_csv("data/mis_datos.csv")`.
   - Datos Excel con `read_excel("data/mis_datos.xlsx")`.
4. Compara qué muestra `head()` y `str()` en cada caso.

### Paso 3: Filtrar, seleccionar y ordenar (45 min)
1. Con `filter()` quédate solo con las filas donde `n > 30`.
2. Con `select()` elige solo las columnas `estudio`, `año` y `media`.
3. Con `arrange()` ordena los estudios de menor a mayor año.
4. Guarda cada resultado en un objeto con un nombre claro, por ejemplo `datos_filtrados`.

### Paso 4: Crear y modificar variables (45 min)
1. Con `mutate()` crea una columna llamada `error_estandar = de / sqrt(n)`.
2. Con `rename()` cambia nombres de columnas a algo más claro, por ejemplo `de` a `desviacion_estandar`.
3. Con `ifelse()` o `case_when()` crea una variable categórica, por ejemplo `grupo_tamaño` que sea `"grande"` si `n >= 50` y `"pequeño"` si no.

### Paso 5: Resumir datos agrupados (45 min)
1. Usa `group_by(grupo)` seguido de `summarise()`.
2. Calcula dentro de cada grupo:
   - la media de `media`,
   - la desviación estándar de `media`,
   - la suma de `n`,
   - el número de estudios.
3. Prueba `ungroup()` y observa cómo cambia la salida.

### Paso 6: Encadenar todo con el operador pipe (30 min)
1. Escribe una sola cadena de comandos que:
   - importe los datos,
   - filtre filas,
   - seleccione columnas,
   - cree una nueva variable,
   - agrupe y resuma.
2. Guarda el resultado final en `data/data_clean.csv` con `write_csv()`.

## Recursos recomendados
- Lectura: [R for Data Science – Transformación de datos](https://r4ds.had.co.nz/transform.html).
- Cheatsheet: [dplyr cheatsheet](https://rstudio.github.io/cheatsheets/data-transformation.pdf).
- Práctica: ejercicios del curso [Introduction to R and Python](https://github.com/NotLui5/Introduction-to-R-and-python).

## Tarea corta para reforzar
1. Crea un CSV con 20 filas y las columnas `estudio`, `año`, `grupo`, `media`, `de`, `n`.
2. Impórtalo en R.
3. Usa `dplyr` para:
   - seleccionar `estudio`, `año`, `media`;
   - filtrar filas donde `n > 30`;
   - crear `error_estandar = de / sqrt(n)`;
   - agrupar por `grupo` y calcular la media de `media` y la suma de `n`.
4. Guarda el resultado como `data/data_clean.csv`.

## Tiempo estimado de estudio fuera de clase
Entre 2.5 y 3.5 horas distribuidas durante la semana.

## Consejo de la semana
Cuando un comando se hace largo, divídelo en varias líneas conectadas por pipes. La legibilidad es parte de la reproducibilidad.
