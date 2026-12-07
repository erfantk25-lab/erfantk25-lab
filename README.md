<p align="center">
  <strong><a href="https://erfantk25-lab.github.io/">Portfolio</a> · <a href="https://github.com/erfantk25-lab/taxi-prediction-fullstack-ERFAN">Individual project: Taxi Prediction</a> · <a href="https://github.com/LeoLindqvist123/ci-cd-pipeline/pulls?q=is%3Apr+is%3Amerged+author%3Aerfantk25-lab">My 5 merged CI/CD PRs</a></strong>
</p>

<p align="center">
  <strong>Seeking LIA 1 · 8 February–21 May 2027 · Stockholm</strong>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/erfantk25-lab/erfantk25-lab/main/profile-hero-orbit.svg?v=20261204-portfolio" alt="Erfan Tahmasebi — MLOps Engineering Portfolio" width="100%">
</p>

<p align="center">
  <strong>MLOps Engineering Student · Nackademin · Stockholm, Sweden</strong><br>
  Building reliable ML systems through data quality, model delivery and automation.
</p>

<p align="center">
  <a href="https://erfantk25-lab.github.io/"><img src="https://img.shields.io/badge/PORTFOLIO-Visit%20website-2493BF?style=for-the-badge&labelColor=F4F7FC" alt="Portfolio website"></a>
  <a href="https://www.linkedin.com/in/erfan-tahmasbikondroodi/"><img src="https://img.shields.io/badge/LINKEDIN-Connect-347FAF?style=for-the-badge&logo=linkedin&logoColor=FFFFFF&labelColor=F4F7FC" alt="LinkedIn"></a>
  <a href="mailto:erfan.tahmasbikondroodi@yh.nackademin.se"><img src="https://img.shields.io/badge/EMAIL-Contact-587FB8?style=for-the-badge&logo=gmail&logoColor=FFFFFF&labelColor=F4F7FC" alt="Email"></a>
</p>

<p align="center">
  <sub>PYTHON&nbsp; · &nbsp;MACHINE LEARNING&nbsp; · &nbsp;FASTAPI&nbsp; · &nbsp;DOCKER&nbsp; · &nbsp;CI/CD&nbsp; · &nbsp;MLFLOW</sub>
</p>

---

## Start here

- **Built independently:** [Taxi Prediction](https://github.com/erfantk25-lab/taxi-prediction-fullstack-ERFAN) connects a scikit-learn model, a FastAPI service and an interactive Streamlit map.
- **Contributed in a team:** Five merged CI/CD PRs, including [Docker packaging and smoke tests](https://github.com/LeoLindqvist123/ci-cd-pipeline/pull/36) and [statistical data-drift checks](https://github.com/LeoLindqvist123/ci-cd-pipeline/pull/39).
- **Practised deployment independently:** [Kubernetes coursework](https://github.com/erfantk25-lab/fastapi-docker-ml-serving/tree/main/k8s) documents how I deployed and checked the inference service in a learning environment.

---

## Engineering profile

I study **MLOps Engineering at Nackademin (2025–2028)** and focus on the engineering practices that make machine-learning applications reliable and maintainable: input validation, reproducible training, model evaluation, inference services, containers and automated delivery.

My experience is primarily academic and project-based. I distinguish individual work from collaborative team projects and describe the scope of my contribution where relevant.

<table>
  <tr>
    <td width="33%" valign="top">
      <strong>01 · ML systems</strong><br>
      <sub>Data validation, model training, evaluation, experiment tracking and inference APIs.</sub>
    </td>
    <td width="33%" valign="top">
      <strong>02 · Delivery engineering</strong><br>
      <sub>Docker, CI/CD, automated testing, artifact integrity and reproducible workflows.</sub>
    </td>
    <td width="33%" valign="top">
      <strong>03 · Connected AI</strong><br>
      <sub>RAG applications, LLM evaluation, edge telemetry and monitoring.</sub>
    </td>
  </tr>
</table>

## Individual project

### Taxi Prediction — Full Stack
<p align="center">
  <img src="./taxi-prediction-banner-v3.svg" alt="Taxi Prediction — individual full-stack machine learning project" width="100%">
</p>

**[Open repository](https://github.com/erfantk25-lab/taxi-prediction-fullstack-ERFAN)** · <sub>INDIVIDUAL PROJECT</sub>

An end-to-end application that estimates taxi fares from trip details by combining a regression model, a prediction API and an interactive geographic interface.

| Component | Responsibility |
|---|---|
| Streamlit | Trip inputs, predictions and user interface |
| OpenRouteService | Geocoding and route information |
| FastAPI | Prediction API and backend inference |
| scikit-learn | Reproducible regression pipeline |
| Folium | Interactive route visualization |

<p align="center">
  <img src="https://img.shields.io/badge/Python-2493BF?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-347FAF?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/FastAPI-587FB8?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Streamlit-2493BF?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Folium-347FAF?style=flat-square" alt="Folium">
</p>

[README and architecture](https://github.com/erfantk25-lab/taxi-prediction-fullstack-ERFAN#architecture) · [GitHub Actions](https://github.com/erfantk25-lab/taxi-prediction-fullstack-ERFAN/actions)

**Engineering highlights:** model comparison using RMSE, a saved preprocessing-and-regression pipeline, a separate API process, and automated training/API checks.

---

## MLOps engineering case study

### Customer Churn — Model Delivery
<p align="center">
  <img src="./fastapi-ml-serving-banner.svg" alt="Customer Churn MLOps — model delivery and FastAPI serving" width="100%">
</p>

**[FastAPI Docker ML Serving](https://github.com/erfantk25-lab/fastapi-docker-ml-serving)**

An educational engineering repository documenting a customer-churn ML delivery pipeline: schema and drift checks, model training and evaluation, artifact lineage and integrity, FastAPI inference, Docker packaging and CI/CD.

- **Data quality:** Pandera schema validation and statistical drift checks.
- **Model lifecycle:** training, threshold evaluation, regression gate and MLflow tracking.
- **Serving:** FastAPI inference with artifact checksum verification.
- **Delivery:** Docker, automated tests, GitHub Actions and container publishing workflow.
- **Individual scope:** the underlying churn exercise was collaborative; the Kubernetes deployment mini-project documented in this repository was completed individually.

<p align="center">
  <img src="https://img.shields.io/badge/Pandera-2493BF?style=flat-square" alt="Pandera">
  <img src="https://img.shields.io/badge/MLflow-347FAF?style=flat-square" alt="MLflow">
  <img src="https://img.shields.io/badge/FastAPI-587FB8?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Docker-2493BF?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Kubernetes-347FAF?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/GitHub%20Actions-587FB8?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

<p align="center">
  <a href="https://github.com/erfantk25-lab/fastapi-docker-ml-serving/blob/main/src/churn/demo.html"><img src="https://img.shields.io/badge/DEMO%20UI-View%20source-2493BF?style=for-the-badge&labelColor=F4F7FC" alt="Demo UI source"></a>
  <a href="https://github.com/erfantk25-lab/fastapi-docker-ml-serving/actions"><img src="https://img.shields.io/badge/CI-Run%20history-347FAF?style=for-the-badge&labelColor=F4F7FC" alt="CI run history"></a>
</p>

[Architecture & data flow](https://github.com/erfantk25-lab/erfantk25-lab/blob/main/customer-churn-architecture.svg) · [Repository README](https://github.com/erfantk25-lab/fastapi-docker-ml-serving#readme)

---

## Collaborative team projects

*The following projects are presented as team work. Their project repositories and source files have not been changed as part of this profile update.*

### Study Buddy RAG
<p align="center">
  <img src="./study-buddy-banner.svg" alt="Study Buddy RAG collaborative project" width="100%">
</p>

**[Fullstack LLMOps Project](https://github.com/LAjoyan/Fullstack_LLMops_Project)** · <sub>COLLABORATIVE TEAM PROJECT</sub>

A full-stack Retrieval-Augmented Generation study assistant that uses lecture material to support course questions, quizzes, flashcards and PDF exports.

- **Retrieval:** Cohere multilingual embeddings and LanceDB semantic search.
- **Application:** FastAPI, Streamlit and Pydantic AI.
- **LLMOps:** MLflow tracing and evaluation.
- **Delivery:** Docker Compose and an Azure App Service deployment during development.

[Project repository](https://github.com/LAjoyan/Fullstack_LLMops_Project) · [Architecture & data flow](https://github.com/erfantk25-lab/erfantk25-lab/blob/main/study-buddy-architecture.svg)

### Smart Grow — Edge Computing
<p align="center">
  <img src="./edge-computing-banner.svg" alt="Smart Grow collaborative edge computing and IoT project" width="100%">
</p>

**[Edge Computing Project](https://github.com/erfantk25-lab/Edge-computing-project-)** · <sub>COLLABORATIVE TEAM PROJECT</sub>

An edge-IoT environmental monitoring system using a Raspberry Pi Pico W, local alerts and a telemetry pipeline.

- **Edge device:** sensor readings and local buzzer/LED alerts.
- **Messaging:** MQTT and Mosquitto with a Python consumer.
- **Storage and monitoring:** TimescaleDB and Grafana dashboards.
- **Notifications and simulation:** Discord alerts and a Wokwi simulation.

[Project repository](https://github.com/erfantk25-lab/Edge-computing-project-) · [Architecture & data flow](https://github.com/erfantk25-lab/erfantk25-lab/blob/main/smart-grow-architecture.svg)

---

## Technical toolkit

| Area | Technologies used in coursework and projects |
|---|---|
| **Languages** | Python, SQL |
| **Machine learning & data** | scikit-learn, Pandera, MLflow, LanceDB, Cohere |
| **APIs & applications** | FastAPI, Streamlit, Pydantic |
| **Containers & automation** | Docker, Git, GitHub Actions, Linux |
| **Cloud & observability** | Azure, TimescaleDB, Grafana, MQTT |
| **Orchestration learning** | Kubernetes with kind |

## LIA 1 · Internship

<p align="center">
  <img src="https://img.shields.io/badge/AVAILABLE-08%20FEB%20%E2%80%93%2021%20MAY%202027-2493BF?style=for-the-badge&labelColor=F4F7FC" alt="Available for LIA 1 from 8 February to 21 May 2027">
</p>

I am looking for an **LIA 1 placement from 8 February to 21 May 2027**, preferably within **MLOps, ML Engineering or AI infrastructure**.

Based in **Stockholm, Sweden**, and open to on-site or hybrid opportunities. I am looking forward to learning from experienced engineers and contributing to practical engineering work.

---

## Let's connect

<p align="center">
  <a href="mailto:erfan.tahmasbikondroodi@yh.nackademin.se"><img src="https://img.shields.io/badge/EMAIL-Contact-2493BF?style=for-the-badge&logo=gmail&logoColor=white&labelColor=F4F7FC" alt="Email"></a>
  <a href="https://www.linkedin.com/in/erfan-tahmasbikondroodi/"><img src="https://img.shields.io/badge/LINKEDIN-Connect-347FAF?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=F4F7FC" alt="LinkedIn"></a>
  <a href="https://erfantk25-lab.github.io/"><img src="https://img.shields.io/badge/PORTFOLIO-Visit%20website-587FB8?style=for-the-badge&logo=githubpages&logoColor=white&labelColor=F4F7FC" alt="Portfolio"></a>
</p>

<p align="center"><sub>BUILD WITH PURPOSE · AUTOMATE WITH CARE · IMPROVE CONTINUOUSLY</sub></p>
