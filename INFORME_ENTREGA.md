# Informe individual — Panel descriptivo de indicadores macroeconómicos

**Autor/a:** [Hugo de la Torre Gil]  
**Fecha:** [08/12/2026]  
**Versión de los datos:** `datos/datos.csv`

## 1. Problema de negocio

El informe está dirigido a un observatorio económico, este se usará para analizar la evolución historica de la población, el desempleo en esta, la duración media de desempleo, su tasa de ahorro y el gasto de consumo. El marco temporal abarca desde Julio de 1967 hasta Abril de 2015.

## 2. Unidad de observación y alcance

 Cada fila (unidad de observación) representa un mes del calendario con indicadores macroeconómicos a nivel nacional en Estados Unidos. Como limitación, estos datos no muestran encuestas individuales y simplemente son datos históricos lo cual no nos permite hacer predicciones futuras ni análisis a tiempo real

 ### Tipos de datos:
 Las fechas se leen como texto (str), y el resto de variables como números, ya sean enteros o no, no hay ningun valor nulo dentro de las 574 filas.

 ### Unidades de medida:

 #### pce:
 miles de millones de dólares estadounidenses
 #### pop:
 miles de personas
 #### psavert:
 porcentaje de la tasa de ahorro por persona
 #### uempmed:
 media de desempleo, en semanas
 #### unemploy:
 numero de desempleados, en miles de personas 

## 3. Calidad de datos

No hay ausencia ni valores sospechosos en los datos, la decisión es mantener las 574 filas intactas.

## 4. Clasificación NOIR

| Variable | Escala NOIR | Justificación | Resumen apropiado | 
|---|---|---|---|
| **date** | **Intervalo** | Mide el tiempo en meses continuos. Distancias constantes con punto cero arbitrario en el calendario. | Mínimo, máximo y rango temporal | 
| **pce** | **Razón** | Cero absoluto (ausencia total de gasto) y permite comparaciones proporcionales. | Media, mediana, desviación estándar y cuartiles | 
| **pop** | **Razón** | Cero absoluto (ausencia de población) en recuento directo en miles de personas. | Media, mediana, desviación estándar y cuartiles | 
| **psavert** | **Razón** | Cero absoluto (0% de ahorro) expresado como tasa porcentual respecto al ingreso. | Media, mediana, desviación estándar y cuartiles | 
| **uempmed** | **Razón** | Cero absoluto (0 semanas en paro) en duración acumulada del desempleo. | Media, mediana, desviación estándar y cuartiles |
| **unemploy** | **Razón** | Cero absoluto (ausencia de desempleados) en recuento directo en miles de personas. | Media, mediana, desviación estándar y cuartiles |

## 5. EDA univariante

### Cualitativas 
No aplican variables cualitativas ni categóricas. El dataset está compuesto por series temporales cuantitativas agregadas a nivel nacional en Estados Unidos. ### Cuantitativas 
* **Centro y tendencia:** La tasa de ahorro (psavert) presenta una distribución centrada con una media del 7.94% y una mediana del 7.70% mensual. Por su parte, la duración mediana del desempleo (uempmed) muestra una mediana habitual de 7.50 semanas, aunque su media se sitúa en 8.61 semanas impulsada por periodos de recesión. 
* **Variabilidad:** La desviación estándar de psavert es de 3.12%. uempmed muestra mayor variabilidad con una desviación de 4.11 semanas. El desempleo total (unemploy) promedia 7,771.56 miles de personas con una desviación estándar de 2,641.96 miles de personas. 
* **Valores extremos:** psavert oscila entre un mínimo del 1.9% y un máximo del 17.0%. uempmed varía desde 4.0 semanas en épocas de expansión hasta un máximo de 25.2 semanas en crisis. El gasto de consumo (pce) crece desde 507.4 hasta 12,161.5 mil millones de dólares, y la población (pop) pasa de 198.71 a 320.89 millones de personas.

### Cuantitativas

* **Dispersión y singularidades:** La duración del desempleo (uempmed) oscila habitualmente entre 6.00 semanas (Q1) y 9.10 semanas (Q3), con un rango intercuartílico de 3.10 semanas. Los picos extremos de hasta 25.20 semanas no son anomalías de un solo mes, sino etapas continuas de crisis macroeconómica que generan ciclos de desempleo prolongado durante varios años.

## 6. Gráficos

* **Gráfico 1 (Línea temporal de uempmed):** Permite visualizar la evolución histórica de la duración mediana del desempleo desde 1967 hasta 2015\. Confirma la presencia de ciclos macroeconómicos claros, donde las crisis financieras provocan elevaciones abruptas en el tiempo que la población permanece sin empleo, alcanzando el máximo de 25.20 semanas tras la crisis de 2008.
* **Gráfico 2 (Histograma de psavert):** Ilustra la frecuencia de la tasa de ahorro personal. Confirma una tendencia central estable situada entre el 7% y el 8% de ahorro mensual, sin presencia de valores negativos ni sesgos caóticos en la distribución.
* **Gráfico 3 (Diagrama de caja de uempmed):** Muestra visualmente la estructura de cuartiles y la presencia de outliers. El 50 por ciento central de los datos se agrupa de forma compacta (IQR = 3.10 semanas), mientras que la cola de valores atípicos superiores ratifica la asimetría positiva provocada por las recesiones prolongadas.

## 7. Hallazgos principales

* **Gráfico 1 (Línea temporal de uempmed):** Permite visualizar la evolución histórica de la duración mediana del desempleo desde 1967 hasta 2015\. Confirma la presencia de ciclos macroeconómicos claros, donde las crisis financieras provocan elevaciones abruptas en el tiempo que la población permanece sin empleo, alcanzando el máximo de 25.20 semanas tras la crisis de 2008.
* **Gráfico 2 (Histograma de psavert):** Ilustra la frecuencia de la tasa de ahorro personal. Confirma una tendencia central estable situada entre el 7% y el 8% de ahorro mensual, sin presencia de valores negativos ni desviaciones caóticas en la distribución.
* **Gráfico 3 (Diagrama de caja de uempmed):** Muestra visualmente la estructura de cuartiles y la presencia de outliers. El 50 por ciento central de los datos se agrupa de forma compacta (IQR = 3.10 semanas), mientras que la cola de valores atípicos superiores ratifica la asimetría positiva provocada por las recesiones prolongadas.

## 8. Recomendación y límites

* **Recomendación prudente:** Se aconseja utilizar estos indicadores como marco de referencia histórico sobre cómo se comportan el consumo y el desempleo en periodos normales frente a épocas de crisis. Al planificar estrategias de negocio, es fundamental prever flexibilidad financiera ante recesiones que puedan disparar la duración del desempleo por encima de las 10 semanas habituales.
* **Limitaciones y datos que faltan:** El análisis es meramente informativo y describe cómo ha evolucionado el país en el pasado, pero no tiene capacidad para predecir el futuro ni asegurar cómo se moverán la tasa de paro o el ahorro. Asimismo, el conjunto de datos carece de desglose por regiones, sectores productivos o grupos demográficos.

## 9. Control de versiones

* **Avances registrados:** Se ha completado con éxito la metodología de 8 etapas de Análisis Exploratorio de Datos (EDA) sobre el dataset macroeconómico. Se verificó la calidad de datos (574 registros sin ausentes), se justificó la clasificación NOIR (sin variables categóricas) y se calcularon las estadísticas de tendencia central y dispersión de las variables clave (psavert y uempmed). Asimismo, se generaron e interpretaron los tres gráficos univariantes y se registraron commits progresivos en Git tras cada hito alcanzado.

* **Cambios para la siguiente iteración:** Recomiendo no poner un lenguaje tan tecnico y al mismo tiempo poner un apartado de pistas, creo que para el usuario es mejor utilizar un lenguaje más humano y fácil de comprender para hacer el ejercicio ya que resulta más difícil comprender lo que hacer que hacerlo 