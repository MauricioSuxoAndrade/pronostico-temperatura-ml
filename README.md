# Pronóstico de temperatura a una hora

Entrena modelos Random Forest que predicen la temperatura de la hora siguiente a partir de datos meteorológicos almacenados en Supabase (PostgreSQL).

## Qué hace
- Lee temperatura, humedad, precipitación y viento de la tabla `weather_hourly`.
- Construye variables de rezago y hora del día en forma cíclica.
- Divide entrenamiento y prueba respetando el orden temporal.
- Compara ventanas de 2, 3 y 4 días con MAE, RMSE y R².

## Cómo ejecutarlo
```bash
pip install -r requirements.txt
export SUPABASE_DB_URL="postgresql://usuario:clave@host:5432/postgres"
python m1.py
```

Los modelos se pueden revisar con el [panel de modelos](https://github.com/MauricioSuxoAndrade/panel-modelos-flask).
