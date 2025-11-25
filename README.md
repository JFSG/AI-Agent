# AI Agent Research Assistant

Un agente inteligente que utiliza herramientas de búsqueda y modelos de IA para realizar investigaciones automáticas.

## Descripción

Este proyecto implementa un agente de IA que puede:
- Buscar información en la web utilizando DuckDuckGo
- Consultar Wikipedia para obtener información enciclopédica
- Generar resúmenes estructurados de investigaciones
- Guardar resultados en archivos de texto

El agente utiliza LangChain para orquestar las herramientas y puede usar modelos de OpenAI (GPT-4o-mini) o Anthropic Claude para procesar consultas de investigación.

## Requisitos

- Python 3.8+
- Clave de API de OpenAI
- Clave de API de Anthropic

## Instalación

1. Clona o descarga el proyecto
2. Instala las dependencias:

```bash
pip install -r requirements.txt
```

3. Configura las variables de entorno en el archivo `.env`:

```
OPENAI_API_KEY=tu_clave_openai
ANTHROPIC_API_KEY=tu_clave_anthropic
```

## Uso

Ejecuta el script principal:

```bash
python main.py
```

Se te pedirá que ingreses una consulta de investigación. El agente buscará información utilizando las herramientas disponibles y devuelverá un resumen estructurado con:
- **Tema**: El tema investigado
- **Resumen**: Descripción de los hallazgos
- **Fuentes**: Enlaces y referencias utilizadas
- **Herramientas usadas**: Qué herramientas se utilizaron en la investigación

## Estructura del Proyecto

```
├── main.py                 # Script principal del agente
├── tools.py               # Definición de las herramientas disponibles
├── requirements.txt       # Dependencias del proyecto
├── .env                   # Variables de entorno (no incluir en git)
├── .gitignore            # Archivo de exclusiones de git
└── README.md             # Este archivo
```

## Herramientas Disponibles

### Search Tool
Busca información en la web usando DuckDuckGo.

### Wikipedia Tool
Consulta Wikipedia para obtener información confiable sobre diversos temas.

### Save Tool
Guarda los resultados de la investigación en un archivo de texto con marca de tiempo.

## Dependencias

- `langchain`: Orquestación de agentes y herramientas
- `langchain-community`: Integraciones comunitarias
- `langchain-openai`: Integración con OpenAI
- `langchain-anthropic`: Integración con Anthropic
- `wikipedia`: Acceso a la API de Wikipedia
- `duckduckgo-search`: Búsqueda en web
- `python-dotenv`: Manejo de variables de entorno
- `pydantic`: Validación de datos

## Licencia

Libre de usar y modificar.
