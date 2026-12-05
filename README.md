# timestral-luz

Prueba en vivo durante un mes: ¿acierta [Timestral](https://huggingface.co/mistralai/Timestral-209M), el modelo de series temporales de Mistral, el precio de la luz en España antes de conocer el resultado de la subasta?

Cada día, un GitHub Action predice los 24 precios horarios del día siguiente del mercado diario de OMIE y **los guarda en el repositorio**. El commit lleva fecha y hora, así que queda demostrado que la previsión se hizo antes de conocer el resultado. La intención era predecir antes del cierre de la subasta (12:00, hora peninsular), pero GitHub retrasa varias horas los cron programados: hasta el 30 de noviembre solo 3 de 25 previsiones se hicieron antes de las 12:00, y la mayoría entre las 12:00 y las 14:45. Siguen siendo previsiones anteriores al resultado (el script lo comprueba y, si OMIE ya lo ha publicado, el día no puntúa), pero no habrían llegado a tiempo para pujar. Por la tarde, cuando OMIE ya ha publicado el resultado, otro Action compara la previsión con el precio real y actualiza este marcador.

## Marcador

<!-- SCOREBOARD:START -->
**Días puntuados:** 27 (del 2026-11-07 al 2026-12-06). Precio medio real en el periodo: 165.9 €/MWh.

|                                            |   Error medio (€/MWh) |   RMSE |   Sesgo |   Batería: % de lo ideal |   Cobertura 80% |   Días que gana |
|:-------------------------------------------|----------------------:|-------:|--------:|-------------------------:|----------------:|----------------:|
| Timestral + previsión eólica/solar/demanda |                 24.42 |  29.58 |   -1.29 |                    92.5  |            0.78 |              11 |
| Timestral + previsiones + gas y generación |                 24.61 |  30    |   -2.28 |                    92.49 |            0.79 |               5 |
| Timestral (solo precios)                   |                 33.8  |  40.31 |   -6.67 |                    92.97 |            0.73 |               4 |
| Regresión ridge (referencia entrenada)     |                 34.4  |  41.9  |   -1.82 |                    81.91 |          nan    |               2 |
| Repetir precios de hoy                     |                 49.99 |  58.03 |    0.07 |                    72.16 |          nan    |               5 |
| Mismo día semana pasada                    |                 73.75 |  81.19 |    2.85 |                    83.56 |          nan    |               0 |

![Error acumulado](results/scoreboard.png)
<!-- SCOREBOARD:END -->

**Cómo leerlo**
- **Error medio:** cuántos €/MWh se equivoca de media en cada hora. Cuanto más bajo, mejor.
- **Sesgo:** si tiende a pasarse (positivo) o a quedarse corto (negativo).
- **Batería:** una batería de 1 MWh que carga en las 4 horas más baratas según la previsión y descarga en las 4 más caras posteriores, con un 88 % de eficiencia. Indica qué parte del beneficio máximo posible (sabiendo los precios de antemano) se habría conseguido.
- **Cobertura 80 %:** el porcentaje de horas en que el precio real cae dentro del rango del 80 % que da Timestral. Lo ideal es 0,80.
- Solo cuentan los días en que la previsión se guardó antes de que OMIE publicara el resultado (`valid`).
- Cada modelo se promedia sobre los días en que dio previsión. La regresión ridge no la da cuando falta algún dato de entrada (5 de los 23 días hasta el 30 de noviembre), así que su fila cubre menos días que las demás.

## Revisión a 30 de noviembre de 2026
Con 23 días puntuados:
- **Timestral + previsión eólica/solar/demanda es el mejor modelo** y la diferencia no es casualidad. Comparado en los mismos 18 días, falla 11,5 €/MWh menos que la regresión ridge (intervalo de confianza del 95 % por bootstrap: entre 5 y 18 €/MWh menos) y gana 14 de esos 18 días. Frente a Timestral solo con precios falla 11,3 €/MWh menos (entre 4,6 y 18,6) y gana 19 de 23 días.
- **Su rango del 80 % está bien calibrado:** el precio real cae dentro el 80 % de las horas.
- **Añadir el gas y la generación real no aporta nada:** la diferencia con la versión sin ellos es de 0,4 €/MWh y su intervalo incluye el cero.
- **Timestral solo con precios empata con la regresión ridge** en los días comunes.
- El periodo es corto (un mes de otoño con precios altos y volátiles); las conclusiones pueden cambiar en otras estaciones.

## Qué compite

| Modelo | Qué usa |
|---|---|
| Timestral (solo precios) | Las últimas 8 semanas de precios horarios |
| Timestral + previsiones | Lo anterior, más la previsión de demanda en España (Energy-Charts) y la previsión meteorológica de Open-Meteo: viento a 100 m en zonas eólicas, radiación solar en zonas fotovoltaicas y temperatura en grandes ciudades |
| Timestral + todo | Lo anterior, más el precio del gas (MIBGAS) y la generación real de gas, hidráulica, nuclear e intercambios con otros países |
| Regresión ridge | Un modelo clásico entrenado cada día con el último año: precios anteriores, previsión de demanda, previsión meteorológica y gas. Es la referencia que haría cualquier analista |
| Repetir precios de hoy | Supone que mañana será igual que hoy |
| Mismo día semana pasada | Copia el mismo día de la semana anterior |

Timestral no se entrena: se usa tal cual sale de Hugging Face.

## Datos (todos públicos)
- [OMIE](https://www.omie.es): precio marginal del mercado diario en España.
- [Energy-Charts](https://energy-charts.info) (Fraunhofer ISE): generación por tecnología y previsión del día siguiente de eólica, solar y demanda.
- [MIBGAS](https://www.mibgas.es): índice diario del gas en el punto virtual de balance (PVB).
- [Open-Meteo](https://open-meteo.com): previsión meteorológica. Energy-Charts publica su previsión de eólica y solar demasiado tarde para usarla antes de la subasta, así que se sustituye por viento y radiación previstos.

## Prueba previa (antes de empezar en vivo)
Se simularon 115 días anteriores al inicio de la prueba en vivo. Los resultados están en `results/backtest.json`.

Ojo: esa simulación usó la previsión de eólica y solar de Energy-Charts, que en directo se publica demasiado tarde y se sustituye por la previsión meteorológica de Open-Meteo. Por eso es optimista: Timestral con previsiones fallaba allí unos 10 €/MWh de media y en vivo falla unos 26 €/MWh.

## Archivos
- `forecasts/AAAA-MM-DD.csv`: previsión de cada modelo para ese día (p10, p50 y p90 por hora), junto a un `.json` con la hora a la que se hizo.
- `results/actuals/`: precios reales de OMIE.
- `results/daily_scores.csv`: puntuación de cada día y modelo.

## Ejecutarlo a mano
```bash
pip install -r requirements.txt
python src/forecast.py            # previsión de mañana
python src/score.py               # puntuar lo que ya tenga resultado
```
En GitHub: Actions → «previsión diaria» → Run workflow.
