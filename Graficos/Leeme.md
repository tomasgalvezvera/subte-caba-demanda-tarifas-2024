# Gráficos del informe

Esta carpeta reúne cuatro gráficos tomados del [Informe final](../Informe/Informe_Final.pdf) del trabajo *Tarifas y Demanda del Subte de Buenos Aires (2024)*. Se usan en el [README principal](../README.md) para mostrar los resultados de un vistazo.

Los gráficos se generaron en R / Quarto con los datos de SBASE / Gobierno de la Ciudad de Buenos Aires. Muestran pasajeros pagos (`pax_pagos`) en días hábiles. Describen lo que pasó, pero no prueban que el precio sea la causa de los cambios en la demanda.

## Archivos

| Archivo | Qué muestra | Dónde se explica en el informe |
|---|---|---|
| [fig1_tarifas_2024.png](fig1_tarifas_2024.png) | Tarifa del subte por etapa en 2024, con el porcentaje de aumento respecto de la etapa anterior. | Sección 2 |
| [fig2_demanda_mensual.png](fig2_demanda_mensual.png) | Pasajeros pagos por día hábil en hora pico y en valle, a lo largo del año. | Sección 3 |
| [fig4_caida_mes_a_mes.png](fig4_caida_mes_a_mes.png) | Variación de la demanda de cada mes respecto de marzo y abril. | Sección 3.1 |
| [fig3_tarifa3_vs_tarifa6.png](fig3_tarifa3_vs_tarifa6.png) | Comparación entre la tarifa 3 ($125) y la tarifa 6 ($757), por día hábil, en hora pico y en valle. | Sección 3.2 |

## Cómo leer cada gráfico

### 1. Tarifa por etapa

![Tarifa del subte de CABA por etapa, 2024](fig1_tarifas_2024.png)

El boleto pasó de $80 a $757 en 2024. El salto de mayo ($125 a $574, +359 %) explica la mayor parte del aumento del año.

### 2. Demanda en hora pico y valle

![Pasajeros pagos por día hábil, hora pico y valle, 2024](fig2_demanda_mensual.png)

La demanda se mueve con el calendario y con los aumentos. Hora pico es de 6 a 9 y de 16 a 19 h; valle, de 10 a 15 h. El asterisco en mayo indica que ese mes tuvo dos tarifas.

### 3. Caída mes a mes

![Variación mensual de la demanda respecto de marzo y abril](fig4_caida_mes_a_mes.png)

Marzo y abril son la referencia (meses de actividad normal, sin verano y con el boleto a $125). Febrero queda fuera de la comparación porque es verano. La caída fue de entre 5 % y 23 % según el mes, con su punto más bajo en junio.

### 4. Tarifa 3 contra tarifa 6

![Tarifa 3 contra tarifa 6, pasajeros por día hábil](fig3_tarifa3_vs_tarifa6.png)

Entre la tarifa 3 y la tarifa 6 el boleto subió 506 % y los pasajeros por día hábil bajaron cerca de 10 % (−10,0 % en hora pico y −10,8 % en valle). La comparación incluye las 17 estaciones que estuvieron cerradas por obras, cada una solo con sus días abiertos.

## Más información

- [Informe completo](../Informe/Informe_Final.pdf)
- [Anexo con figuras y detalle metodológico](../Anexo/Anexo-1.pdf)
- [Código del análisis (R / Quarto)](../Script/Analisis_Molinetes.qmd)
- [Volver al README principal](../README.md)
