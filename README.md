# Demanda del subte de CABA y cambios de tarifa, 2024

Trabajo Final de preparación, análisis y visualización de datos sobre los molinetes del subte de la Ciudad de Buenos Aires durante 2024.

## Objetivos del análisis

- Medir la demanda del subte en 2024 considerando los cambios de tarifa (5 de enero, 4 de febrero, 17 de mayo, 1° de junio y 1° de octubre).
- Calcular el promedio de interacciones por día en hora pico.
- Publicación de los datos y archivos: [Zenodo Sandbox](https://sandbox.zenodo.org/records/653090) (DOI reservado: 10.5072/zenodo.653090).

## Preguntas de investigación

- **Contexto:** ¿cuánto y cuándo subió el boleto, y subió más que la inflación?
- **Pregunta 1:** ¿cómo varió el promedio diario de pasajeros pagos (`pax_pagos`) en hora pico, en días hábiles, entre las etapas tarifarias de 2024?
- **Pregunta 2:** ¿esa variación fue distinta en hora pico que en el valle?
- **Pregunta 3:** ¿dónde se sintió más la caída? ¿Qué estaciones perdieron mayor parte de su demanda y cuáles aportaron más a la pérdida total de la red?
- **Pregunta 4:** ¿cuánto se mueve la demanda frente al precio entre la tarifa 3 y la tarifa 6?

Los pasajeros con franquicia (`pax_franq`) quedan fuera del análisis principal por priorización; la variable se conserva en la base curada.

## Resultados principales

- Entre la tarifa 3 y la tarifa 6, el boleto subió 506 % y los pasajeros pagos en días hábiles bajaron cerca de 10 %.
- El análisis es descriptivo y cubre un solo año: describe lo que pasó, no prueba que el precio sea la causa de la caída.

### Dos gráficos para empezar

**1. El boleto pasó de $80 a $757 en 2024.** El salto de mayo ($125 a $574, +359 %) explica la mayor parte del aumento del año.

![Tarifa del subte de CABA por etapa, 2024](Graficos/fig1_tarifas_2024.png)

**2. Con el boleto +506 %, los pasajeros bajaron cerca de 10 %.** Comparación entre la tarifa 3 ($125) y la tarifa 6 ($757), en pasajeros por día hábil.

![Tarifa 3 contra tarifa 6, pasajeros por día hábil](Graficos/fig3_tarifa3_vs_tarifa6.png)

### ¿Y todo lo demás?

El informe responde también estas preguntas:

- ¿Qué pasó con el boleto frente a la inflación? ¿Subió más que los precios o fue solo en mayo? [Ver sección 2.1 del informe](Informe/Informe_Final.pdf)
- ¿Cuándo cayó más la demanda y cuándo se recuperó? [Ver sección 3 del informe](Informe/Informe_Final.pdf)
- ¿Cambió la hora a la que viaja la gente, o la caída fue igual en hora pico y en valle? [Ver sección 3.2 del informe](Informe/Informe_Final.pdf)
- ¿Dónde se sintió más: en las estaciones grandes o en las chicas? ¿Cuáles perdieron más pasajeros? [Ver sección 4 del informe](Informe/Informe_Final.pdf)
- ¿Qué pasó en las cabeceras como Retiro, Once y Constitución? [Ver sección 4.1 del informe](Informe/Informe_Final.pdf)

Leer el [informe completo](Informe/Informe_Final.pdf), ver el [anexo con más figuras](Anexo/Anexo-1.pdf) o la [explicación de cada gráfico](Graficos/Leeme.md).

Fuente de los gráficos: [Informe_Final.pdf](Informe/Informe_Final.pdf). Datos: SBASE / Gobierno de la Ciudad de Buenos Aires.

**Documentos:**

- Informe completo: [Informe/Informe_Final.pdf](Informe/Informe_Final.pdf)
- Anexo con figuras y detalle metodológico: [Anexo/Anexo-1.pdf](Anexo/Anexo-1.pdf)

## Organización del trabajo

| Etapa | Qué se hace | Herramienta | Estado |
|---|---|---|---|
| 1. Limpieza y curaduría | Carga y unión de los 24 archivos, control de calidad, estandarización de estaciones, conversión de fechas, marcado de días anómalos y agregación por hora. Produce `molinetes_2024_limpio.csv`. | Python (Google Colab) | Finalizada |
| 2. Análisis | Demanda por franja horaria y hora pico, promedio de interacciones por día, comparación entre etapas tarifarias. Trabaja sobre la base agregada por hora y estación (579.277 filas). | R / Quarto | Finalizada |
| 3. Informe final y anexo | Metodología, hallazgos y conclusiones (informe, hasta 6 hojas para público general) y figuras complementarias (anexo, en Quarto). | PDF / Quarto | Finalizada |

El CSV exportado en la etapa 1 es el punto de unión entre la limpieza y el análisis.

## Estructura del repositorio

```
├── Anexo/
│   ├── Anexo-1.pdf
│   ├── Anexo.qmd
│   └── Leeme.md
├── Dataset/
│   ├── molinetes_2024_original.zip   # 24 CSV originales
│   ├── molinetes_2024_limpio.zip     # base curada (contiene el CSV)
│   └── Leeme.md
├── Script/
│   ├── curacion_datos.py             # Etapa 1: limpieza y curaduría (Python)
│   ├── Analisis_Molinetes.qmd        # Etapa 2: análisis (R / Quarto)
│   └── Leeme.md
├── Informe/
│   ├── Informe_Final.pdf
│   └── README-2.pdf                  # README del depósito de Zenodo
├── Graficos/                         # gráficos del informe usados en este README
│   ├── fig1_tarifas_2024.png
│   ├── fig2_demanda_mensual.png
│   ├── fig3_tarifa3_vs_tarifa6.png
│   ├── fig4_caida_mes_a_mes.png
│   └── Leeme.md
├── LICENSE
└── README.md
```

Enlaces rápidos:

- Anexo: [Anexo-1.pdf](Anexo/Anexo-1.pdf), [Anexo.qmd](Anexo/Anexo.qmd), [Leeme.md](Anexo/Leeme.md)
- Dataset: [molinetes_2024_original.zip](Dataset/molinetes_2024_original.zip), [molinetes_2024_limpio.zip](Dataset/molinetes_2024_limpio.zip), [Leeme.md](Dataset/Leeme.md)
- Script: [curacion_datos.py](Script/curacion_datos.py), [Analisis_Molinetes.qmd](Script/Analisis_Molinetes.qmd), [Leeme.md](Script/Leeme.md)
- Informe: [Informe_Final.pdf](Informe/Informe_Final.pdf), [README-2.pdf](Informe/README-2.pdf)
- Gráficos: [Graficos/](Graficos/), [Leeme.md](Graficos/Leeme.md)

Los datos también están publicados en [Zenodo Sandbox](https://sandbox.zenodo.org/records/653090). En este repositorio se incluyen comprimidos en la carpeta [Dataset/](Dataset/).

## Datos

- **Fuente:** [Subte - Viajes en molinetes](https://data.buenosaires.gob.ar/dataset/subte-viajes-molinetes), Portal de Datos Abiertos de la Ciudad de Buenos Aires.
- **Organismo:** Jefatura de Gabinete de Ministros, Secretaría de Transporte y Obras Públicas, Subterráneos de Buenos Aires (SBASE).
- **Contenido:** cantidad de pasajeros por molinete en cada estación, en intervalos de 15 minutos y discriminando por tipo de pasaje. Año 2024.
- **Última actualización de la fuente:** 13 de octubre de 2026. **Fecha de descarga:** 06/11/2026.
- **Licencia de los datos:** CC-BY-2.5-AR.
- **Tamaño:** 24 archivos CSV mensuales (grupos de líneas ABC y DEH), 11.440.440 filas y 10 columnas antes de la limpieza.

### Archivos de datos

| Archivo | Tamaño | Descripción |
|---|---|---|
| [Dataset/molinetes_2024_original.zip](Dataset/molinetes_2024_original.zip) | 78,5 MB | Los 24 CSV originales, tal como se descargaron de la fuente. |
| [Dataset/molinetes_2024_limpio.zip](Dataset/molinetes_2024_limpio.zip) | — | Contiene `molinetes_2024_limpio.csv` (34,5 MB sin comprimir): base resultante de la etapa 1 (579.277 filas y 11 columnas), usada en el análisis. |

Los mismos archivos están en Zenodo: [sandbox.zenodo.org/records/653090](https://sandbox.zenodo.org/records/653090). Para reproducir el trabajo, seguir los pasos de más abajo.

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

### Variables de la base curada (`molinetes_2024_limpio.csv`)

Cada fila representa los pasajeros de una estación, en una hora y fecha determinadas.

| Variable | Descripción |
|---|---|
| `id` | Identificador correlativo de cada fila agregada |
| `fecha` | Fecha del registro (aaaa-mm-dd) |
| `hora` | Hora de inicio del tramo, exportada como texto HH:00 |
| `linea` | Línea de subte (LineaA, LineaB, LineaC, LineaD, LineaE, LineaH) |
| `estacion` | Estación estandarizada (91 estaciones únicas) |
| `pax_pagos`, `pax_pases_pagos`, `pax_franq`, `pax_total` | Suma por hora de cada tipo de pasaje |
| `pax_sin_franq` | `pax_pagos` + `pax_pases_pagos` (equivale a `pax_total` − `pax_franq`) |
| `dia_anomalo` | 1 para el 31/10/2024 (ver más abajo), 0 para el resto |

### Variables derivadas en R (no están en el CSV)

| Variable | Descripción |
|---|---|
| `hora_num` | Hora entera de 0 a 23, extraída de `hora` |
| `franja` | Madrugada (0 a 5), Pico mañana (6 a 9), Valle (10 a 15), Pico tarde (16 a 19), Noche (20 a 23) |
| `tarifa` | Etapa tarifaria vigente en la fecha (tarifa 1 a tarifa 6) |
| `precio` | Valor nominal de la tarifa plena con SUBE registrada vigente en la fecha |

### Cronograma de tarifas utilizado

Tarifa plena con SUBE registrada. Valores nominales, sin deflactar.

| Etapa | Vigencia | Precio |
|---|---|---|
| tarifa 1 | Hasta el 4 de enero de 2024 | $80 |
| tarifa 2 | Desde el 5 de enero de 2024 | $110 |
| tarifa 3 | Del 4 de febrero al 16 de mayo de 2024 | $125 |
| tarifa 4 (Tramo A) | Desde el 17 de mayo de 2024 | $574 |
| tarifa 5 (Tramo B) | Desde el 1° de junio de 2024 | $650 |
| tarifa 6 (Tramo C) | Desde el 1° de octubre de 2024 | $757 |

El detalle de las normas y notas de prensa consultadas está en el [anexo](Anexo/Anexo-1.pdf) y en el [README del depósito de Zenodo](Informe/README-2.pdf).

## Proceso de limpieza

- **Carga:** se descomprime el ZIP, se lee cada CSV (detectando codificación, BOM y separador), se normalizan los nombres de columnas y se unen los 24 archivos. Se controla que las filas del resultado sean la suma de las filas de cada archivo.
- **Duplicados:** se eliminaron 3 duplicados exactos (6 filas involucradas, contando original y copia), menos del 0,01 % de la base.
- **Valores faltantes:** solo `molinete` tiene vacíos (158.033 registros, aprox. 1,4 %). No se imputaron; la variable se descarta al agregar por estación y hora.
- **Estandarización de estaciones:**
  - Se quitaron espacios sobrantes (`Saenz Peña `).
  - Las estaciones de combinación con sufijo de línea con punto (`Callao.B`, `Pueyrredon.D`, `Retiro.C`) pasan a nombre con espacio (`Callao B`). Se mantienen separadas por línea.
  - `Retiro E` y `Retiro.E` se unifican; `Independencia.H`, registrada dentro de la línea E, se unifica con `Independencia E`.
  - Abreviaturas y mayúsculas: `Pza. de los Virreyes` pasa a `Plaza de los Virreyes`, `Leandro N. Alem` a `Leandro N Alem` y `9 de julio` a `9 de Julio`.
  - Control: ninguna estación aparece en más de una línea. Resultado: 91 estaciones únicas.
- **Fechas:** parseo explícito con formato `%d/%m/%Y` y verificación de los días con registros.
- **Agregación horaria:** se pasa de tramos de 15 minutos por molinete a una fila por fecha, hora, línea, estación y `dia_anomalo`, sumando pasajeros. Reduce la base de 11,4 millones a 579.277 filas, a costa de perder el detalle por molinete y por tramo. El script controla que no se pierda ningún pasajero.

### Días con registros anómalos

- **9/05/2024 y 30/10/2024:** sin registros. Son paros totales de subte (paro general de la CGT y paro de la Mesa Nacional del Transporte). La base tiene 364 días y no 366.
- **31/10/2024:** registros anormalmente bajos. Tiene 7.072 filas (el promedio diario es de unas 31.400) y 38.772 pasajeros. Hay datos en todas las horas y líneas, pero sin picos de mañana ni de tarde, y nueve estaciones no tienen ninguna fila ese día. Causa no determinada. La fecha queda marcada con `dia_anomalo = 1` y se excluye de los promedios por día y de hora pico.

## Limitaciones

- **Un solo año:** vacaciones, feriados, paros y obras también pueden influir en la demanda. El dataset no incluye inflación, salarios ni otros factores, por lo que no se puede atribuir causalidad al precio.
- **Comparación tarifa 3 vs. tarifa 6:** la tarifa 3 incluye el verano (febrero) y la tarifa 6, las fiestas y el cambio de molinetes (diciembre). La tarifa 4 duró unos 11 días hábiles y es solo indicativa.
- **Estaciones cerradas por obras:** 17 estaciones (15 de la línea D, Facultad de Medicina y Pasteur) estuvieron sin pasajeros durante parte del año. Se compara cada una solo con sus días abiertos. Si los cierres se contaran como cero, la caída entre la tarifa 3 y la 6 se vería de cerca de 4 % en lugar de 10 %.
- **Estaciones chicas:** sus porcentajes son inestables, porque un cambio pequeño en pasajeros pesa mucho.
- **Franjas horarias:** hora pico (6 a 9 y 16 a 19 h) es un criterio propio del análisis, no una clasificación oficial. Otras definiciones podrían modificar los resultados.
- **Fechas de tarifas:** las de enero y febrero se tomaron de notas de prensa y no se verificaron en la norma. La lista de feriados y días puente excluidos se armó a mano.
- **Inflación:** se usan los valores mensuales del IPC nacional redondeados a un decimal; el acumulado da 117,7 % frente al 117,8 % oficial.
- **Qué cuentan los datos:** pasajeros registrados en molinetes, no personas únicas ni viajes completos.

## Cómo reproducirlo

### Requisitos

- Python 3.12 (ejecutado en Google Colab), con pandas y módulos de la biblioteca estándar. La versión original del script usa `from google.colab import files`; para correrlo localmente hay que reemplazarlo por rutas locales.
- R 4.6.1 y RStudio. Paquetes: `rio`, `tidyverse`, `scales`, `ggrepel`, `stringi`, `patchwork` y, solo si `hacer_mapas <- TRUE`, `osmdata`, `sf`, `maptiles`, `tidyterra` y `terra` (requiere internet la primera vez).

### Pasos

1. Descargar [Dataset/molinetes_2024_original.zip](Dataset/molinetes_2024_original.zip) (o el ZIP desde la [fuente](https://data.buenosaires.gob.ar/dataset/subte-viajes-molinetes), renombrándolo así) y ubicarlo en la misma carpeta que el script.
2. **Etapa 1 (Python):** ejecutar [Script/curacion_datos.py](Script/curacion_datos.py). Genera `molinetes_2024_limpio.csv`. La lectura de los 24 archivos tarda unos 4 minutos. Si se prefiere no repetir la limpieza, descomprimir [Dataset/molinetes_2024_limpio.zip](Dataset/molinetes_2024_limpio.zip) para obtener el CSV ya limpio.
3. **Etapa 2 (R / Quarto):** abrir [Script/Analisis_Molinetes.qmd](Script/Analisis_Molinetes.qmd) en RStudio, con `molinetes_2024_limpio.csv` en la misma carpeta, y renderizar. Para omitir la descarga y generación de mapas, configurar `hacer_mapas <- FALSE` en el chunk de preparación.
4. **Anexo:** renderizar [Anexo/Anexo.qmd](Anexo/Anexo.qmd) con Quarto para obtener el PDF. El informe final se publica directamente en PDF: [Informe/Informe_Final.pdf](Informe/Informe_Final.pdf).

## Licencia

- Código y documentación: MIT (ver el archivo [LICENSE](LICENSE)).
- Datos curados y datos originales: CC-BY-2.5-AR, la misma licencia del dataset original del Portal de Datos Abiertos de la Ciudad de Buenos Aires.

## Cita sugerida

Gálvez Vera, T. G. (2026). *Subte de Buenos Aires – Viajes en molinetes 2024: versión curada*. Derivado de: SBASE / Gobierno de la Ciudad de Buenos Aires, Subte – Viajes en molinetes. https://data.buenosaires.gob.ar/dataset/subte-viajes-molinetes. DOI: 10.5072/zenodo.653090 (Zenodo Sandbox, reservado).

## Autor

Tomás Gabriel Gálvez Vera - [GitHub](https://github.com/tomasgalvezvera) - [LinkedIn](PEGAR_AQUI_TU_URL_DE_LINKEDIN)
