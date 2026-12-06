# Pronóstico de temperatura a una hora

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

Entrena modelos Random Forest que predicen la temperatura de la hora siguiente y compara cuánto ayuda entrenar con más días de historia.

```mermaid
flowchart LR
    A[(Supabase<br>weather_hourly)] --> B[Variables<br>rezagos y hora cíclica]
    B --> C[División temporal<br>80 / 20]
    C --> D[Random Forest]
    D --> E[MAE · RMSE · R²]
    D --> F[Modelos .pkl]
    F --> G[Panel de modelos]
```

## Variables
| Variable | Descripción |
|---|---|
| `temperature_2m`, `relative_humidity_2m` | Temperatura y humedad actuales |
| `precipitation`, `wind_speed_10m` | Lluvia y viento |
| `hour_sin`, `hour_cos` | Hora del día en forma cíclica, para que las 23 h queden junto a las 0 h |
| `temp_lag_1`, `temp_lag_2`, `temp_lag_3` | Temperatura de las tres horas anteriores |

**Objetivo:** temperatura de la hora siguiente.

## Decisiones de diseño
- La partición respeta el orden del tiempo: se entrena con el pasado y se evalúa con lo más reciente, sin mezclar.
- Se entrenan tres ventanas (2, 3 y 4 días), cada una con su nombre de versión.
- Modelo: 200 árboles, profundidad máxima 6 y mínimo 2 muestras por hoja.

## Cómo ejecutarlo
```bash
pip install -r requirements.txt
export SUPABASE_DB_URL="postgresql://usuario:clave@host:5432/postgres"
python m1.py
```
Los modelos quedan en `models/` y se pueden revisar con el [panel de modelos](https://github.com/MauricioSuxoAndrade/panel-modelos-flask).
