# 🌦️ Airflow OpenWeather ETL Pipeline

An automated ETL pipeline built using **Apache Airflow** to extract real-time weather data from the **OpenWeather API**, transform it using Python, and load the processed data into **PostgreSQL** and **Amazon S3**.  
The entire setup is containerized using **Docker Compose** and deployed on an **AWS EC2** instance.

---

## Project Overview

This project demonstrates a production-ready ETL workflow:

- **Extract** weather data from the OpenWeather API  
- **Transform** raw JSON data (temperature conversion, timestamp formatting, normalization)  
- **Load** the cleaned records into:  
  - **Amazon S3** (CSV format)  
  - **PostgreSQL** (structured table)

Orchestration is handled through **Apache Airflow**, ensuring automation, scheduling, retries, and monitoring.

---

## Tech Stack

| Component          | Purpose                     |
|-------------------|-----------------------------|
| Apache Airflow    | Workflow orchestration      |
| Python / Pandas   | Data transformation         |
| OpenWeather API   | Weather data source         |
| PostgreSQL        | Relational database         |
| Amazon S3         | Data storage (CSV output)   |
| Docker Compose    | Containerization            |
| AWS EC2           | Cloud deployment            |

---

## ETL Workflow

### 1. **Extract**
Airflow makes a GET request to the OpenWeather API and retrieves live weather information.

### 2. **Transform**
- Convert temperature from **Kelvin → Fahrenheit**
- Format timestamps
- Convert JSON to a normalized structure

### 3. **Load**
- Upload the processed CSV file to **Amazon S3**
- Insert transformed rows into a **PostgreSQL** table

---

## Airflow DAG Tasks

| Task ID                     | Description                                     |
|-----------------------------|-------------------------------------------------|
| `is_weather_api_ready`      | Checks API availability                         |
| `extract_weather_data`      | Fetches latest weather data                     |
| `transform_load_weather_data` | Transforms and loads data into S3 & Postgres |

---

## Project Structure
Airflow-OpenWeather-Pipeline/
│
├── docker-compose.yaml # Airflow, Postgres, Redis, PgAdmin containers
├── Dockerfile # Custom Airflow image
├── weather_dag-modify.py # Main Airflow ETL DAG
└── README.md # Project documentation


---

## Airflow Connections Setup

### 1️⃣ OpenWeather API Connection
- **Conn ID:** `weathermap_api`  
- **Conn Type:** `HTTP`  
- **Host:** `https://api.openweathermap.org`  

### 2️⃣ PostgreSQL Connection
- **Conn ID:** `postgres_default`  
- **Conn Type:** `Postgres`  
- **Host:** `postgres`  
- **Schema:** `airflow`  
- **Login:** `airflow`  
- **Password:** `airflow`  
- **Port:** `5432`  

---

## Deployment (AWS EC2)

1. Install Docker & Docker Compose  
2. Clone this repository  
3. Run:

```bash
docker-compose up -d


