# Challenge Telecom X: análisis de evasión de clientes - Parte 2

## Descripción del Proyecto

Este proyecto forma parte del **Challenge de Data Science de Alura**, cuyo objetivo es analizar el comportamiento de los clientes de Telecom X y desarrollar modelos predictivos capaces de anticipar la cancelación del servicio (*churn*).

El análisis se realizó en dos etapas:

- **Parte 1:** Proceso de ETL y análisis exploratorio de datos (EDA).
- **Parte 2:** Preparación de datos, entrenamiento de modelos de machine learning y análisis de factores que influyen en la cancelación.

A partir de los datos tratados, se desarrollaron modelos predictivos que permiten identificar clientes con mayor probabilidad de cancelar el servicio, lo que puede ayudar a la empresa a implementar estrategias de retención más efectivas.

---

# Objetivos del Proyecto

- Preparar los datos para su uso en modelos de Machine Learning.
- Analizar relaciones entre variables y la cancelación de clientes.
- Entrenar modelos de clasificación para predecir churn.
- Evaluar el rendimiento de los modelos.
- Identificar los factores que más influyen en la cancelación.
- Proponer estrategias de retención basadas en los resultados.

---

# Dataset

El dataset contiene información sobre clientes de Telecom X, incluyendo características del servicio contratado, cargos mensuales, antigüedad del cliente y otros factores relevantes.

El archivo utilizado para el modelado fue generado en la etapa de limpieza de datos: datos_tratados.csv


Este archivo contiene los datos previamente procesados y listos para el análisis.

---

# Tecnologías utilizadas

El proyecto fue desarrollado utilizando Python y las siguientes librerías:

- **Pandas** – Manipulación y análisis de datos  
- **NumPy** – Operaciones numéricas  
- **Matplotlib** – Visualización de datos  
- **Seaborn** – Visualización estadística  
- **Scikit-learn** – Modelos de Machine Learning

---

# Proceso de Análisis

## 1. Preparación de los datos

Se realizaron las siguientes etapas:

- Eliminación de columnas irrelevantes
- Codificación de variables categóricas mediante **One-Hot Encoding**
- Verificación del balance de la variable objetivo
- Normalización de variables para modelos sensibles a escala

---

## 2. Análisis de correlación

Se analizó la relación entre variables para identificar factores asociados a la cancelación de clientes.

Se utilizaron matrices de correlación y gráficos exploratorios para detectar patrones relevantes en los datos.

---

## 3. Modelos Predictivos

Se entrenaron dos modelos de clasificación:

### Regresión Logística
Modelo utilizado para interpretar la relación entre las variables y la probabilidad de cancelación.

### Random Forest
Modelo basado en árboles que permite capturar relaciones más complejas entre las variables.

---

## 4. Evaluación de Modelos

Los modelos fueron evaluados utilizando las siguientes métricas:

- **Accuracy**
- **Precision**
- **Recall**
- **F1-score**
- **Matriz de Confusión**

Estas métricas permitieron comparar el desempeño de los modelos y analizar su capacidad de predicción.

---

# Principales Factores de Cancelación

El análisis sugiere que algunas variables tienen mayor influencia en la probabilidad de churn, entre ellas:

- Antigüedad del cliente (*tenure*)
- Cargos mensuales
- Tipo de contrato
- Servicios adicionales contratados

Los clientes con menor tiempo de permanencia y contratos más flexibles presentan una mayor probabilidad de cancelar el servicio.

---

# Estrategias de Retención Propuestas

A partir del análisis realizado, se sugieren las siguientes estrategias:

- Implementar programas de fidelización para clientes nuevos.
- Ofrecer incentivos para contratos de mayor duración.
- Revisar los planes con cargos mensuales elevados.
- Aplicar campañas de retención dirigidas a clientes con alto riesgo de churn.
- Mejorar la experiencia del cliente y la percepción de valor del servicio.

---

# Conclusión

El uso de modelos predictivos permite identificar clientes con mayor probabilidad de cancelar el servicio, lo que brinda a la empresa una herramienta valiosa para anticipar el churn y desarrollar estrategias de retención más efectivas.

Integrar este tipo de análisis en los procesos de negocio puede contribuir a reducir la rotación de clientes y mejorar el valor a largo plazo de la base de usuarios.
