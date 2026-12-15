# Amirmahdi Alipour

## Summary

I'm a Python Backend Engineer focused on Django REST APIs, PostgreSQL, and background processing with Celery and Redis. I've built document workflows that integrate OCR and AI, grading services that validate model output against instructor-defined rubrics, and order APIs that prevent overselling under concurrent requests. I also co-built Backend, In Motion, a visual guide to backend engineering and system design.

## Socials

[![Portfolio](https://img.shields.io/badge/Portfolio-0A66C2?style=for-the-badge)](https://amirpvry.github.io/)
[![Résumé](https://img.shields.io/badge/Résumé-444444?style=for-the-badge)](https://amirpvry.github.io/resume.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amir-python/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/amirpvry)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:amirmahdi.alipooor@gmail.com)

## Experience

- **Hami System** · Backend Engineer · Jun 2026 – Present · On-site
- **Techno Sharif** · Senior Backend Engineer · Jan 2024 – Present · Remote
- **Freelance & Independent Projects** · Python / Django Developer · Jan 2023 – Present
- **Salamatsazan** · Production Data · Jan 2022 – Jan 2024 · On-site

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Django REST Framework](https://img.shields.io/badge/Django%20REST%20Framework-A30000?style=for-the-badge)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitLab CI/CD](https://img.shields.io/badge/GitLab%20CI%2FCD-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-40801E?style=for-the-badge&logo=openapiinitiative&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-087EA4?style=for-the-badge&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

## Projects

- **Backend, In Motion** — Co-built an interactive system design guide with 54 backend lessons across 10 chapters. Animated diagrams let readers trace requests, simulate failures, and compare monolith and microservices trade-offs. [Live guide](https://backend-in-motion.vercel.app/) · [Source code](https://github.com/amirpvry/backend-in-motion)
- **AI-Assisted Grading Workflow** — Built asynchronous submission intake, rubric-based evaluation with LangGraph, and result callbacks. The backend validates criterion scores, recalculates totals, and lets the team retry failed jobs without rerunning the whole batch. [Workflow walkthrough](https://www.linkedin.com/feed/update/urn:li:activity:7538148021193297920/)
- **AI Grading Backend Demo** — Built a separate Django/DRF demo that analyzes Python submissions without executing them. It uses idempotency, a PostgreSQL transactional outbox, and Celery worker recovery. Verified with 31 PostgreSQL-backed tests. [Code and documentation](https://github.com/amirpvry/ai-grading-portfolio)
- **Document Processing Backend** — Built APIs for document management and background OCR and AI processing, using Django REST Framework, PostgreSQL, Celery, Redis, and S3-compatible storage.
- **Order Management** — Implemented inventory reservation with PostgreSQL row locks, saved item prices at purchase time, and dispatched retryable webhooks only after orders committed.

## Technical Writing

- **Is the monolith still alive?** — When independent services are worth the operational cost, and when a monolith is the simpler choice. [LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7536334488461676544/)

## Education

- **Iran University of Science and Technology (IUST)** · B.Sc. in Mechanical Engineering

## Top Languages

![Amirmahdi's top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=amirpvry&theme=buefy&layout=compact)
