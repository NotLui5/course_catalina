# Semana 4 – Fundamentos del meta-análisis: tamaños del efecto y medidas de precisión

## Objetivo de la semana
Al terminar esta semana vas a entender qué es un tamaño del efecto, cuándo usar diferencia de medias, diferencia de medias estandarizada, odds ratio y riesgo relativo, y cómo calcular intervalos de confianza.

## ¿Qué vamos a ver?
Un meta-análisis combina los resultados de varios estudios. Antes de combinar nada necesitamos una medida común: el tamaño del efecto. Esta semana aprendemos las medidas más comunes y cómo elegir entre ellas.

## Guía paso a paso para esta semana

### Paso 1: Entender por qué no podemos combinar p-valores o medias crudas (30 min)
1. Lee un ejemplo de dos estudios con escalas diferentes.
2. Reflexiona: si un estudio mide dolor de 0 a 10 y otro de 0 a 100, ¿tiene sentido promediar las medias?
3. Escribe en una nota: la meta-análisis necesita una medida estandarizada que sea comparable entre estudios.

### Paso 2: Distinguir resultados continuos y dicotómicos (20 min)
1. Identifica en tu área de interés si los resultados típicos son continuos (por ejemplo, presión arterial) o dicotómicos (por ejemplo, curación sí/no).
2. Clasifica al menos cinco medidas de resultado que conozcas.

### Paso 3: Aprender la diferencia de medias (MD) (45 min)
1. Lee la fórmula de MD para dos grupos.
2. Identifica cuándo es apropiada: cuando todos los estudios usan la misma escala.
3. Calcula la MD y su error estándar a mano con un ejemplo sencillo.
4. En R, repite el cálculo para verificar.

### Paso 4: Aprender la diferencia de medias estandarizada (SMD) (45 min)
1. Lee las fórmulas de Cohen’s d y Hedges’ g.
2. Comprende por qué se usa cuando las escalas difieren entre estudios.
3. Calcula Hedges’ g a partir de una media, desviación estándar y tamaño muestral en dos grupos.
4. Interpreta el valor: ¿qué significa un g de 0.3, 0.5 o 0.8?

### Paso 5: Aprender odds ratio (OR) y riesgo relativo (RR) (45 min)
1. Construye una tabla 2×2 con resultados dicotómicos.
2. Calcula OR a mano.
3. Calcula RR a mano.
4. Calcula el log(OR) y su error estándar.
5. Reflexiona: ¿cuándo prefieres OR sobre RR?

### Paso 6: Calcular intervalos de confianza (30 min)
1. Repasa la fórmula del intervalo de confianza del 95 %: estimado ± 1.96 × error estándar.
2. Calcula el intervalo de confianza para MD, SMD y log(OR).
3. Compara los resultados con los que obtienes usando R.

### Paso 7: Conectar dirección y magnitud del efecto (20 min)
1. Escribe una frase que describa un efecto positivo pequeño.
2. Escribe otra que describa un efecto negativo grande.
3. Discute con un compañero: la dirección y la magnitud son cosas distintas.

## Recursos recomendados
- Lectura: [Doing Meta-Analysis in R – Effect sizes](https://bookdown.org/MathiasHarrer/Doing_Meta_Analysis_in_R/effects.html).
- Lectura: [Viechtbauer, metafor.pdf](../resources/Viechtbauer%2C%20metafor.pdf), secciones sobre medidas de tamaño del efecto.
- Lectura: [A guide to appropriately planning and conducting meta-analyses: part 2](https://esskajournals.onlinelibrary.wiley.com/doi/10.1007/s00167-023-07328-9).
- Diapositivas: `Assignment Effect size.pptx` en este repositorio.

## Tarea corta para reforzar
1. Abre las diapositivas `Assignment Effect size.pptx` y revisa las fórmulas de MD, SMD, OR y RR.
2. Para un ejemplo continuo, calcula Hedges’ g a mano (o en R) a partir de media, desviación estándar y tamaño muestral en dos grupos.
3. Para un ejemplo binario, calcula un odds ratio y su log-error estándar a partir de una tabla 2×2.
4. Escribe una frase explicando cuándo prefieres SMD sobre MD.

## Tiempo estimado de estudio fuera de clase
Entre 3 y 4 horas distribuidas durante la semana.

## Consejo de la semana
Cada tamaño del efecto debe ir acompañado de una medida de precisión (error estándar o varianza). No se puede combinar un punto estimado solo.
