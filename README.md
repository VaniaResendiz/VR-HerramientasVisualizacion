# HerramientasVisualizacion
# Dashboard de análisis del tipo de cambio – Banco de México

## Descripción del proyecto

Este proyecto consiste en la integración de la API del Sistema de Información Económica (SIE) de Banco de México mediante Python y Streamlit.

El objetivo es consultar, procesar y visualizar información histórica del tipo de cambio del peso mexicano frente al dólar estadounidense.

## Tecnologías utilizadas

- Python
- Streamlit
- Pandas
- Matplotlib
- Seaborn
- Requests
- API REST de Banco de México

## Funcionalidades del dashboard

- Consulta de información económica mediante la API.
- Visualización del comportamiento histórico del tipo de cambio.
- Cálculo de medias móviles.
- Comparación de cambios mensuales.
- Variación porcentual anual.
- Promedio del tipo de cambio por mes y año.
- Consulta y descarga de los datos en formato CSV.

## Instalación

Clonar el repositorio:

```bash
git clone https://github.com/VaniaResendiz/VR-HerramientasVisualizacion.git
cd VR-HerramientasVisualizacion
```

Crear un entorno virtual:

```bash
python3 -m venv venv
source venv/bin/activate
```

Instalar dependencias:

```bash
pip install -r requirements.txt
```

## Configuración de la API

1. Solicitar un token de acceso de Banco de México.
2. Crear la carpeta `.streamlit`.
3. Crear el archivo `secrets.toml`.
4. Agregar el token de forma privada:

```toml
banxico_token = "TU_TOKEN"
```

No compartir ni subir este archivo a GitHub.

## Ejecutar el dashboard

```bash
streamlit run dashboard_banxico.py
```

Abrir en el navegador:

```text
http://localhost:8501
```

## Evidencias

Se incluyen capturas del funcionamiento del dashboard y de sus visualizaciones.

## Autora

Vania Reséndiz

Proyecto académico – Herramientas de Visualización.


Comando pal git

''' winget install --id Git.git -e --source winget '''
