# Actividad Final: Procesamiento Distribuido de Grandes Volúmenes de Datos

## Objetivo

Comprender y aplicar los principios fundamentales del procesamiento de grandes volúmenes de datos mediante enfoques distribuidos, utilizando MapReduce y Apache Spark, con datasets representativos de Big Data.

**Tiempo estimado:** 8 Horas  
**Valor porcentual:** 25 %

---

## Subactividad 2.1: Programación con MapReduce

### Nombre

Procesamiento distribuido con MapReduce

### Descripción

Los estudiantes deberán diseñar e implementar un proceso de MapReduce (en Python) para analizar un conjunto de datos extenso, aplicando transformaciones y agregaciones sobre información textual o numérica.

### Instrucciones

1. Utiliza un dataset de texto amplio o numérico (ver sugerencias abajo).
2. Desarrolla un programa que:
   - Realice una operación tipo conteo (ej. frecuencia de palabras, productos vendidos por región, etc.).
   - Implemente correctamente las funciones de map y reduce.
3. Ejecuta el programa en Colaboratory.
4. Documenta los resultados y el flujo de ejecución en un informe técnico breve.

### Criterios de Evaluación (0.0 – 2.5)

| Criterio                                 | Descripción                                           | Puntaje máximo |
| ---------------------------------------- | ----------------------------------------------------- | :------------: |
| Implementación de funciones map y reduce | Lógica correcta, modular y eficiente                  |      2.0       |
| Funcionamiento del sistema               | Flujo completo con entrada, procesamiento y salida    |      1.0       |
| Análisis de resultados                   | Claridad en la interpretación de los datos procesados |      1.0       |
| Documentación y presentación             | Informe técnico coherente y completo (máx. 3 páginas) |      1.0       |
| **Total**                                |                                                       |    **5.0**     |

---

## Subactividad 2.2: Procesamiento con Apache Spark

### Nombre

Análisis distribuido de datos con Apache Spark

### Descripción

El objetivo es realizar un análisis distribuido usando Apache Spark sobre un dataset grande. El estudiante puede generar su propio dataset sintético o usar uno público. Se espera realizar transformaciones, agregaciones y visualizaciones básicas de los resultados.

### Instrucciones

1. Selecciona o genera un dataset de gran tamaño:
   - Puede ser generado sintéticamente (por ejemplo, 1 millón de registros con Faker).
   - O puede usarse uno real de las fuentes sugeridas (ver abajo).
2. Carga los datos en Apache Spark (usando PySpark).
3. Realiza al menos:
   - Limpieza básica de datos.
   - Agregaciones (ej. promedio, máximo, agrupación por categoría).
   - Operaciones de filtrado y transformación.
   - Exporta un subconjunto limpio del dataset transformado.
4. Documenta el proceso y presenta los principales hallazgos.

### Criterios de Evaluación

| Criterio                           | Descripción                                       | Puntaje máximo |
| ---------------------------------- | ------------------------------------------------- | :------------: |
| Uso correcto de Apache Spark       | Carga, procesamiento y transformaciones aplicadas |      2.0       |
| Pertinencia de las operaciones     | Agregaciones útiles, filtros lógicos, exportación |      1.5       |
| Documentación y presentación       | Claridad, estructura del informe, justificación   |      1.0       |
| Escalabilidad y tamaño del dataset | Volumen adecuado para trabajo en Spark (>100,000) |      0.5       |
| **Total**                          |                                                   |    **5.0**     |

---

## Recursos de Apoyo

- [Amazon review data](https://nijianmo.github.io/amazon/index.html)
- [TLC Trip Record Data - TLC](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
- [Planet OSM](https://planet.openstreetmap.org/)
- [Kaggle: Open Datasets](https://www.kaggle.com/datasets?search=big+data)
- [Common Crawl](https://commoncrawl.org/)

---

## Producto a entregar

- **Formato:** Un informe en PDF de máximo 5 páginas, con visualizaciones integradas, redacción clara, estructura profesional y referencias a las herramientas utilizadas.
- **Notebook:** Con códigos y limpieza.
