# Proyecto de recetas y wearables
Natalia Serrano — INF3862

El proyecto analiza qué recetas registran los usuarios durante las dos horas posteriores a caminar, correr o andar en bicicleta.

## Entrega 1
[Informe de diseño de datos](<Entrega 1 INF3862.pdf>)

## Entrega 2
- [Informe PDF](E2_informe.pdf)
- [Notebook con resultados](Entrega_2_Recetas.ipynb)
- [Registro de decisiones](decisiones.md)

## Datos
Descargar `datos_proyecto_INF3862.zip` desde Canvas, curso INF3862, datos del proyecto. Se utiliza el extracto completo de dispositivos, sesiones y comidas, y tres columnas del catálogo de recetas. Las mediciones se consideran al estimar almacenamiento. Los datasets se obtienen desde Canvas.

## Ejecución en Google Colab
Abrir `Entrega_2_Recetas.ipynb` en https://colab.research.google.com mediante Archivo > Subir cuaderno. Ejecutar las celdas en orden y seleccionar el ZIP cuando se solicite. Las salidas quedan en `/content/entrega_2`.

## Entorno local con uv
Requiere Python 3.11 o 3.12 y uv. Desde la raíz del repositorio, colocar el ZIP de Canvas junto a `pyproject.toml` y ejecutar:

```bash
uv sync --locked
uv run jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=1200 --ExecutePreprocessor.kernel_name=python3 --output Entrega_2_ejecutada.ipynb Entrega_2_Recetas.ipynb
```

El procesamiento genera `datos_proyecto/` y `entrega_2/` en la carpeta de trabajo. Para repetir con el mismo extracto, ejecutar desde el inicio. Si cambia el ZIP, eliminar primero `datos_proyecto/` para extraer la nueva versión. Los tiempos de comparación pueden variar entre ejecuciones. El informe usa las mediciones originales de Colab.
