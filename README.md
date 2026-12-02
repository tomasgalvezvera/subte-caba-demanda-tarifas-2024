[README.md](https://github.com/user-attachments/files/35747096/README.md)
# Demanda del subte de CABA y cambios de tarifa, 2024

Trabajo práctico de preparación, análisis y visualización de datos sobre los molinetes del subte de la Ciudad de Buenos Aires durante 2024.

**Objetivos del análisis**
- Medir la demanda del subte en 2024 considerando los cambios de tarifa (febrero, mayo, junio, agosto y diciembre).
- Calcular el promedio de interacciones por día en hora pico.

---

## Resultados principales

- Entre la tarifa 3 y la tarifa 6, el boleto subió **506 %** y los pasajeros pagos en días hábiles bajaron cerca de **10 %**.
- El análisis es **descriptivo** y cubre un solo año: describe lo que pasó, **no prueba que el precio sea la causa** de la caída.
- Informe completo: [`informe/Informe_Final.pdf`](informe/Informe_Final.pdf)

---

## Organización del trabajo

| Etapa | Qué se hace | Herramienta | Estado |
|---|---|---|---|
| 1. Limpieza y curaduría | Carga y unión de los 24 archivos, control de calidad, estandarización de estaciones, conversión de fechas, variables derivadas y marcado de días anómalos. Produce `molinetes_2024.csv`. | Python (Google Colab) | Finalizada |
| 2. Análisis | Demanda por franja horaria y hora pico, promedio de interacciones por día, comparación entre etapas tarifarias. Trabaja sobre la base agregada por hora y estación (579.277 filas). | R / Quarto | Finalizada |
| 3. Informe final | Metodología, hallazgos y conclusiones. | Quarto → PDF | Finalizada |

El CSV exportado en la etapa 1 es el punto de unión entre la limpieza y el análisis.

---

## Estructura del repositorio

> Ajustá los nombres a tu carpeta real.

```
├── informe/       # Informe_Final.pdf y su fuente (.qmd)
├── notebooks/     # Código de limpieza y curaduría (Python)
├── scripts/       # Scripts de análisis (R / Quarto)
├── anexos/        # Anexos del informe
├── fuentes/       # Fuentes de todos los datos utilizados
├── figuras/       # Gráficos generados
├── LICENSE
└── README.md
```

---

## Datos

- **Fuente:** [Subte - Viajes en molinetes](https://data.buenosaires.gob.ar/dataset/subte-viajes-molinetes), Portal de Datos Abiertos de la Ciudad de Buenos Aires.
- **Organismo:** Jefatura de Gabinete de Ministros, Secretaría de Transporte y Obras Públicas, Subterráneos de Buenos Aires (SBASE).
- **Contenido:** cantidad de pasajeros por molinete en cada estación, en intervalos de 15 minutos y discriminando por tipo de pasaje. Año 2024.
- **Última actualización de la fuente:** 13 de octubre de 2026. **Fecha de descarga:** 06/11/2026.
- **Licencia de los datos:** CC-BY-2.5-AR.
- **Tamaño:** 24 archivos CSV mensuales (grupos de líneas ABC y DEH), 11.440.440 filas y 10 columnas antes de la limpieza.

> Los datos originales de molinetes no se incluyen en este repositorio por su tamaño. Para reproducir el trabajo, descargar `molinetes_2024.zip` desde la fuente y seguir los pasos de más abajo. El detalle de todas las fuentes de datos utilizadas está en [`fuentes/`](fuentes/) y los anexos del informe en [`anexos/`](anexos/).

### Variables originales

| Variable | Descripción |
|---|---|
| `fecha` | Día del registro |
| `desde`, `hasta` | Inicio y fin del intervalo de 15 minutos |
| `linea` | Línea de subte (A, B, C, D, E, H) |
| `molinete` | Código identificador del molinete |
| `estacion` | Estación |
| `pax_pagos` | Pasajeros con pasaje pago |
| `pax_pases_pagos` | Pasajeros con pase pago |
| `pax_franq` | Pasajeros con franquicia |
| `pax_total` | Total de pasajeros |

### Variables derivadas

| Variable | Descripción |
|---|---|
| `hora` | Hora de inicio del intervalo (0 a 23) |
| `mes` | Mes (1 a 12) |
| `dia_semana` | Día de la semana, **0 = lunes** (convención de Python; en R con `lubridate::wday(fecha, week_start = 1)` el lunes es 1) |
| `franja` | Madrugada (0 a 5), Pico mañana (6 a 9), Valle (10 a 15), Pico tarde (16 a 19), Noche (20 a 23) |
| `dia_anomalo` | 1 para el 31/10/2024 (ver más abajo), 0 para el resto |

---

## Proceso de limpieza

1. **Carga:** se descomprime el ZIP, se lee cada CSV (detectando codificación, BOM y separador), se normalizan los nombres de columnas y se unen los 24 archivos. Se controla que las filas del resultado sean la suma de las filas de cada archivo.
2. **Duplicados:** se eliminaron 3 filas duplicadas (3 pares idénticos en todas las columnas), el 0,00% de la base.
3. **Valores faltantes:** solo `molinete` tiene vacíos (158.033 registros, aprox. 1,4%). No se eliminaron, porque el resto de las variables está completo en esas filas y borrarlas implicaría perder demanda real.
4. **Estandarización de estaciones:**
   - Se quitaron espacios sobrantes (`Saenz Peña `).
   - Las estaciones de combinación con sufijo de línea con punto (`Callao.B`, `Pueyrredon.D`, `Retiro.C`) pasan a nombre con espacio (`Callao B`). Se mantienen separadas por línea.
   - `Retiro E` y `Retiro.E` se unifican; `Independencia.H`, registrada dentro de la línea E, se unifica con `Independencia E`.
   - Abreviaturas y mayúsculas: `Pza. de los Virreyes` pasa a `Plaza de los Virreyes`, `Leandro N. Alem` a `Leandro N Alem` y `9 de julio` a `9 de Julio`.
   - Control: ninguna estación aparece en más de una línea. Resultado: A 18, B 17, C 9, D 16, E 18 y H 12 estaciones.
5. **Fechas:** conversión a formato fecha con día primero (`dayfirst=True`). Se verificó que no se hayan cruzado día y mes.
6. **Variables derivadas:** `hora`, `mes`, `dia_semana`, `franja` y `dia_anomalo`. Controles: 12 meses, horas de 0 a 23, ninguna franja nula, ningún pasajero negativo y `pax_total` igual a la suma de los tres tipos de pasaje.

---

## Días con registros anómalos

- **9/05/2024 y 30/10/2024: sin registros.** Son paros totales de subte (paro general de la CGT y paro de la Mesa Nacional del Transporte). La base tiene **364 días** y no 366.
- **31/10/2024: registros anormalmente bajos.** Tiene 7.072 filas (el promedio diario es de unas 31.400) y 38.772 pasajeros. Hay datos en todas las horas y líneas, pero sin picos de mañana ni de tarde, y nueve estaciones no tienen ninguna fila ese día. **Causa no determinada.** La fecha queda marcada con `dia_anomalo = 1` y se excluye de los promedios por día y de hora pico.

---

## Cómo reproducirlo

1. Descargar `molinetes_2024.zip` desde la [fuente](https://data.buenosaires.gob.ar/dataset/subte-viajes-molinetes).
2. **Etapa 1 (Python):** abrir `notebooks/<nombre-del-notebook>.ipynb` en Google Colab, subir el ZIP y ejecutarlo completo (la lectura de los 24 archivos tarda unos 4 minutos). Genera `molinetes_2024.csv`.
3. **Etapa 2 (R / Quarto):** abrir `scripts/<nombre-del-script>` en RStudio, apuntar la ruta al CSV generado y ejecutar. Paquetes necesarios: `<completar: por ejemplo tidyverse, lubridate, ggplot2>`.
4. **Etapa 3 (informe):** renderizar `informe/<nombre>.qmd` con Quarto para obtener `Informe_Final.pdf`.

---

## Licencia

- **Código y documentación:** MIT (agregar el archivo `LICENSE`).
- **Datos originales:** CC-BY-2.5-AR, según el Portal de Datos Abiertos de la Ciudad de Buenos Aires.

---

## Autor

Tomás Gabriel Gálvez Vera - [GitHub](https://github.com/tomasgalvezvera) - [LinkedIn](https://linkedin.com/in/tomasggalvezvera)
