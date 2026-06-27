# Artefacto Semana 15 - README final

## Nombre del proyecto

Semana 15 - Artefacto del entorno (Comunicación visual de producción rural)

## Problema contextual

Una comunidad rural necesita revisar y entender los resultados de producción de varias fincas. El objetivo es comunicar estos resultados de forma clara, combinando un reporte técnico en texto y un recurso visual que facilite la comparación.

## Solución propuesta

El proyecto convierte los datos del CSV en:

- Un **reporte técnico** en texto: totales por producto, totales por finca y promedios por zona.
- Un **recurso visual**: gráfico de barras con la producción total por producto.

El programa usa rutas basadas en `BASE_DIR` para asegurar que funcione al compartirse entre equipos.

## Integrantes y roles

- Coordinador/a: N/A
- Programador/a: N/A
- Tester o verificador/a: N/A
- Documentador/a: N/A
- Diseñador/a visual: N/A
- Vocero/a: N/A

(Ver detalle en `evidencias/roles_equipo.md`)

## Entorno utilizado

- Python 3.14+
- pandas
- matplotlib

## Requisitos

- Python instalado
- pandas y matplotlib (vía `requirements.txt`)
- Archivo CSV: `data/produccion_fincas.csv`

## Instalación

```bash
pip install -r requirements.txt
```

## Ejecución

```bash
python src/main.py
python src/generar_visual.py
```

## Resultados generados

- `resultados/reporte_resultados.txt`
- `resultados/grafico_resultados.png`

## Evidencias

Las pruebas están documentadas en `evidencias/pruebas.md`.
La bitácora de errores y ajustes está en `evidencias/bitacora.md`.

## Conclusión

El equipo logró transformar un proyecto base con errores intencionales en una mini-solución ejecutable que genera reporte y gráfico coherentes con el problema contextual. El trabajo permitió practicar diagnóstico a partir de errores (NameError/KeyError), verificación de columnas reales desde el CSV y documentación completa del proceso.


