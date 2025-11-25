# 📦 Amazon Electronics Risk Monitor (Nowcasting System)

![Python](https://img.shields.io/badge/Python-3.11-blue) ![FastAPI](https://img.shields.io/badge/Backend-FastAPI-green) ![Streamlit](https://img.shields.io/badge/Frontend-Streamlit-red) ![Big Data](https://img.shields.io/badge/BigData-Spark%2FHDFS-orange)

Sistema de **Nowcasting** diseñado para la categoría *Electronics* de Amazon. Esta herramienta estima la probabilidad de devoluciones, identifica productos en riesgo crítico y genera un **Mapa de Causas Raíz** (batería, compatibilidad, calidad) accionable para la toma de decisiones operativas.

---

## 📋 Tabla de Contenidos
1. [Descripción del Proyecto](#-descripción-del-proyecto)
2. [Arquitectura de la Solución](#-arquitectura-de-la-solución)
3. [Estructura del Proyecto](#-estructura-del-proyecto)
4. [Requisitos Previos](#-requisitos-previos)
5. [Instalación y Configuración](#-instalación-y-configuración)
6. [Ejecución Local (Demo)](#-ejecución-local-demo)
7. [Despliegue Público con Ngrok](#-despliegue-público-con-ngrok)

---

## 📖 Descripción del Proyecto

En el comercio electrónico, esperar a los reportes mensuales de ventas para identificar fallos en productos es demasiado tarde. Este proyecto resuelve ese problema mediante:

* **Ranking de Riesgo:** Un algoritmo de Machine Learning (Regresión Logística en Spark) que predice la probabilidad de que una reseña sea negativa (1-2 estrellas).
* **Mapa de Causas:** Procesamiento de Lenguaje Natural (NLP) para categorizar *por qué* fallan los productos (ej. "no_funciona", "baja_calidad").
* **Dashboard Operativo:** Una interfaz en Streamlit que permite filtrar por volumen de ventas y profundizar en la evidencia textual.

---

## 🏗️ Arquitectura de la Solución

El proyecto sigue una arquitectura desacoplada de **Backend-Frontend** alimentada por un Pipeline de Big Data:

1.  **Pipeline ETL (Batch):** Procesado en **Apache Spark**. Ingiere datos crudos, entrena el modelo y pre-calcula los KPIs en la **Zona Gold** del Data Lake (HDFS).
2.  **API de Servicio (Backend):** Desarrollada en **FastAPI**. Implementa un patrón híbrido que lee los resultados pre-calculados (archivos Parquet) desde el disco local (para demo) o HDFS (en producción).
3.  **Dashboard (Frontend):** Desarrollado en **Streamlit**. Consume la API y visualiza los datos mediante gráficos interactivos.

---

## 📂 Estructura del Proyecto

```text
ratingsprojectamazon/
│
├── backend_api_riesgo/        # 🧠 EL CEREBRO (API FastAPI)
│   ├── app/
│   │   ├── api_v1/            # Endpoints (Rutas)
│   │   ├── data_access/       # Lector de Parquet (Híbrido HDFS/Local)
│   │   ├── services/          # Lógica de negocio
│   │   └── main.py            # Punto de entrada
│   ├── local_data/            # 💾 DATOS (Snapshot de la Zona Gold para Demo)
│   └── requirements.txt       # Dependencias del Backend
│
├── frontend_dashboard/        # 🎨 LA CARA (Dashboard Streamlit)
│   ├── app.py                 # Código de la aplicación visual
│   └── requirements.txt       # Dependencias del Frontend
│
└── pipeline_amazon_etl/       # ⚙️ EL MOTOR (Spark)
    └── (Scripts de ETL y Notebooks de entrenamiento)
```

---

## ⚙️ Requisitos Previos

Para ejecutar la demostración en tu máquina local, necesitas:

- Python 3.10 o superior.
- Git.
- (Opcional pero recomendado) Un entorno virtual (venv).
- Ngrok (si deseas compartir el proyecto públicamente en la presentación).