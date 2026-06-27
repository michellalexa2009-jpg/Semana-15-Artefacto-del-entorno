# Bitácora de errores y ajustes

| Nº | Archivo | Error encontrado | Mensaje o pista del error | Causa identificada | Ajuste aplicado | Resultado |
|---:|---|---|---|---|---|---|
| 1 | src/main.py | NameError: DATAFILE no definido | Traceback indicó `pd.read_csv(DATAFILE)` | Variable mal escrita (DATAFILE vs DATA_FILE) | Reemplazar `DATAFILE` por `DATA_FILE` | Se pudo cargar el CSV |
| 2 | src/main.py | KeyError: columna inexistente | `cantidad_total` y `fincas` no estaban en el CSV | El CSV usa columnas reales: `cantidad` y `finca` | Ajustar groupby a `producto->cantidad`, `finca->cantidad` y `zona->cantidad` | Reporte se genera correctamente |
| 3 | src/generar_visual.py | KeyError: 'cantidades' | `df.groupby("producto")["cantidades"]` falla | Nombre de columna numérica incorrecto | Cambiar a `df.groupby("producto")["cantidad"]` | Gráfico calculado |
| 4 | src/generar_visual.py | NameError: GRAPH_PATH no definido | `plt.savefig(GRAPH_PATH)` | Variable mal escrita (GRAPH_FILE existe) | Reemplazar a `plt.savefig(GRAPH_FILE)` | Se crea `resultados/grafico_resultados.png` |

## Reflexión técnica

¿Qué aprendiste al corregir los errores?

Aprendí que muchos fallos en proyectos de datos vienen de detalles críticos como nombres mal escritos (DATAFILE vs DATA_FILE) y columnas inexistentes en el CSV (por ejemplo, cantidad_total y fincas no estaban; en su lugar había cantidad y finca). Confirmé que en pandas, si el nombre de una columna no coincide exactamente, aparece un KeyError, por lo que es clave revisar el esquema del dataset antes de usar groupby/cálculos. También entendí que mantener consistencia en nombres de rutas/variables (GRAPH_PATH vs GRAPH_FILE) evita errores al guardar resultados.


¿Qué comando te ayudó más a validar el proyecto?

El que más me ayudó fue ejecutar el script de validación/ejecución principal del proyecto (correr el main/validador), porque permitía detectar rápidamente errores de carga del CSV y de transformación (NameError/KeyError) hasta que el reporte y el gráfico se generaran correctamente.


¿Qué mejorarías si tuvieras más tiempo?

Mejoraría añadiendo validaciones automáticas del esquema del CSV al inicio (comprobar columnas esperadas), incorporando manejo de errores más claro con mensajes descriptivos y, si fuera posible, sumaría pruebas unitarias/automatizadas para detectar antes errores de variables y columnas ante cambios futuros.

