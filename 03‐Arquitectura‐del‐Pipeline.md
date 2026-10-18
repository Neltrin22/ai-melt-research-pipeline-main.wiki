# 🏗️ Arquitectura del Pipeline

El diseño del pipeline asegura que el análisis de lenguaje natural sea trazable desde el PDF crudo hasta el grafo conceptual final. La base lógica de negocio reside en `src/ai_melt/`[cite: 1].

## Flujo de Procesamiento

1. **Stage 00 (Ingestión y NLP):** 
   * **Limpieza:** Se utiliza un sistema de heurísticas (expresiones regulares) para filtrar encabezados ruidosos, pies de página y notas numéricas[cite: 1].
   * **NLP:** Las tuberías de `spaCy` tokenizan, extraen lemas y aplican reglas POS y NER a cada oración segmentada, generando una base de datos tabular eficiente (Parquet)[cite: 1].
2. **Stage 01 (Procedimiento MIPVU):** 
   * Los scripts orquestan peticiones a las APIs de LLM utilizando prompts anidados (*Few-Shot*) para delimitar el significado contextual y el básico de las palabras[cite: 1]. 
   * Extrae los mapeos en formato JSON estricto, que posteriormente se aplanan en tablas relacionales de correspondencias ontológicas[cite: 1].
3. **Stage 02 - 05 (En desarrollo):** Etapas proyectadas para el análisis de convencionalización, generación de grafos de escenarios y síntesis del régimen narrativo[cite: 1].

## Convención de Datos
La arquitectura fomenta el uso de formatos binarios columnares (Parquet) para las transferencias entre scripts (`data/interim/`, `data/processed/`), garantizando rapidez y menor consumo de memoria al manejar grandes volúmenes de texto extraído[cite: 1].