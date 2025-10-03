# Informe Técnico: Subactividad 2.1 – Programación con MapReduce

## 1. Introducción

El objetivo de esta subactividad es aplicar el paradigma de procesamiento distribuido MapReduce para analizar grandes volúmenes de datos textuales. Se utiliza Python y la librería NLTK para trabajar con el corpus Gutenberg, realizando el conteo de frecuencia de palabras.

## 2. Descripción del flujo de ejecución

1. **Carga de datos:** Se descarga y carga el corpus Gutenberg usando NLTK, obteniendo miles de líneas de texto.
2. **Preprocesamiento:** El texto se divide en líneas y se normaliza (minúsculas, eliminación de signos de puntuación).
3. **Función Map:** Se extraen palabras de cada línea y se asigna el valor 1 a cada ocurrencia.
4. **Función Reduce:** Se agregan los conteos de cada palabra usando un diccionario.
5. **Visualización:** Se muestran los resultados ordenados y se grafica el top 20 de palabras más frecuentes.

## 3. Implementación

El código se desarrolló en un notebook de Python, siguiendo la estructura modular de MapReduce. Se emplearon las funciones `map_function` y `reduce_function` para separar claramente las fases de transformación y agregación.

## 4. Resultados

- Las palabras más frecuentes en el corpus Gutenberg son principalmente artículos, preposiciones y pronombres en inglés, como "the", "and", "of", etc.
- La palabra "the" es la más frecuente, con una alta presencia en todos los textos analizados.

### Visualización

A continuación se muestra la gráfica de las 20 palabras más frecuentes:

![Top 20 palabras más frecuentes](top20_gutenberg.png)

## 5. Herramientas utilizadas

- **Python 3**
- **NLTK** para procesamiento de texto y acceso a corpus
- **Matplotlib** para visualización de resultados

## 6. Conclusiones y posibles mejoras

- El modelo MapReduce es eficiente y escalable para el conteo de palabras en grandes volúmenes de texto.
- Puede adaptarse fácilmente a otros tipos de datos y operaciones (por ejemplo, conteo de productos vendidos por región).
- Para corpus en español, se recomienda explorar fuentes alternativas más grandes que el corpus `cess_esp` de NLTK.
- El proceso puede paralelizarse para aprovechar infraestructuras distribuidas reales.

## 7. Referencias

- NLTK Project: https://www.nltk.org/
- Matplotlib: https://matplotlib.org/
- Proyecto Gutenberg: https://www.gutenberg.org/

---
