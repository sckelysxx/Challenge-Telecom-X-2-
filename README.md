# Challenge-Telecom-X Parte 2 

# Análisis Predictivo de Cancelación de Clientes (Churn) - Telecom X

## Descripción

Este proyecto tiene como objetivo analizar y predecir la cancelación de clientes utilizando técnicas de Machine Learning. A través del procesamiento y análisis de datos históricos de clientes, se identifican los factores que influyen en la decisión de cancelar el servicio y se construyen modelos predictivos para anticipar estos eventos.

## Contenido

- **Preprocesamiento:** Limpieza de datos, tratamiento de valores faltantes, codificación de variables categóricas y balanceo de clases para manejar el desbalance en la variable objetivo.
- **Análisis exploratorio:** Visualización de correlaciones, análisis de variables clave relacionadas con la cancelación.
- **Modelado:** Creación y comparación de modelos predictivos como Regresión Logística y Random Forest, considerando la necesidad de normalización en algunos casos.
- **Evaluación:** Uso de métricas como exactitud, precisión, recall, F1-score y matriz de confusión para medir el desempeño de los modelos.
- **Interpretación:** Identificación de las variables más importantes para la predicción y análisis de su impacto.
- **Estrategias:** Propuestas basadas en los resultados para mejorar la retención de clientes.

## Uso

1. Cargar el archivo de datos tratado anteriormente (`datos_tratados.csv`).
2. Ejecutar el preprocesamiento y balanceo de datos.
3. Entrenar y evaluar los modelos predictivos.
4. Analizar las variables más relevantes y elaborar estrategias de retención.

## Requisitos

- Python 3.x
- Pandas
- NumPy
- Scikit-learn
- Imbalanced-learn
- Matplotlib
- Seaborn

## Ejecución

Ejecutar el notebook en un entorno Jupyter o Google Colab para reproducir el análisis completo.

## Resultados Esperados

- Modelos con una exactitud aproximada del 77-79%.
- Identificación de variables clave como tiempo de contrato, tipo de servicio de internet, método de pago y gasto mensual.
- Estrategias enfocadas en mejorar la retención basadas en los factores detectados.

---
### Conclusión
Este proyecto sirve como base para desarrollar sistemas predictivos que ayuden a reducir la tasa de cancelación de clientes y mejorar la satisfacción y fidelidad.

