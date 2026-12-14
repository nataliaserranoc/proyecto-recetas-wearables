# Proyecto de recetas y wearables
Natalia Serrano — INF3862

El proyecto analiza qué recetas registran los usuarios durante las dos horas posteriores a caminar, correr o andar en bicicleta.

## Entrega 1
[Informe de diseño de datos](<Entrega 1 INF3862.pdf>)

## Entrega 2
- [Informe PDF](E2_informe.pdf)
- [Notebook con resultados](Entrega_2_Recetas.ipynb)
- [Registro de decisiones](decisiones.md)

## Entrega 3
- [Informe final](E3_informe.pdf)
- [Notebook ejecutado](Entrega_3_Recetas.ipynb)
- [Panel HTML descargable](panel_E3.html)
- [Indicadores y referencia histórica](indicadores_E3.csv)
- [Manifiesto de versión](manifiesto_E3.json)

Para ver el panel, descargar `panel_E3.html` y abrirlo con el navegador. En el notebook también se muestra al ejecutar la última celda.

E3 extiende el pipeline E2, construye un dataset de 778 filas con variables históricas de siete días y compara tres indicadores con una referencia anterior al 1 de febrero de 2008 UTC. Se implementa la alternativa descriptiva del proyecto. La arquitectura PostgreSQL/S3/cron es una propuesta de operación, y el prototipo usa archivos locales.

### Ejecutar E3
En Colab, abrir `Entrega_3_Recetas.ipynb`, ejecutar desde el inicio y seleccionar el ZIP original de Canvas cuando se solicite. Para ejecutarlo localmente, después de `uv sync --locked`:

```bash
uv run jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=1200 --ExecutePreprocessor.kernel_name=python3 --output Entrega_3_ejecutada.ipynb Entrega_3_Recetas.ipynb
```

E3 regenera las salidas de E2 y agrega `entrega_3/panel.html`, los indicadores y `entrega_3/snapshots/<version>/dataset_analisis.parquet`, junto con su manifiesto. Conservar los originales y el snapshot de forma privada para reproducción. El paquete del repositorio aporta el manifiesto, el código y los agregados. Los tiempos pueden cambiar entre máquinas.

El campo ProteinContent conserva la definición original del catálogo. Su interpretación nutricional por porción requiere confirmación. Las ventanas históricas se calculan por tiempo del evento. Las fuentes de sesiones y comidas carecen de marcas de recepción.

## Datos
Descargar `datos_proyecto_INF3862.zip` desde Canvas, curso INF3862, datos del proyecto. Se utiliza el extracto completo de dispositivos, sesiones y comidas, y tres columnas del catálogo de recetas. Las mediciones se consideran al estimar almacenamiento. Los datasets se obtienen desde Canvas.

## Ejecución en Google Colab
Abrir `Entrega_2_Recetas.ipynb` en https://colab.research.google.com mediante Archivo > Subir cuaderno. Ejecutar las celdas en orden y seleccionar el ZIP cuando se solicite. Las salidas quedan en `/content/entrega_2`.

## Entorno local con uv
Requiere Python 3.12 y uv. Desde la raíz del repositorio, colocar el ZIP de Canvas junto a `pyproject.toml` y ejecutar:

```bash
uv sync --locked
uv run jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=1200 --ExecutePreprocessor.kernel_name=python3 --output Entrega_2_ejecutada.ipynb Entrega_2_Recetas.ipynb
```

El procesamiento genera `datos_proyecto/` y `entrega_2/` en la carpeta de trabajo. Para repetir con el mismo extracto, ejecutar desde el inicio. Si cambia el ZIP, eliminar primero `datos_proyecto/` para extraer la nueva versión. Los tiempos de comparación pueden variar entre ejecuciones. El informe usa las mediciones originales de Colab.
