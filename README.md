# Cloud-AI-Job-Engine

Motor automatizado en **Python** para extraer, filtrar y clasificar ofertas laborales desde múltiples portales (LinkedIn, Get on Board y portales locales), evaluando el calce técnico contra un perfil objetivo mediante **Google Gemini (`google-genai`)**.

## Arquitectura

```mermaid
flowchart LR
    A["Portales de Empleo"] --> B["Extracción con Playwright + Requests (tenacity)"]
    B --> C["Limpieza y normalización (Pandas)"]
    C --> D["Clasificación y scoring con Google Gemini"]
    D --> E["BigQuery / Google Sheets (gspread)"]
```

## Qué hace el pipeline

- **Extracción resiliente:** Recolecta avisos con `Playwright` y `requests`, usando políticas de reintento (`tenacity`) para tolerar fallos intermitentes de red o carga.
- **Estructuración con LLM:** Procesa descripciones no estructuradas con la API de **Google Gemini** (`google-genai`) para extraer stack, modalidad, seniority y puntaje de coincidencia.
- **Almacenamiento y seguimiento:** Persiste los resultados en **Google BigQuery** y actualiza un tablero operativo en **Google Sheets** (`gspread` + `gspread-formatting`) para revisión diaria.

## Estructura del repositorio

```text
Cloud-AI-Job-Engine/
├── ai-automations/       # Prompts, evaluación y clasificación con Gemini
├── backend-services/     # Scrapers y conectores de extracción
├── data-engineering/     # Transformación en Pandas y carga a BigQuery/Sheets
├── infrastructure/       # Configuración de ejecución programada
└── requirements.txt
```

## Requisitos y ejecución local

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
playwright install
```

Configura las variables de entorno en `.env` (API key de Gemini y credenciales de Google Cloud / Sheets) antes de correr los módulos del pipeline.
