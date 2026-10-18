# 🚀 Uso y Ejecución (CLI)

La ejecución del pipeline se realiza mediante scripts de línea de comandos (CLI) modulares ubicados en el directorio `scripts/`[cite: 1].

## Stage 00: Ingestión del Corpus
Prepara los archivos PDF o TXT crudos ubicándolos en `data/raw/corpus/`[cite: 1].

Puedes ejecutar el pipeline de forma progresiva para inspeccionar cada transformación:
```bash
python scripts/00_ingest_corpus.py --step discover
python scripts/00_ingest_corpus.py --step extract
python scripts/00_ingest_corpus.py --step detect-chapters
python scripts/00_ingest_corpus.py --step clean