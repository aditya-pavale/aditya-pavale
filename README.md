# Aditya Pavale

**Final-year B.Tech Computer Science student** at Amrita School of Computing, Bengaluru (graduating 2027).
I build backend and data systems end to end: from ingestion and storage to APIs, deployment and monitoring.
I measure what I build and write down the limits honestly.

**Open to:** internships and graduate roles in backend engineering, data engineering, machine learning and security.

[LinkedIn](https://www.linkedin.com/in/aditya-pavale-110456373/) · aspavale28@gmail.com

---

## Featured projects

### [RupeeRadar](https://github.com/aditya-pavale/rupeeradar): UPI fraud detection platform with an analyst copilot
`Python` `FastAPI` `XGBoost` `Kafka` `PySpark` `PostgreSQL` `Redis` `Kubernetes` `Terraform` `React`

- Scoring API with JWT auth, roles and login lockout. Uses PostgreSQL, a Redis cache, Kafka alerts and MLflow tracking. PySpark ingests 2.1M rows in 21 s.
- An analyst copilot investigates flagged transactions with tools and fraud playbooks. A rule-based policy engine sets the verdict, and an analyst makes the final call.
- Runs on Docker Compose and Kubernetes (kind, with autoscaling), with Prometheus and Grafana monitoring. GitHub Actions gates builds with Trivy image scans. Terraform for AWS is written and validated but not applied.
- Includes a STRIDE threat model and a penetration test (OWASP ZAP and manual testing; 3 findings fixed). Load test: 141 req/s at p95 210 ms with 0 errors. Data is synthetic.

### [eventflow](https://github.com/aditya-pavale/eventflow): real-time streaming pipeline on live Wikipedia edits
`Go` `Kafka` `Spark Structured Streaming` `PostgreSQL` `FastAPI` `Redis` `Airflow` `dbt` `Grafana`

- Pipeline: Wikimedia live stream → Go ingestor → Kafka → Spark 1-minute windows → PostgreSQL → cached query API.
- Ingests about 20,000 events/s. The API holds p95 3.1 ms at 2,000 req/s, and 14 ms with the full stack running on the same machine.
- Crash test: killing Spark mid-batch and restarting gives output identical to a clean run (0 differing rows), thanks to idempotent upserts.
- Hourly dbt marts run on Airflow. It is also deployable to Kubernetes (kind).

### [Satellite Telemetry Anomaly Detection](https://github.com/aditya-pavale/Satellite-Telemetry-Anomaly-Detection) (final-year project)
`PyTorch` `XGBoost` `scikit-learn` `Pandas`

- Compares five detectors (BiLSTM, XGBoost and autoencoder hybrids) on 2.1M rows of real ESA spacecraft telemetry, where anomalies are 0.39% of the data.
- Time-ordered evaluation with PR-AUC exposed three channels that leaked the label. The report states plainly that no model beats a one-line rule on the final test year.

### [Zero-Knowledge Password Vault](https://github.com/aditya-pavale/Zero-Knowledge-Password-Management-System-with-Symmetric-Encryption-RSA-Sharing-and-Signatures)
`Django` `JavaScript` `WebCrypto` `PostgreSQL` `Docker`

- All encryption happens in the browser: AES-256-GCM, Argon2id key derivation, RSA-OAEP sharing and RSA-PSS signatures. The server never sees plaintext.
- CI runs automated tests plus Bandit, Semgrep and OWASP ZAP scans. Starts with one command: `./run.sh --demo`.

### [Issue Localization with Code-Graph Retrieval](https://github.com/aditya-pavale/issue-localization-code-graph-retrieval)
`Python` `BM25` `Graph retrieval` `Embeddings`

- Ranks a repository's files for a GitHub issue, scored against the files the real fix changed (124 tasks from fastapi, rich, requests and httpx).
- Adding call-graph and embedding signals raises Hit@10 from 0.67 to 0.75 over BM25, a significant gain under a paired bootstrap.

---

## Experience

**Systems & HPC Intern, NARL (Dept. of Space, Govt. of India)**, Dec 2025 – Jan 2026
Ran GPU jobs on the lab's SLURM cluster for a fluid-dynamics project, and fixed the CUDA and driver version mismatches that stopped jobs from starting.

---

## More projects

| Project | Description | Stack |
|---|---|---|
| [MentorBridge](https://github.com/aditya-pavale/software_project) | Department mentorship and counselling portal with student, mentor and admin roles | PHP, MySQL |
| [Network Protocol Analysis](https://github.com/aditya-pavale/network-protocol-analysis-cn) | TCP vs UDP and AIMD vs BBR under delay and packet loss | Sockets, log analysis |
| [Disaster Management](https://github.com/aditya-pavale/disaster-management-dl) | Disaster image classification with fine-tuned ResNet and DenseNet | PyTorch |
| [Interactive Question Answering](https://github.com/aditya-pavale/interactive-question-answering-nlp) | Compares DeBERTa, DistilBERT, T5 and FLAN-T5 for question answering | PyTorch, Transformers |
| [Viva Clarity Assessment](https://github.com/aditya-pavale/viva-clarity-assessment-nlp) | Rates how clearly students explain concepts in viva answers | Python, NLP |
| [Stock Market Prediction](https://github.com/aditya-pavale/stock-market-prediction-ml) | Predicts next-day stock price direction from historical data and technical indicators | Python, Jupyter |
| [Hostel Management System](https://github.com/aditya-pavale/hostel-management-system) | Room allocation, fees and student records with separate admin and student access | PHP, HTML, CSS |

---

## Skills

| Area | Tools |
|---|---|
| Languages | Python, Java, Go, C, JavaScript / TypeScript, SQL, PHP |
| Backend | FastAPI, Django, Flask, REST APIs, JWT, role-based access control |
| Data engineering | Kafka, Spark / PySpark, PostgreSQL, Redis, Airflow, dbt |
| Machine learning | PyTorch, TensorFlow, scikit-learn, XGBoost, Pandas, MLflow |
| DevOps & cloud | Docker, Kubernetes, Terraform, GitHub Actions, Prometheus, Grafana, Linux, SLURM |
| Security | Applied cryptography, threat modelling (STRIDE), OWASP ZAP, Bandit, Semgrep, Trivy |
