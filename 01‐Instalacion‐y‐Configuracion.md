# ⚙️ Instalación y Configuración

El proyecto AI-MELT está paquetizado en Python para garantizar un despliegue aislado y reproducible.

## 1. Requisitos Previos
* Python 3.10 o superior.
* Credenciales de acceso a las APIs de Anthropic y OpenAI (para el Stage 01).

## 2. Creación del Entorno
Clona el repositorio e inicializa un entorno virtual para aislar las dependencias del sistema:

```bash
python -m venv .venv
source .venv/bin/activate  # En Windows: .venv\Scripts\activate
python -m pip install --upgrade pip