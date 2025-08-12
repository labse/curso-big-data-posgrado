# 📚 Curso Intensivo de Big Data – Nivel Posgrado

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Made with Python](https://img.shields.io/badge/Made%20with-Python-blue.svg)](https://www.python.org/)
[![Apache Spark](https://img.shields.io/badge/Apache%20Spark-3.5-orange)](https://spark.apache.org/)

Curso práctico de 16 semanas para formar profesionales capaces de **diseñar, implementar y operar pipelines Big Data** con Spark, Kafka, Airflow y Docker.

---

## 🎯 Objetivos de aprendizaje
- Dominar conceptos y arquitectura Big Data (5V, almacenamiento distribuido, batch/streaming).
- Construir pipelines **ETL** con PySpark y formatos columnar (Parquet/Arrow).
- Procesar **streams en tiempo real** con Kafka + Spark Structured Streaming.
- Entrenar y evaluar modelos de **Machine Learning** con MLlib a escala.
- Desplegar componentes en **Docker** y organizar flujos con **Airflow** (intro).

---

## 🧭 Público objetivo
Estudiantes de posgrado de ingeniería o profesionales con bases de programación (Python) y sistemas operativos (Linux/WSL2).

---

## 🚀 Rápido inicio
```bash
# 1) Clonar y crear entorno
git clone https://github.com/USUARIO/curso-big-data-posgrado.git
cd curso-big-data-posgrado
python3 -m venv .venv && source .venv/bin/activate

# 2) Dependencias
pip install -r utils/requirements.txt

# 3) Abrí los notebooks por semana (Jupyter o VSCode)
#    o usa Colab subiendo el repo.
```

> **Colab:** una vez subido a GitHub, reemplazá `USUARIO/REPO` en estos enlaces:
- Semana 04 Spark SQL (Colab): `https://colab.research.google.com/github/USUARIO/REPO/blob/main/week04_spark/spark_sql_intro.ipynb`
- Semanas 11–12 MLlib (Colab): `https://colab.research.google.com/github/USUARIO/REPO/blob/main/week11_12_ml/mllib_regression.ipynb`

---

## 📆 Cronograma (síntesis)
- **W1** Intro Big Data y EDA en Python  
- **W2** SQL vs NoSQL: PostgreSQL y MongoDB  
- **W3** Hadoop (HDFS/MapReduce)  
- **W4–W5** Apache Spark: DataFrames/SQL y procesamiento de logs  
- **W6** Kafka + Spark Streaming  
- **W7–W10** ETL + visualización (Parquet/Plotly)  
- **W11–W12** ML a escala con MLlib  
- **W13** Despliegue con Docker  
- **W14–W16** Proyecto final integrador  

👉 El detalle completo está en [`SYLLABUS.md`](SYLLABUS.md).

---

## 📦 Estructura del repo
```
week01_intro/           # Fundamentos y primer EDA
week02_databases/       # PostgreSQL / MongoDB demos
week03_hadoop/          # HDFS y MapReduce
week04_spark/           # Spark SQL
week05_spark/           # Logs con Spark
week06_kafka/           # Kafka + Python
week07_10_etl_viz/      # ETL + Parquet + gráficos
week11_12_ml/           # MLlib (regresión)
week13_docker/          # Dockerfile + compose
utils/                  # requirements.txt y utilidades
```

---

## 🧪 Requisitos y versión sugerida
- Python ≥ 3.10, Java 11, Docker 24+ (opcional), Linux/WSL2 o Colab.
- Memoria 8–16 GB recomendada para Spark local.

---

## 🤝 Contribuir
Ver [`CONTRIBUTING.md`](CONTRIBUTING.md). Para discusiones y propuestas de temas, abrí un **Issue**.

---

## 📜 Licencia
**MIT** – ver [`LICENSE`](LICENSE).
---
## 🗺️ Arquitectura General del Curso
![Arquitectura del Curso](utils/curso_big_data_architecture.png)
