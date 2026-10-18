# 🛠️ Mantenimiento y Contribución

Mantener la estabilidad del repositorio exige disciplina en el control de versiones y el aseguramiento de la calidad del código.

## 1. Reglas de Control de Versiones
La gestión del flujo de trabajo se realiza mediante ramas funcionales (branching). 
* Todo desarrollo de nuevas heurísticas o ajustes en el NLP debe nacer de la rama principal (`main`) en una rama descriptiva (ej. `feature/mejoras-regex`).
* El archivo `.gitignore` ya está configurado para omitir cachés (`__pycache__`), entornos `.venv/`, salidas transaccionales (`outputs/logs/`) y los datos privados crudos (`data/raw/*`), garantizando que la información sensible no se filtre al repositorio[cite: 1].

## 2. Linters y Formateadores
El código exige el estándar definido por `black` y `ruff` dentro de la configuración `pyproject.toml`[cite: 1]. 
Para automatizar esta revisión, instala los hooks de Pre-Commit:
```bash
pre-commit install