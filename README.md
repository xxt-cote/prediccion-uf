# Predicción del valor de la UF con LSTM

Proyecto que entrena una red neuronal LSTM (Keras/TensorFlow) para predecir el valor
diario de la UF (Unidad de Fomento, Chile) a partir de una serie histórica.

## Estructura

- `sql_loader.py`: carga el archivo Excel `UF_IVP_DIARIO (1).xlsx` y lo vuelca a una
  base de datos SQLite (`uf.db`), en una tabla `uf(periodo, uf)`.
- `fix_db.py`: limpia registros inválidos o nulos en `uf.db`.
- `consulta.py`: función `obtener_uf_por_fecha(fecha)` para consultar el valor de la UF
  en una fecha específica (formato `YYYY-MM-DD`).
- `main.py`: entrena el modelo LSTM con los datos de `uf.db`, guarda el modelo entrenado
  (`modelo_uf.keras`) y predice el valor de la UF para el día siguiente.

## Requisitos

```bash
pip install pandas numpy matplotlib scikit-learn tensorflow
```

## Uso

```bash
python sql_loader.py   # genera/actualiza uf.db a partir del Excel
python fix_db.py        # limpia la base de datos
python main.py           # entrena el modelo y predice
```

```python
from consulta import obtener_uf_por_fecha
print(obtener_uf_por_fecha("2024-01-05"))
```
