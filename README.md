# HireVision AI 🚀

**Junior developers apply to jobs and face interviews blind: they don't know how their resume reads to a recruiter, which offers actually fit them, or how they perform under technical questions. HireVision AI analyzes your resume, matches you to job offers, simulates the interview, and tells you exactly what to improve.**

- 📄 **Resume analysis**: skills extracted, profile detected, scored, with optimization tips
- 🎯 **Job matching**: a compatibility score between your resume and each job offer
- 🎤 **Interview simulation**: adaptive technical questions with technical, vocal, and behavioral feedback
- 📊 **Developer Readiness Score**: Backend, Frontend, Database, DevOps, Soft Skills, Interview
- 🗺️ **Personalized roadmap**: a weekly plan built from your detected gaps
- 🌐 **Multilingual**: French, English, Arabic (RTL)

🔗 **[Live demo](https://hirevision-frontend.gentlebay-58ff12f9.swedencentral.azurecontainerapps.io/frontoffice/home)** · 🐳 `docker compose up --build` · 🏗️ [Architecture](#-architecture)

[![CI](https://github.com/safa-hmd/HireVision-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/safa-hmd/HireVision-ai/actions/workflows/ci.yml)
[![CD](https://github.com/safa-hmd/HireVision-ai/actions/workflows/cd.yml/badge.svg)](https://github.com/safa-hmd/HireVision-ai/actions/workflows/cd.yml)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-Container%20Apps-0078D4?logo=microsoftazure&logoColor=white)
![Status](https://img.shields.io/badge/status-completed-brightgreen)

<p align="center">
  <img src="docs/images/screenshots/dashboard.png" alt="HireVision AI dashboard with the Developer Readiness Score" width="900">
</p>

---

## 📑 Table of contents

- [Why HireVision AI](#-why-hirevision-ai)
- [Features](#-features)
- [Screenshots](#️-screenshots)
- [Quick start (Docker)](#-quick-start-docker)
- [Architecture](#-architecture)
- [Tech stack](#️-tech-stack)
- [Project structure](#-project-structure)
- [Local development](#-local-development-without-docker)
- [Tests](#-tests)
- [CI/CD](#-cicd)
- [Azure deployment](#️-azure-deployment)
- [Security](#-security)
- [Challenges and future work](#️-challenges-and-future-work)
- [Author](#-author)

---

## 🎯 Why HireVision AI

| Problem | What HireVision AI does |
|---|---|
| You don't know how your resume is judged | Scores it, extracts skills, gives concrete recommendations |
| You don't know which offers fit you | Computes a compatibility score per job offer |
| Interviews are stressful and you can't practice realistically | Simulates adaptive technical interviews and analyzes your answers (content, voice, behavior) |
| You don't know what to learn next | Builds a weekly roadmap from your gaps |

---

## ✨ Features

### Candidate

- 📄 **AI resume analysis**: skill extraction, profile detection, overall score, optimization recommendations.
- 🎯 **Job matching**: compatibility score between a resume and job offers.
- 🎤 **Interview simulation**: adaptive questions by specialty with answer analysis.
- 📊 **Developer Readiness Score**: multi-axis score (Backend, Frontend, Database, DevOps, Soft Skills, Interview).
- 🗺️ **Personalized roadmap**: weekly career plan based on detected gaps.
- 🏅 **Gamification**: badges, progress tracking, performance history.
- 🌙 **Dark mode**: remembered across sessions.
- 🌐 **Multilingual**: French, English, Arabic (RTL).

### Administrator

- Analytics dashboard
- User, job offer, interview question, and subscription management
- Platform settings

---

## 🖼️ Screenshots

| Login | Dashboard: Readiness Score |
|---|---|
| <img src="docs/images/screenshots/login.png" alt="Login page" width="420"> | <img src="docs/images/screenshots/dashboard.png" alt="Candidate dashboard" width="420"> |

| Resume analysis | Job matching |
|---|---|
| <img src="docs/images/screenshots/cv-analysis.png" alt="Resume analysis" width="420"> | <img src="docs/images/screenshots/job-matching.png" alt="Job matching" width="420"> |

| Interview preparation | Live interview session |
|---|---|
| <img src="docs/images/screenshots/interview-prep.png" alt="Interview preparation" width="420"> | <img src="docs/images/screenshots/interview-session.png" alt="AI interview session" width="420"> |

<details>
<summary>Admin dashboard, CI/CD and Docker Hub screenshots</summary>

<p align="center">
  <img src="docs/images/screenshots/admin-dashboard.png" alt="Admin dashboard" width="900">
</p>
<p align="center">
  <img src="docs/images/screenshots/github-actions-ci.png" alt="GitHub Actions CI pipeline" width="900">
</p>
<p align="center">
  <img src="docs/images/screenshots/github-actions-cd.png" alt="GitHub Actions CD pipeline" width="900">
</p>
<p align="center">
  <img src="docs/images/screenshots/dockerhub-repos.png" alt="Docker Hub repositories" width="900">
</p>

</details>

---

## 🚀 Quick start (Docker)

```bash
git clone https://github.com/safa-hmd/HireVision-ai.git
cd HireVision-ai
cp .env.example .env      # then fill in the values below
docker compose up --build
```

Required values in `.env`:

```
GROQ_API_KEY=your_groq_api_key
JWT_SECRET=your_jwt_secret
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
MAIL_USERNAME=your_email
MAIL_PASSWORD=your_app_password
```

| Service | URL |
|---|---|
| Frontend | `http://localhost:4200` |
| Backend | `http://localhost:8086/HireVision` |
| Backend Swagger | `http://localhost:8086/HireVision/swagger-ui.html` |
| AI Service docs | `http://localhost:8000/docs` |
| Backend health | `http://localhost:8086/HireVision/actuator/health` |
| AI service health | `http://localhost:8000/health` |

Useful commands:

```bash
docker compose up -d         # detached mode
docker compose down          # stop and remove containers
docker compose down -v       # also remove volumes (resets the DB)
```

---

## 🏗️ Architecture

HireVision AI is a multi-layer system: an Angular frontend, a Spring Boot backend, a MySQL database, and a FastAPI AI microservice.

### Logical architecture

<p align="center">
  <img src="docs/images/architecture-logique.png" alt="HireVision AI logical architecture" width="900">
</p>

### Physical architecture

<p align="center">
  <img src="docs/images/architecture-physique.png" alt="HireVision AI physical architecture" width="900">
</p>

> **⚠️ Important:** these two diagrams are the source of truth for how the three services and the database talk to each other. Check them before changing any service URL, port, or network config.

---

## 🛠️ Tech stack

| Layer | Technologies |
|---|---|
| Frontend | Angular 17, TypeScript, RxJS, Chart.js, CoreUI, ngx-translate |
| Backend | Java 17, Spring Boot, Spring Security, JWT, Spring Data JPA, Hibernate, Maven, SpringDoc OpenAPI |
| AI / ML | Python, FastAPI, sentence-transformers (`paraphrase-multilingual-MiniLM-L12-v2`), pdfplumber, OpenCV, NumPy, Joblib, Groq LLM API |
| Data and services | MySQL, Google OAuth2, SMTP Gmail, Cloudinary |
| DevOps | Docker / Compose, Nginx, GitHub Actions, Docker Hub, Azure Container Apps, Azure Database for MySQL |

---

## 📁 Project structure

```
HireVision-ai/
├── HireVision-ai/                  # Spring Boot backend
│   ├── src/main/java/com/projet/hirevisionai/
│   │   ├── Config/  Controller/  Dto/  Entity/  Repository/
│   │   ├── Security/  ServiceImpl/  ServiceInterface/
│   │   └── HirevisionAiApplication.java
│   ├── src/main/resources/application.properties.example
│   ├── src/test/                   # JUnit5, Mockito, H2
│   ├── pom.xml
│   └── Dockerfile
│
├── HireVision-ai_FrontEnd/          # Angular frontend
│   ├── src/app/                    # auth, frontoffice, backoffice, guards, interceptors, services
│   ├── src/environments/           # environment.ts / environment.prod.ts
│   ├── angular.json  package.json
│   └── Dockerfile
│
├── ai-service/                      # FastAPI AI microservice
│   ├── main.py  extractor.py  ml_model.py  job_matcher.py
│   ├── interview_analyzer.py  question_generator.py
│   ├── llm_client.py  embeddings.py
│   ├── train_model.py  clean_dataset.py
│   ├── dataset.csv  dataset_clean.csv  model.joblib
│   ├── tests/                      # pytest
│   ├── requirements.txt
│   └── Dockerfile
│
├── docs/images/                     # diagrams and screenshots
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## 💻 Local development (without Docker)

**Prerequisites:** Java 17+, Maven, Node.js 18+, npm, Python 3.10+, MySQL 8.0

### 1. Spring Boot backend

```bash
cd HireVision-ai
cp src/main/resources/application.properties.example src/main/resources/application.properties
# edit application.properties, then:
./mvnw spring-boot:run            # Windows: mvnw.cmd spring-boot:run
```

Runs at `http://localhost:8086/HireVision`.

### 2. FastAPI AI service

```bash
cd ai-service
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env              # set GROQ_API_KEY=your_groq_api_key
python -m uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Runs at `http://localhost:8000` (docs at `/docs`).

### 3. Angular frontend

```bash
cd HireVision-ai_FrontEnd
npm install
npm start
```

Runs at `http://localhost:4200`.

---

## ✅ Tests

| Layer | Tools | Coverage |
|---|---|---|
| Backend | JUnit5, Mockito, H2 | Service unit tests, integration tests, controller tests (auth, user, CV, job offers, security) |
| Frontend | Jasmine / Karma | 19 `spec.ts` files: services, guards, interceptors, pipes |
| AI service | pytest | Job matching, ML model, resume extraction, question generation, LLM client, GitHub analysis |

```bash
cd HireVision-ai && ./mvnw test
cd HireVision-ai_FrontEnd && npm test
cd ai-service && pytest
```

---

## 🔄 CI/CD

**GitHub Actions** handles integration and delivery.

- **CI** (every `push` and `pull_request`): Maven backend build, Angular frontend build, Docker image builds via Compose.
- **CD** (after CI succeeds): log in to Docker Hub, build images, push them.

Required GitHub secrets: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`

Published images:

```
hamdisafa/hirevision-backend:latest
hamdisafa/hirevision-frontend:latest
hamdisafa/hirevision-ai-service:latest
```

---

## ☁️ Azure deployment

Deployed on **Azure Container Apps**, backed by **Azure Database for MySQL** (region: Sweden Central, resource group `hirevision-rg-swe`, registry: Docker Hub).

| Resource | Role |
|---|---|
| `hirevision-frontend` | Angular + Nginx |
| `hirevision-backend` | Spring Boot API |
| `hirevision-ai-service` | FastAPI microservice |
| `hirevision-mysql` | Database |

```
GitHub → GitHub Actions CI/CD → Docker Hub → Azure Container Apps
                                              ├── Frontend
                                              ├── Backend
                                              └── AI Service  →  Azure Database for MySQL
```

> **⚠️ Points to watch:**
> - Replace hardcoded `localhost` URLs in Angular with `environment.ts` / `environment.prod.ts` (+ `fileReplacements` in `angular.json`).
> - Nginx must call the backend's public URL, not a Docker Compose hostname (`proxy_pass` is invalid on Azure otherwise).
> - Set `SPRING_DATASOURCE_URL`, `AI_SERVICE_URL`, and `FRONTEND_URL` as environment variables on each Container App.

---

## 🔒 Security

- Secrets are externalized through environment variables.
- Never commit `.env` or an `application.properties` with real values; keep them in `.gitignore`.
- Protected endpoints require a valid JWT.
- CV and matching endpoints verify resource ownership.
- The AI service uses a restricted CORS configuration.

---

## ⚠️ Challenges and future work

**Challenges faced:** Docker build timeouts on Python dependencies, large AI image size, hardcoded `localhost` URLs in the cloud move, health checks blocked by Spring Security, infinite JSON recursion from bidirectional JPA relations, multi-service deployment on Azure.

**Possible enhancements:** smaller AI Docker image, monitoring and logging on Azure, automated Docker Hub → Azure deployment, better AI interview feedback, hardened production security.

---

## 👤 Author

**Safa Hamdi**, Computer Engineering student at ESPRIT.
GitHub: [safa-hmd](https://github.com/safa-hmd)

---

## 📄 License

© 2026 HireVision AI. Academic project, all rights reserved.
