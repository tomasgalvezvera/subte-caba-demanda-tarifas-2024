# Script — Procesamiento y análisis del Subte de CABA (2024)

Esta carpeta contiene los scripts y documentos reproducibles utilizados para la limpieza, transformación y análisis de la demanda de pasajeros (molinetes) y tarifas del Subte de la Ciudad Autónoma de Buenos Aires durante 2024.

## Archivos incluidos
- `curacion_datos.py`: script en Python encargado de la limpieza, normalización y generación del dataset depurado (`molinetes_2024_limpio`) a partir de los registros originales (`molinetes_2024_original`).
- `Analisis_Molinetes.qmd`: documento Quarto con el análisis exploratorio, estadístico y visual sobre la evolución de la demanda y el impacto de los cuadros tarifarios en 2024.

## Flujo de ejecución y dependencias
- **Orden recomendado:** ejecutar primero `curacion_datos.py` para generar el archivo limpio en `Dataset/` y luego renderizar `Analisis_Molinetes.qmd` para obtener los resultados y gráficos utilizados en `informe/`.
- **Entorno y librerías:** Python 3 (por ejemplo, `pandas`, `numpy`) y Quarto (con soporte para R/Python según los bloques de código utilizados).
