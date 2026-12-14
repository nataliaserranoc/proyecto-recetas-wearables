# Registro de decisiones

| Fecha y etapa | Decisión | Alternativa y motivo |
|---|---|---|
| 13-12-2026 / E2 | pandas en Colab. | PySpark. El extracto permite ejecución local. |
| 13-12-2026 / E2 | ELT y originales conservados. | Transformar antes de almacenar. Conservar el origen facilita reprocesar. |
| 13-12-2026 / E2 | Parquet en Silver y Gold. | CSV. Parquet redujo 34,6 % el espacio en la prueba. |
| 13-12-2026 / E2 | Mes UTC en Silver y local en hechos. | Una sola partición. Se conserva la fecha local del análisis. |
| 13-12-2026 / E2 | Usar session_id y comida_id del origen. | Crear identificadores internos como se propuso en E1. El origen ya los aporta. |
| 13-12-2026 / E2 | Primera aparición por identificador. | Conservar todas. Evita contar sesiones repetidas. |
| 13-12-2026 / E2 | Excluir 48 comidas con recetas inexistentes. | Conservar referencias sin catálogo. Se necesita una receta válida para el análisis. |
| 13-12-2026 / E2 | Caminar, correr y bicicleta. | Incluir fuerza. Mantiene el alcance del objetivo de E1. |
| 13-12-2026 / E2 | Una comida por sesión elegible más reciente. | Asociar a varias sesiones. Evita duplicar hechos. |
| 13-12-2026 / E2 | Reconstrucción completa del extracto. | Actualización incremental. Simplifica reintentos y llegadas tardías. |

## Entrega 3

| Fecha y etapa | Decisión | Alternativa y motivo |
|---|---|---|
| 14-12-2026 / E3 | Mantener el objetivo descriptivo y construir un panel. | Modelo predictivo. El panel responde al objetivo de E1 y a la alternativa permitida en E3. |
| 14-12-2026 / E3 | Extender el pipeline de E2 en un notebook separado. | Modificar la entrega anterior. Se conserva cada entrega identificable y se reutilizan sus transformaciones. |
| 14-12-2026 / E3 | Ventanas de siete días anteriores al inicio de sesión. | Usar el historial completo futuro. El límite temporal permite interpretar las variables históricas. |
| 14-12-2026 / E3 | Referencia anterior al 01-02-2008 UTC. | Mezclar fechas al azar. Se conserva el orden temporal y se compara con promedios previos. |
| 14-12-2026 / E3 | Snapshot Parquet y manifiesto SHA-256. | Sobrescribir sin versión. Se identifica el contenido y se facilita reproducirlo. |
| 14-12-2026 / E3 | HTML privado con agregados. | Publicar registros individuales. El equipo necesita indicadores y rankings. |
| 14-12-2026 / E3 | Conservar ProteinContent como valor original. | Afirmar su significado por porción sin verificarlo. Se documenta la limitación y se evita una interpretación nutricional no confirmada. |
| 14-12-2026 / E3 | PostgreSQL, S3, pandas y cron para el piloto propuesto. | Plataforma distribuida completa. Las capacidades corresponden al tamaño y frecuencia iniciales. |
