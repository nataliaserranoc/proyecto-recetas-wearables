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
