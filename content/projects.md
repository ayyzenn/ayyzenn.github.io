---
title: "Projects"
url: "/projects/"
summary: "Things I have built, with links to the write-ups."
description: "Things I have built and run on my own machines. If there is a write-up, the title links to it."
ShowToc: false
ShowReadingTime: false
ShowBreadCrumbs: false
hideMeta: true
---

## AI & Machine Learning

**[UASE-v2: real-time anomaly detection for Kubernetes and cloud telemetry](https://github.com/ayyzenn/uase)** · Paper, 2026 (under review)\
A leakage-free evaluation of 14 detectors on Yahoo S5, Microsoft Cloud Monitoring and a synthetic Kubernetes dataset, plus a rank-fusion ensemble chosen on development data only. Submitted to *Expert Systems with Applications*.

**Real-time anomaly detection in a Kubernetes cluster** · Final Year Project, 2023–2024\
Detects problems in live cluster metrics. I used statistical sliding-window methods and models like ARIMA, LSTM, SVM, One-Class SVM, KNN, and XGBoost, plus a three-way decision step for cases that are not clearly normal or abnormal.

**Time-series anomaly detection**\
Experiments on benchmarks like Yahoo S5 (A1 and A4): supervised and unsupervised setups, scaling, and evaluation.

**[Agentic RAG]({{< relref "posts/agentic_rag.md" >}})** · 2025\
A router agent and a generator agent over ChromaDB, with HyDE and query decomposition for harder questions.

**[RAG Text-to-SQL]({{< relref "posts/rag-text-to-sql-post.md" >}})** · 2025\
Ask a database questions in plain English. Ollama writes the SQL, it runs, and I get a readable answer back.

**[Local RAG knowledge base]({{< relref "posts/local-rag-system.md" >}})** · 2025\
Fully offline retrieval with Ollama, ChromaDB, and sentence-transformers.

**[YouTube summarizer]({{< relref "posts/agent.md" >}})** · 2025\
LangGraph and Gemini: fetch a transcript, summarize it, then ask questions about it.

## DevOps & Infrastructure

**Cloud-native monitoring and load testing**\
Sock Shop on Minikube, Prometheus and Grafana for monitoring, and Locust for load tests.

**[Jenkins + Docker pipeline]({{< relref "posts/docker-pipeline-from-github.md" >}})** · 2026\
Push to GitHub, Jenkins builds the Docker image and runs the container.

**[Ansible for Docker and Kubernetes nodes]({{< relref "posts/ansible_adv.md" >}})** · 2026\
Playbooks that prepare fresh Ubuntu servers to join a Kubernetes cluster.

**[Terraform on AWS]({{< relref "posts/terraform.md" >}})** · 2025\
Infrastructure as code, so I stop clicking around in the console.

## Backend

**[REST API with web scraping]({{< relref "posts/restful-api-web-scraping-pipelines.md" >}})** · 2026\
FastAPI and Flask on top of scrapers (BeautifulSoup, Selenium), with PostgreSQL and MongoDB for storage.

**[This site]({{< relref "posts/hugo.md" >}})**\
Hugo with PaperMod, built and deployed by GitHub Actions.
