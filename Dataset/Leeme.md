[README Dataset.md](https://github.com/user-attachments/files/35751662/README.Dataset.md)
# Dataset — Molinetes del Subte de CABA (2024)

Esta carpeta reúne los datos asociados al análisis de demanda de pasajeros (molinetes) y tarifas del Subte de la Ciudad Autónoma de Buenos Aires durante 2024.

## Archivos

| Archivo | Descripción |
|---|---|
| `molinetes_2024_original.zip` | 24 CSV mensuales originales, tal como se descargaron de la fuente (11.440.440 filas y 10 columnas). Por su tamaño (78,5 MB) no se sube a este repositorio: está en [Zenodo Sandbox](https://sandbox.zenodo.org/records/653090). |
| `molinetes_2024_limpio.zip` | Contiene `molinetes_2024_limpio.csv`: base curada y agregada por fecha, hora, línea y estación (579.277 filas y 11 columnas), usada en el análisis. |

## Fuente y licencia

- **Fuente:** [Subte – Viajes en molinetes](https://data.buenosaires.gob.ar/dataset/subte-viajes-molinetes), SBASE / Gobierno de la Ciudad de Buenos Aires.
- **Licencia:** CC BY 2.5 AR, la misma del dataset original.

## Notas de procesamiento

El detalle completo está en el [README principal](../README.md). En resumen, el script [`../Script/curacion_datos.py`](../Script/curacion_datos.py):

- une los 24 CSV mensuales (detecta codificación, BOM y separador) y normaliza los nombres de columnas;
- elimina 3 duplicados exactos;
- no imputa los faltantes de `molinete` (158.033 registros, aprox. 1,4 %): la variable se descarta al agregar;
- estandariza los nombres de estaciones (91 estaciones únicas, ninguna repetida entre líneas);
- convierte las fechas con formato `%d/%m/%Y`;
- marca el 31/10/2024 con `dia_anomalo = 1` (registros anormalmente bajos, sin borrar filas);
- agrega de tramos de 15 minutos por molinete a una fila por fecha, hora, línea y estación, sin perder pasajeros.

Los días 9/05/2024 y 30/10/2024 no tienen registros (paros totales de subte).

## Uso

1. Descomprimir `molinetes_2024_limpio.zip` para obtener el CSV.
2. Ubicarlo en la misma carpeta que [`../Script/Analisis_Molinetes.qmd`](../Script/Analisis_Molinetes.qmd) y renderizar.
