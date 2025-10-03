# Informe Subactividad 2.2: Análisis de Datos con Spark

## 1. Introducción

En esta subactividad se generó, limpió, integró y analizó un dataset sintético de usuarios, productos y órdenes utilizando PySpark. El objetivo fue aplicar operaciones de filtrado, transformación y agregación sobre grandes volúmenes de datos, y visualizar los resultados para extraer conclusiones relevantes.

## 2. Proceso de trabajo

- **Generación de datos sintéticos**: Se crearon 100,000 usuarios, 5,000 productos y 1,000,000 órdenes con la librería Faker.
- **Limpieza de datos**: Se eliminaron duplicados y nulos, se corrigieron direcciones y fechas, y se extrajeron componentes temporales (día, mes, año).
- **Integración**: Los DataFrames de usuarios, productos y órdenes se integraron mediante joins.
- **Análisis exploratorio y avanzado**: Se realizaron múltiples agregaciones y visualizaciones para responder preguntas de negocio.

## 3. Principales análisis y resultados

### 3.1 Días del mes con más ventas

- Se identificaron los días con mayor cantidad de órdenes.
- ![Gráfica](grafica_dias_mas_ventas.png)

### 3.2 Precio promedio de compra por año

- Se analizó la evolución del precio promedio de compra a lo largo de los años.
- ![Gráfica](grafica_precio_promedio_año.png)

### 3.3 Total vendido por categoría de producto

- Se visualizó el total de productos vendidos por cada categoría.
- ![Gráfica](grafica_total_vendido_categoria.png)

### 3.4 Usuarios con más compras

- Se identificaron los usuarios más activos en compras.
- ![Gráfica](grafica_usuarios_mas_compras.png)

### 3.5 Gasto promedio por usuario

- Se calculó el gasto
  promedio de los usuarios con mayor gasto.
- ![Gráfica](grafica_gasto_promedio_usuario.png)

### 3.6 Tendencia mensual de ventas

- Se observó la evolución de las ventas mes a mes.
- ![Gráfica](grafica_tendencia_mensual_ventas.png)

## 4. Exportación de datos

Se exportó un subconjunto limpio del dataset transformado en `subconjunto_limpio.csv`, listo para análisis adicionales o visualización externa.

## 5. Conclusiones

- El uso de Spark permitió procesar y analizar grandes volúmenes de datos de manera eficiente.
- Las visualizaciones generadas facilitan la interpretación de tendencias y patrones de consumo.
- El proceso de limpieza y exportación asegura la calidad y utilidad del dataset para futuros trabajos.

---

**Autor:** Mateo Aguirre Ocampo
**Fecha:** 3 de octubre de 2025
