# Semana 9 – Del análisis a la publicación: redacción, reporte y proyecto final

## Objetivo de la semana
Al terminar esta semana vas a tener redactado un reporte corto de meta-análisis (introducción, métodos, resultados, discusión) basado en un mini proyecto estudiantil, y vas a conocer las guías principales de reporte y los pasos para publicar.

## ¿Qué vamos a ver?
El curso termina convirtiendo código y gráficos en un manuscrito coherente. Revisamos cómo reportar métodos y resultados de forma transparente, cómo elegir una revista y cómo responder a los revisores.

## Guía paso a paso para esta semana

### Paso 1: Estructurar el manuscrito (30 min)
1. Repasa la estructura clásica: Título, Resumen, Introducción, Métodos, Resultados, Discusión, Referencias.
2. Para cada sección anota su función en una frase.
3. Lee el checklist PRISMA 2020 for Abstracts.

### Paso 2: Redactar la sección de Métodos (45 min)
1. Incluye las fechas de búsqueda.
2. Lista las bases de datos y la cadena de búsqueda.
3. Describe los criterios PICO/PECO y de inclusión/exclusión.
4. Menciona la herramienta de riesgo de sesgo usada.
5. Especifica la medida de tamaño del efecto, el modelo de combinación, los estadísticos de heterogeneidad y el software/paquetes.
6. Escribe el Methods usando R Markdown o Quarto para que el texto y el código vayan juntos.

### Paso 3: Redactar la sección de Resultados (45 min)
1. Presenta el diagrama de flujo PRISMA.
2. Incluye una tabla de características de los estudios.
3. Muestra el forest plot.
4. Reporta el efecto combinado, su intervalo de confianza, Q, I² y τ².
5. Reporta los análisis de subgrupos o sensibilidad.
6. Presenta el funnel plot y la evaluación de sesgo de publicación.

### Paso 4: Interpretar y discutir los hallazgos (30 min)
1. Resume el hallazgo principal en lenguaje claro.
2. Compara tus resultados con la literatura existente.
3. Discute las limitaciones: riesgo de sesgo, heterogeneidad, generalizabilidad.
4. Menciona las implicaciones prácticas o para la política.
5. Sugiere estudios futuros.

### Paso 5: Preparar figuras y tablas (30 min)
1. Revisa las guías de la revista objetivo sobre resolución, fuentes y formatos.
2. Asegúrate de que los forest plots tengan etiquetas legibles.
3. Guarda las figuras como PNG o TIFF de alta resolución.
4. Revisa que las tablas tengan pies de tabla claros.

### Paso 6: Realizar el mini proyecto final (60-90 min)
1. Elige un conjunto de datos pequeño (el instructor te dará uno, o usa `dat.bcg` de `metafor`).
2. Escribe un protocolo de una página con tu pregunta PICO/PECO y criterios de inclusión.
3. En R/R Markdown:
   - calcula los tamaños del efecto;
   - ajusta y reporta un modelo de efectos aleatorios;
   - produce un forest plot y un funnel plot;
   - ejecuta un análisis de subgrupos o de sensibilidad.
4. Redacta un reporte de cuatro secciones (Introducción, Métodos, Resultados, Discusión) de máximo 1,500 palabras.
5. Comparte tu reporte con un compañero para recibir retroalimentación antes de entregarlo.

### Paso 7: Planificar la publicación (20 min)
1. Elige una revista objetivo en tu área.
2. Revisa las instrucciones para autores.
3. Considera la autoría, el conflicto de intereses y la disponibilidad de datos.
4. Anota los pasos para responder a los revisores.

## Recursos recomendados
- Lectura: [PRISMA 2020 for Abstracts checklist](http://prisma-statement.org/Extensions/Abstracts.aspx).
- Lectura: [Doing Meta-Analysis in R – Reporting and interpretation](https://bookdown.org/MathiasHarrer/Doing_Meta_Analysis_in_R/reporting.html).
- Lectura: [Viechtbauer, metafor.pdf](../resources/Viechtbauer%2C%20metafor.pdf), ejemplos de reporte.
- Herramienta: R Markdown o Quarto para combinar texto, código y resultados.

## Tarea corta para reforzar (mini proyecto final)
1. Elige un pequeño conjunto de datos.
2. Escribe un protocolo de una página con pregunta PICO/PECO y criterios de inclusión.
3. En R/R Markdown:
   - calcula tamaños del efecto;
   - ajusta un modelo de efectos aleatorios;
   - produce un forest plot y un funnel plot;
   - ejecuta un análisis de subgrupos o de sensibilidad.
4. Redacta un reporte de cuatro secciones de máximo 1,500 palabras.
5. Pide retroalimentación a un compañero y entrégalo al instructor.

## Meta final del curso
Al terminar la semana 9 deberías sentirte cómodo usando R para limpiar y visualizar datos, entender los conceptos centrales y las matemáticas del meta-análisis, saber seguir las guías PRISMA, y poder usar el paquete `metafor` para producir un análisis reproducible que pueda enviarse a publicación.

## Tiempo estimado de estudio fuera de clase
Entre 5 y 7 horas distribuidas durante la semana, porque incluye el mini proyecto final.

## Consejo de la semana
Tu primer borrador no necesita ser perfecto; necesita ser completo y transparente. Las revisiones vienen después.
