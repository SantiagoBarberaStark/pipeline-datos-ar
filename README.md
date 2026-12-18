# Pipeline de datos económicos argentinos

Proyecto personal de aprendizaje en data engineering.

## Objetivo
Construir un pipeline que todos los días:
1. Traiga datos de una API pública argentina (fuente a definir: BCRA, datos.gob.ar o cotizaciones del dólar).
2. Los guarde en Google Cloud Storage en formato Parquet, particionados por fecha.
3. Los cargue a BigQuery para poder consultarlos.

## Stack previsto
- Python
- Apache Airflow (corriendo local con Astro CLI)
- Google Cloud Storage y BigQuery
- Docker

## Estructura
- `dags/`: DAGs de Airflow
- `src/`: código Python del pipeline

## Estado
🚧 En construcción. Por ahora solo está la estructura del repo.