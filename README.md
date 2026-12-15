# 🛡️ Social Engineering Detection — NLP

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=for-the-badge) ![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask)

A team project originally developed for IBM AI Fundamentals, exploring natural language processing and machine learning to identify potentially manipulative written messages.

## 🎯 Objective

Support security-awareness workflows by flagging suspicious text for human review. The project uses simulated social-engineering examples and Enron email excerpts as described in the original documentation.

## 🏗️ Architecture

```mermaid
flowchart LR
    A[Text datasets] --> B[spaCy preprocessing]
    B --> C[Model experimentation and Watson AutoAI]
    C --> D[Watson prediction service]
    E[Flask UI] --> D
    E --> F[(MongoDB)]
```

## 📂 Repository structure

- `dataset/` — raw and processed text datasets.
- `processing/pre_processing/` — NLP preprocessing notebook.
- `processing/processing_with_watson_autoai/` — model experimentation notebook.
- `web-server/` — Flask UI, prediction service and database integration.
- `testing/` — API testing script.
- `config.py` — environment-based configuration.

## ⚙️ Local development

The original project uses Python 3.11+, Flask, requests, python-dotenv, pymongo, pandas, spaCy, scikit-learn and IBM Watson AutoAI. Review notebook dependencies and `config.py` before configuring the external services. Keep credentials in local environment variables, never in Git.

The Flask entry point is `web-server/app.py`. Live prediction and storage require configured Watson and MongoDB services. A fully reproducible local setup and offline prediction path are roadmap items.

## 🧪 Evaluation and limitations

No unverified accuracy or production-readiness claims are made. Review the source data, class balance, duplicate leakage, false positives and false negatives before using any model. This educational tool cannot establish whether a message is malicious, and should not be used as the sole basis for security decisions.

## 🛣️ Roadmap

- [ ] Review dataset provenance, licensing and privacy before further distribution.
- [ ] Document repeatable preprocessing and held-out evaluation.
- [ ] Add an offline baseline and test fixtures using synthetic messages.
- [ ] Version dependencies and model artifacts; explore MLflow.

## Team

| [<img src="https://avatars.githubusercontent.com/u/117481975" width="115"><br><sub>Bruno Santos Portugal</sub>](https://github.com/bportugal01) | [<img src="https://avatars.githubusercontent.com/u/108619704" width="115"><br><sub>Júlia da Silva Dias Gonçalves</sub>](https://github.com/Juliasdg) | [<img src="https://avatars.githubusercontent.com/u/99426563" width="115"><br><sub>Júlio da Silva Neves</sub>](https://github.com/juliodsn) | [<img src="https://avatars.githubusercontent.com/u/99426578" width="115"><br><sub>Maria Eduarda Silva Werlang</sub>](https://github.com/MariaWerlang) | [<img src="https://avatars.githubusercontent.com/u/99426651" width="115"><br><sub>Mariane Batista de Souza</sub>](https://github.com/MarianeBS) |
| :---: | :---: | :---: | :---: | :---: |


---

