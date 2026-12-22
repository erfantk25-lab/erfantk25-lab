![Erfan Tahmasebi – MLOps Engineering Student](profile-banner-mono.svg?v=3)

**Seeking LIA 1 · 8 February–21 May 2027 · Stockholm or remote**

I’m an MLOps Engineering student at Nackademin. In my projects, I train models, serve predictions through APIs, and automate the checks that catch bad data or broken deployments.

[Portfolio](https://erfantk25-lab.github.io/) · [CV in English](https://erfantk25-lab.github.io/cv/en/) · [CV på svenska](https://erfantk25-lab.github.io/cv/)

## Featured projects

### FastAPI on Kubernetes

<a href="https://github.com/LeoLindqvist123/ci-cd-pipeline/pull/38/files"><img src="docker-benchmark-portfolio.svg?v=2" alt="Team Docker benchmark: from approximately 620 MB to 378 MB uncompressed" width="100%"></a>

In my **individual extension** to the team’s churn project, I traced an `exec format error` to a CPU architecture mismatch. I built the image for ARM64 and AMD64, then checked rollout, rollback and `/health` in `kind` and the course cluster.

[GitHub repo](https://github.com/erfantk25-lab/fastapi-docker-ml-serving) · [My contribution](https://github.com/erfantk25-lab/fastapi-docker-ml-serving#my-contribution-at-a-glance) · [Kubernetes files](https://github.com/erfantk25-lab/fastapi-docker-ml-serving/tree/main/k8s)

### Taxi Price Prediction

<img src="https://erfantk25-lab.github.io/assets/project-banners/taxi-mono.svg" alt="Taxi Prediction project banner" width="100%">

I connected a Streamlit interface to a FastAPI service and a scikit-learn fare model, and wrote API tests for valid and invalid inputs. The demo uses a Stockholm route to show the interface; the model was trained on synthetic fares, not local taxi prices.

[GitHub repo](https://github.com/erfantk25-lab/taxi-prediction-fullstack-ERFAN) · [Watch the demo](https://github.com/erfantk25-lab/taxi-prediction-fullstack-ERFAN#watch-the-app-estimate-a-fare)

### Machine Learning Coursework

<img src="coursework-card-mono.svg" alt="Plot with a rising line" width="100%">

Individual notebooks on data wrangling, regression and classification with pandas and scikit-learn.

[GitHub repo](https://github.com/erfantk25-lab/machine_learning_erfan_tahmasbikondroodi_mlops25)

## Collaborative team projects

*These are team projects.*

### Customer Churn CI/CD

<img src="churn-ci-card-mono.svg" alt="Three steps in a CI/CD pipeline" width="100%">

[Five merged pull requests](https://github.com/LeoLindqvist123/ci-cd-pipeline/pulls?q=is%3Apr+is%3Amerged+author%3Aerfantk25-lab) cover drift detection, Docker builds and smoke tests, model versioning and Ruff in CI.

In one [measured comparison](https://github.com/LeoLindqvist123/ci-cd-pipeline/pull/38/files), my multi-stage Docker build reduced the team’s uncompressed image from **620 MB to 378 MB (about 39%)**.

[GitHub repo](https://github.com/LeoLindqvist123/ci-cd-pipeline)

### Study Buddy RAG
<p align="center">
  <img src="https://erfantk25-lab.github.io/assets/project-banners/study-buddy-mono.svg" alt="Study Buddy RAG collaborative project" width="100%">
</p>

**[Fullstack LLMOps Project](https://github.com/LAjoyan/Fullstack_LLMops_Project)** · <sub>COLLABORATIVE TEAM PROJECT</sub>

A full-stack Retrieval-Augmented Generation study assistant that uses lecture material to support course questions, quizzes, flashcards and PDF exports.

- **Retrieval:** Cohere multilingual embeddings and LanceDB semantic search.
- **Application:** FastAPI, Streamlit and Pydantic AI.
- **LLMOps:** MLflow tracing and evaluation.
- **Delivery:** Docker Compose and an Azure App Service deployment during development.

[GitHub repo](https://github.com/LAjoyan/Fullstack_LLMops_Project) · [Architecture & data flow](https://github.com/erfantk25-lab/erfantk25-lab/blob/main/study-buddy-architecture.svg)

### Smart Grow — Edge Computing
<p align="center">
  <img src="https://erfantk25-lab.github.io/assets/project-banners/edge-mono.svg" alt="Smart Grow collaborative edge computing and IoT project" width="100%">
</p>

**[Edge Computing Project](https://github.com/erfantk25-lab/Edge-computing-project-)** · <sub>COLLABORATIVE TEAM PROJECT</sub>

An edge-IoT environmental monitoring system using a Raspberry Pi Pico W, local alerts and a telemetry pipeline.

- **Edge device:** sensor readings and local buzzer/LED alerts.
- **Messaging:** MQTT and Mosquitto with a Python consumer.
- **Storage and monitoring:** TimescaleDB and Grafana dashboards.
- **Notifications and simulation:** Discord alerts and a Wokwi simulation.

[GitHub repo](https://github.com/erfantk25-lab/Edge-computing-project-) · [Architecture & data flow](https://github.com/erfantk25-lab/erfantk25-lab/blob/main/smart-grow-architecture.svg)

## Technical toolkit

- **ML and data:** Python, SQL, pandas, scikit-learn, MLflow
- **Serving and delivery:** FastAPI, Docker, Kubernetes, GitHub Actions, pytest
- **Telemetry:** MQTT, TimescaleDB, Grafana

[Portfolio](https://erfantk25-lab.github.io/) · [LinkedIn](https://www.linkedin.com/in/erfan-tahmasbikondroodi/) · [Email](mailto:erfan.tahmasbikondroodi@yh.nackademin.se)
