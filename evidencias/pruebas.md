# Evidencias de pruebas

## Prueba 1: Verificación del entorno

Comando ejecutado:

```bash
python src/00_verificar_entorno.py
```

Resultado obtenido:

- Python detectado y versión mostrada
- Se instaló pandas desde `requirements.txt` (inicialmente no estaba disponible)
- matplotlib detectado correctamente

## Prueba 2: Exploración de datos

Comando ejecutado:

```bash
python src/01_explorar_datos.py
```

Resultado obtenido:

- Archivo CSV: `data/produccion_fincas.csv`
- Dimensiones: (1260, 9)
- Columnas: `fecha`, `finca`, `zona`, `producto`, `cantidad`, `unidad`, `costo_estimado`, `responsable`, `observacion`
- Productos: maiz, yuca, huevo, leche
- Fincas: Monte Verde, El Progreso, Buenos Aires, La Union, La Esperanza, Santa Clara, La Rivera, El Porvenir

## Prueba 3: Ejecución del programa principal

Comando ejecutado:

```bash
python src/main.py
```

Resultado obtenido:

- Reporte generado en: `resultados/reporte_resultados.txt`
- Confirmación en consola: “Resumen generado correctamente.”

## Prueba 4: Generación del recurso visual

Comando ejecutado:

```bash
python src/generar_visual.py
```

Resultado obtenido:

- Gráfico generado en: `resultados/grafico_resultados.png`
- Confirmación en consola: “Grafico generado en: …/resultados/grafico_resultados.png”

## Prueba 5: Validación final

Comando ejecutado:

```bash
python src/validar_artefacto.py
```

Resultado obtenido:

- [OK] main.py ejecuta sin errores
- [OK] generar_visual.py ejecuta sin errores
- [OK] Existe reporte_resultados.txt
- [OK] Existe grafico_resultados.png

## Capturas recomendadas

- Proyecto abierto en VS Code.
- Terminal con comandos ejecutados.
- Reporte generado.
- Gráfico generado.
- Bitácora completada.
