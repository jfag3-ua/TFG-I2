# Análisis exploratorio de la oferta y la matrícula universitaria en la Universidad de Alicante

Este repositorio contiene el código desarrollado para el análisis exploratorio de datos realizado en el Trabajo de Fin de Grado titulado:

**“Analítica de datos y modelos de lenguaje para el estudio de la oferta y demanda de los grados en la Universidad de Alicante”**

El objetivo del análisis es estudiar la evolución y distribución de la oferta de plazas y de la matrícula de nuevo ingreso en las titulaciones de grado de la Universidad de Alicante, así como analizar el grado de ajuste entre ambas dimensiones mediante indicadores como la tasa de ocupación.

## Contenido del repositorio

El repositorio incluye el siguiente archivo principal:

- `analisis_exploratorio.ipynb`: cuaderno de Jupyter desarrollado en **Google Colab** que contiene todo el proceso de análisis:
  - carga de los datasets;
  - limpieza y normalización de datos;
  - integración de distintas fuentes;
  - análisis de la oferta de plazas;
  - análisis de la matrícula de nuevo ingreso;
  - análisis conjunto de oferta y matrícula;
  - generación de gráficos y visualizaciones.

## Cómo abrir el cuaderno

El archivo `analisis_exploratorio.ipynb` puede abrirse directamente desde GitHub. Al visualizarlo, aparece la opción:

**Open in Colab**

Al pulsar sobre ella, el cuaderno se abrirá automáticamente en Google Colab y podrá ejecutarse de forma interactiva.

## Cómo reproducir el análisis

Para reproducir correctamente el análisis es necesario disponer de los datasets utilizados en el proyecto.

El cuaderno está configurado para trabajar con los archivos almacenados en Google Drive, en la siguiente ruta:

```python
/content/drive/MyDrive/TFG_I2/csvs
