[README Anexo.md](https://github.com/user-attachments/files/35751639/README.Anexo.md)
# Anexo — Material complementario y limitaciones (Subte CABA, 2024)

Esta carpeta reúne el anexo metodológico y de respaldo del análisis de demanda de pasajeros (molinetes) y tarifas del Subte de la Ciudad Autónoma de Buenos Aires durante 2024. El informe principal está en [`../informe/Informe_Final.pdf`](../informe/Informe_Final.pdf).

## Archivos

- [`Anexo-1.pdf`](Anexo-1.pdf): anexo en PDF.
- [`Anexo.qmd`](Anexo.qmd): documento Quarto fuente del anexo.

## Contenido del anexo

- **Efecto de las obras en estaciones:** comparación entre tratar los cierres por obra como días sin actividad (cero) y evaluar cada estación solo en sus días operativos (criterio adoptado en el informe), con tabla comparativa y gráfico de índice de demanda (tarifa 3 = 100).
- **Material de respaldo** (pasajeros pagos en días hábiles, comparando principalmente tarifa 6 con tarifa 3):
  1. Variación de la demanda por etapa tarifaria (tarifas 4, 5 y 6 respecto de la tarifa 3) en hora pico (6–9 y 16–19 h) y valle (10–15 h).
  2. Diferencia por hora del día (en pasajeros y en porcentaje) entre tarifa 6 y tarifa 3.
  3. Variación porcentual por línea (tarifa 6 vs. tarifa 3) en franjas pico y valle.
  4. Mapas de demanda por etapa tarifaria (tarifas 3 a 6) en días hábiles (pico + valle).
- **Limitaciones del análisis:** un solo año y sin prueba de causalidad, estacionalidad y duración de las etapas tarifarias, cierres por obras (15 estaciones de la línea D, Facultad de Medicina, Pasteur, y los cierres de Scalabrini Ortiz y Palermo a fin de año), sensibilidad en estaciones chicas, criterio de franjas horarias e IPC.

## Fuente y reproducibilidad

- **Fuente de datos:** [Subte – Viajes en molinetes](https://data.buenosaires.gob.ar/dataset/subte-viajes-molinetes) (SBASE / Portal de Datos Abiertos de la Ciudad de Buenos Aires).
- **Código y datos:** las figuras y cálculos de respaldo salen del análisis en [`../Script/Analisis_Molinetes.qmd`](../Script/Analisis_Molinetes.qmd). Los archivos completos están en el [depósito de Zenodo Sandbox](https://sandbox.zenodo.org/records/653090).
- **Regenerar el anexo:** renderizar `Anexo.qmd` con Quarto (ver los pasos en el [README principal](../README.md)).
