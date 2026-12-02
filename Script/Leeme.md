[README Scrip.md](https://github.com/user-attachments/files/35751688/README.Scrip.md)
# Script — Procesamiento y análisis del Subte de CABA (2024)

Esta carpeta contiene los scripts reproducibles usados para la limpieza, transformación y análisis de la demanda de pasajeros (molinetes) del Subte de la Ciudad Autónoma de Buenos Aires durante 2024.

## Archivos

- [`curacion_datos.py`](curacion_datos.py): script en Python (Etapa 1). Limpia, normaliza y agrega los registros originales (`molinetes_2024_original.zip`) y genera `molinetes_2024_limpio.csv`.
- [`Analisis_Molinetes.qmd`](Analisis_Molinetes.qmd): documento Quarto con R (Etapa 2). Describe la evolución de la demanda frente a los cambios de tarifa de 2024. El análisis es descriptivo y no atribuye causalidad al precio.

## Flujo de ejecución

1. Ubicar `molinetes_2024_original.zip` en la carpeta de trabajo (se descarga de [Zenodo](https://sandbox.zenodo.org/records/653090) o de la [fuente](https://data.buenosaires.gob.ar/dataset/subte-viajes-molinetes), con ese nombre).
2. Ejecutar `curacion_datos.py`. Genera `molinetes_2024_limpio.csv` en la carpeta de trabajo. La lectura de los 24 archivos tarda unos 4 minutos. Si no se quiere repetir la limpieza, se puede usar el CSV que viene en [`../Dataset/molinetes_2024_limpio.zip`](../Dataset/).
3. Colocar `molinetes_2024_limpio.csv` en la misma carpeta que el `.qmd` y renderizar `Analisis_Molinetes.qmd`.

## Entorno y dependencias

- **Python 3.12** (ejecutado en Google Colab), con `pandas` y módulos de la biblioteca estándar. La versión original usa `from google.colab import files`; para correrlo localmente hay que reemplazarlo por rutas locales.
- **R 4.6.1, RStudio y Quarto.** Paquetes: `rio`, `tidyverse`, `scales`, `ggrepel`, `stringi`, `patchwork` y, solo si `hacer_mapas <- TRUE`, `osmdata`, `sf`, `maptiles`, `tidyterra` y `terra` (requiere internet la primera vez). Para omitir los mapas, configurar `hacer_mapas <- FALSE` en el chunk de preparación.
