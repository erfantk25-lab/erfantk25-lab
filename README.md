<p align="center">
  <img src="https://raw.githubusercontent.com/erfantk25-lab/erfantk25-lab/main/banner.svg?v=20261204-new" alt="Erfan Tahmasebi — MLOps Engineering Portfolio" width="100%">
</p>

<p align="center">
  <strong>MLOps Engineering Student · Nackademin · Stockholm, Sweden</strong><br>
  Building reliable machine learning systems — from data quality and model training to APIs, containers and deployment.
</p>

<p align="center">
  <a href="https://erfantk25-lab.github.io/"><img src="https://img.shields.io/badge/PORTFOLIO-Visit%20website-2493BF?style=for-the-badge&labelColor=F4F7FC" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/erfan-tahmasbikondroodi/"><img src="https://img.shields.io/badge/LINKEDIN-Connect-347FAF?style=for-the-badge&logo=linkedin&logoColor=FFFFFF&labelColor=F4F7FC" alt="LinkedIn"></a>
  <a href="mailto:erfan.tahmasbikondroodi@yh.nackademin.se"><img src="https://img.shields.io/badge/EMAIL-Contact-587FB8?style=for-the-badge&logo=gmail&logoColor=FFFFFF&labelColor=F4F7FC" alt="Email"></a>
</p>

<p align="center">
  <sub>ML SERVING&nbsp;&nbsp; / &nbsp;&nbsp;DATA QUALITY&nbsp;&nbsp; / &nbsp;&nbsp;CI/CD&nbsp;&nbsp; / &nbsp;&nbsp;CONTAINERS&nbsp;&nbsp; / &nbsp;&nbsp;OBSERVABILITY</sub>
</p>

---

## Engineering focus

<table>
  <tr>
    <td width="33%" valign="top">
      <strong>01 · ML systems</strong><br>
      <sub>Data validation, model training and evaluation, experiment tracking, inference APIs.</sub>
    </td>
    <td width="33%" valign="top">
      <strong>02 · MLOps & delivery</strong><br>
      <sub>Docker, CI/CD, automated testing, reproducible workflows and deployment fundamentals.</sub>
    </td>
    <td width="33%" valign="top">
      <strong>03 · Connected systems</strong><br>
      <sub>RAG applications, LLM evaluation, edge telemetry, data pipelines and monitoring.</sub>
    </td>
  </tr>
</table>

I enjoy connecting the pieces that make an ML application useful beyond a notebook: reliable inputs, measurable models, maintainable services and repeatable delivery.

---

## Selected projects

### 01 · Study Buddy RAG
<p align="center">
  <img src="./study-buddy-banner.svg" alt="Study Buddy RAG project banner" width="100%">
</p>

**[Fullstack LLMOps Project](https://github.com/LAjoyan/Fullstack_LLMops_Project)** · <sub>COLLABORATIVE TEAM PROJECT</sub>

A full-stack Retrieval-Augmented Generation application that turns lecture transcriptions into an interactive study assistant for course questions, quizzes, flashcards and PDF exports.

- **Retrieval:** LanceDB semantic search with Cohere multilingual embeddings and source-aware answers.
- **Application:** FastAPI, Streamlit and Pydantic-AI agents.
- **LLMOps:** MLflow tracing, evaluation and prompt versioning.
- **Delivery:** Docker Compose; also deployed to Azure App Service during development.

<p align="center">
  <img src="https://img.shields.io/badge/Python-2493BF?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-347FAF?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/LanceDB-587FB8?style=flat-square" alt="LanceDB">
  <img src="https://img.shields.io/badge/Cohere-2493BF?style=flat-square" alt="Cohere">
  <img src="https://img.shields.io/badge/MLflow-347FAF?style=flat-square" alt="MLflow">
  <img src="https://img.shields.io/badge/Docker-587FB8?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

**Architecture & data flow**

<p align="center">
  <img src="./study-buddy-architecture.svg" alt="Study Buddy RAG architecture and data flow" width="100%">
</p>

<sub>Lecture content → multilingual embeddings → LanceDB retrieval → Pydantic-AI context assembly → grounded answer in the student application. MLflow records traces and evaluation data.</sub>

---

### 02 · Customer Churn MLOps
<p align="center">
  <img src="./fastapi-ml-serving-banner.svg" alt="Customer Churn MLOps project banner" width="100%">
</p>

**[FastAPI Docker ML Serving](https://github.com/erfantk25-lab/fastapi-docker-ml-serving)**

An end-to-end customer churn project focused on dependable model delivery, from data checks and model evaluation to a containerized prediction API.

- **Data quality:** Pandera schema validation and statistical drift checks.
- **Model lifecycle:** training, threshold evaluation, regression gate and optional MLflow tracking.
- **Serving & delivery:** FastAPI, Docker, artifact checksum verification, automated tests and GitHub Actions CI/CD.

<p align="center">
  <img src="https://img.shields.io/badge/Python-2493BF?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandera-347FAF?style=flat-square" alt="Pandera">
  <img src="https://img.shields.io/badge/scikit--learn-587FB8?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/MLflow-2493BF?style=flat-square" alt="MLflow">
  <img src="https://img.shields.io/badge/FastAPI-347FAF?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Docker-587FB8?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

<p>
  <a href="https://github.com/erfantk25-lab/fastapi-docker-ml-serving/blob/main/src/churn/demo.html"><img src="https://img.shields.io/badge/DEMO%20UI-View%20source-2493BF?style=for-the-badge&labelColor=F4F7FC" alt="Demo UI source"></a>
  <a href="https://github.com/erfantk25-lab/fastapi-docker-ml-serving/actions"><img src="https://img.shields.io/badge/CI-GitHub%20Actions-347FAF?style=for-the-badge&labelColor=F4F7FC" alt="GitHub Actions"></a>
</p>

**Architecture & data flow**

<p align="center">
  <img src="./customer-churn-architecture.svg" alt="Customer Churn MLOps architecture and data flow" width="100%">
</p>

<sub>Validated data → drift checks → model training and threshold evaluation → integrity-checked artifact → Dockerized FastAPI inference. GitHub Actions automates quality and delivery stages.</sub>

---

### 03 · Taxi Prediction — Full Stack
<p align="center">
  <img src="./taxi-prediction-banner-v3.svg" alt="Taxi Prediction project banner" width="100%">
</p>

**[Taxi Prediction Full Stack](https://github.com/erfantk25-lab/taxi-prediction-fullstack-ERFAN)** · <sub>INDIVIDUAL PROJECT</sub>

An application combining a regression model, prediction API and interactive map to estimate taxi fares from trip details.

- **User experience:** Streamlit interface for trip inputs and predictions.
- **Geospatial data:** OpenRouteService for route information and Folium for map display.
- **Inference:** FastAPI serving a saved scikit-learn regression pipeline.
- **Quality:** model comparison using RMSE and automated checks with GitHub Actions.

<p align="center">
  <img src="https://img.shields.io/badge/Python-2493BF?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-347FAF?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/FastAPI-587FB8?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Streamlit-2493BF?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Folium-347FAF?style=flat-square" alt="Folium">
</p>

**Architecture & data flow**

<p align="center">
  <img src="./taxi-prediction-architecture.svg" alt="Taxi Prediction architecture and data flow" width="100%">
</p>

<sub>Trip inputs → OpenRouteService route data → feature preparation → FastAPI and scikit-learn inference → predicted fare returned to Streamlit, with the route displayed in Folium.</sub>

---

### 04 · Edge Computing — Smart Grow
<p align="center">
  <img src="./edge-computing-banner.svg" alt="Smart Grow Edge Computing project banner" width="100%">
</p>

**[Edge Computing Project](https://github.com/erfantk25-lab/Edge-computing-project-)** · <sub>COLLABORATIVE PROJECT</sub>

An edge-IoT system using a Raspberry Pi Pico W to monitor environmental conditions, trigger local alerts and stream telemetry to a monitoring stack.

- **Device:** sensor readings and local buzzer/LED alerts on threshold breaches.
- **Messaging & storage:** MQTT with Mosquitto, a Python consumer and TimescaleDB.
- **Observability:** Grafana dashboards and Discord webhook alerts.
- **Simulation:** Wokwi digital twin.

<p align="center">
  <img src="https://img.shields.io/badge/Pico%20W-2493BF?style=flat-square" alt="Raspberry Pi Pico W">
  <img src="https://img.shields.io/badge/MicroPython-347FAF?style=flat-square" alt="MicroPython">
  <img src="https://img.shields.io/badge/MQTT-587FB8?style=flat-square&logo=mqtt&logoColor=white" alt="MQTT">
  <img src="https://img.shields.io/badge/TimescaleDB-2493BF?style=flat-square" alt="TimescaleDB">
  <img src="https://img.shields.io/badge/Grafana-347FAF?style=flat-square&logo=grafana&logoColor=white" alt="Grafana">
</p>

**Architecture & data flow**

<p align="center">
  <img src="./smart-grow-architecture.svg" alt="Smart Grow architecture and data flow" width="100%">
</p>

<sub>Pico W sensors → local threshold alerts → MQTT / Mosquitto → Python consumer → TimescaleDB → Grafana dashboards and Discord notifications. Wokwi is used to simulate the device.</sub>

---

## Technical toolkit

| Area | Tools and technologies |
|---|---|
| **Languages** | Python, SQL |
| **ML & data** | scikit-learn, Pandera, MLflow, LanceDB, Cohere |
| **APIs & apps** | FastAPI, Streamlit, Pydantic |
| **Delivery** | Docker, Git, GitHub Actions, Linux |
| **Cloud & monitoring** | Azure, Grafana, TimescaleDB, MQTT |

---

## LIA 1 · Internship

<p align="center">
  <img src="https://img.shields.io/badge/AVAILABLE-08%20FEB%20%E2%80%93%2021%20MAY%202027-2493BF?style=for-the-badge&labelColor=F4F7FC" alt="Available for LIA 1 from 8 February to 21 May 2027">
</p>

I am looking for an **LIA 1 placement from 8 February to 21 May 2027**, preferably within **MLOps, ML Engineering or a related field**.

Based in **Stockholm, Sweden**, and open to on-site or hybrid opportunities. My experience is primarily academic and project-based; I distinguish individual work from collaborative team projects.

---

## Let's connect

<p align="center">
  <a href="mailto:erfan.tahmasbikondroodi@yh.nackademin.se"><img src="https://img.shields.io/badge/EMAIL-Contact-2493BF?style=for-the-badge&logo=gmail&logoColor=white&labelColor=F4F7FC" alt="Email"></a>
  <a href="https://www.linkedin.com/in/erfan-tahmasbikondroodi/"><img src="https://img.shields.io/badge/LINKEDIN-Connect-347FAF?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=F4F7FC" alt="LinkedIn"></a>
  <a href="https://erfantk25-lab.github.io/"><img src="https://img.shields.io/badge/PORTFOLIO-Visit%20website-587FB8?style=for-the-badge&logo=githubpages&logoColor=white&labelColor=F4F7FC" alt="Portfolio"></a>
</p>

<p align="center"><sub>BUILD WITH PURPOSE · AUTOMATE WITH CARE · IMPROVE CONTINUOUSLY</sub></p>
