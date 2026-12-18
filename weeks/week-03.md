# Semana 3 – R desde cero (3/3): Limpieza, visualización y control de versiones

## Objetivo de la semana
Al terminar esta semana vas a poder limpiar un conjunto de datos reales (valores faltantes, factores, recodificación), producir gráficos básicos con `ggplot2` y configurar un flujo de trabajo reproducible con Git.

## ¿Qué vamos a ver?
Los datos crudos casi nunca están listos para analizar. Esta semana cerramos la parte introductoria de R: limpiamos variables, visualizamos patrones y aprendemos a guardar el historial de cambios con Git.

## Guía paso a paso para esta semana

### Paso 1: Identificar y manejar valores faltantes (45 min)
1. Abre `data/data_clean.csv` del proyecto.
2. Usa `summary()` para ver cuántos `NA` tiene cada columna.
3. Practica `is.na()`, `na.omit()` y `drop_na()`.
4. Decide con criterio qué hacer con los faltantes:
   - eliminar la fila,
   - eliminar la columna,
   - dejar el `NA` si no afecta el análisis.
5. Documenta tu decisión en un comentario dentro del script.

### Paso 2: Trabajar con factores (45 min)
1. Identifica las columnas categóricas de tu tabla.
2. Convierte una columna a factor con `factor()`.
3. Revisa los niveles con `levels()`.
4. Ordena los niveles con `fct_relevel()` si el orden importa.
5. Recodifica niveles con `fct_recode()` si los nombres no son claros.

### Paso 3: Recodificar variables (30 min)
1. Usa `ifelse()` para crear una variable binaria.
2. Usa `case_when()` cuando haya más de dos condiciones.
3. Ejemplo: crea una variable `periodo` que sea `"antes_2020"` si `año < 2020` y `"2020_o_despues"` si no.

### Paso 4: Visualizar datos con ggplot2 (60 min)
1. Al inicio del script carga `library(ggplot2)`.
2. Construye tres gráficos:
   - un diagrama de dispersión de `media` versus `año`, coloreado por `grupo`;
   - un histograma de `media`;
   - un boxplot de `media` por `grupo`.
3. Personaliza títulos y ejes con `labs()`.
4. Prueba `theme_minimal()` u otro tema que te guste.
5. Guarda el gráfico con `ggsave("figuras/plot_semana3.png", width = 8, height = 6)`.

### Paso 5: Configurar Git para tu proyecto (45 min)
1. Instala Git si no lo tienes ([happygitwithr.com](https://happygitwithr.com/)).
2. En RStudio, ve a `Tools → Version Control → Project Setup` y elige Git.
3. Crea un repositorio en GitHub o GitLab.
4. Desde la pestaña Git de RStudio:
   - selecciona los archivos que quieres guardar,
   - escribe un mensaje de commit claro, por ejemplo "Agrega limpieza y gráficos semana 3",
   - haz push al repositorio remoto.

### Paso 6: Organizar el proyecto (15 min)
1. Crea la carpeta `figuras/` para guardar gráficos.
2. Asegúrate de tener:
   - `data/` con los datos originales,
   - `scripts/` con tu código,
   - `figuras/` con tus gráficos.
3. Agrega un archivo `.gitignore` si no existe, para no subir archivos grandes o temporales.

## Recursos recomendados
- Lectura: [R for Data Science – Tidy data y visualización](https://r4ds.had.co.nz/) (capítulos 5, 12 y 15).
- Cheatsheet: [ggplot2 cheatsheet](https://rstudio.github.io/cheatsheets/data-visualization.pdf).
- Lectura: [Happy Git and GitHub for the useR](https://happygitwithr.com/) (capítulos 1–9).
- Video: [Coursera – Getting and Cleaning Data](https://www.coursera.org/learn/data-cleaning).

## Tarea corta para reforzar
1. Abre `data/data_clean.csv`.
2. Convierte una columna categórica a factor con niveles ordenados.
3. Crea una variable binaria con `ifelse()` o `case_when()`.
4. Haz un diagrama de dispersión de `media` versus `año`, coloreado por `grupo`.
5. Guarda el gráfico en `figuras/plot_semana3.png`.
6. Haz un commit con un mensaje descriptivo y súbelo a tu repositorio.

## Tiempo estimado de estudio fuera de clase
Entre 3 y 4 horas distribuidas durante la semana.

## Consejo de la semana
Mantén una carpeta `data/` con los datos originales que nunca toques, y un script que documente cada decisión de limpieza.
