![Python](https://img.shields.io/badge/Python-3.10-blue)
![Rasa](https://img.shields.io/badge/Rasa-OpenSource-purple)
![Streamlit](https://img.shields.io/badge/Frontend-Streamlit-red)
![Docker](https://img.shields.io/badge/Deployment-Docker-blue)

# Rasa AI Chatbot

An AI-powered conversational chatbot built with **Rasa Open Source**, deployed on **Hugging Face Spaces**, and integrated with a **Streamlit frontend**.

---

# Tech Stack

* **Rasa Open Source**
* **Python 3.10**
* **Hugging Face Spaces**
* **Docker**
* **Streamlit**
* **REST API**

---

# Project Structure

```bash
.
├── actions/
├── data/
├── models/
├── config.yml
├── domain.yml
├── credentials.yml
├── endpoints.yml
├── Dockerfile
├── requirements.txt
└── README.md
```
---

# Deployment

This project is deployed using:

* Hugging Face Spaces
* Docker containerization
* Public REST API access

---

# Streamlit Frontend

The chatbot frontend is built using Streamlit and communicates with the Rasa backend through REST API requests.

# Author

**Mohamed Mahir**

# Project note 

This chatbot project was built to help me personally understand the fundamentals of chatbot development, deployment, and AI conversation workflows.

The project is still evolving and requires further tuning, optimization, security improvements, and backend enhancements before being considered production-ready.

I would not encourage developers to directly reuse the repository as-is. However, if you plan to upgrade, experiment, or contribute improvements, feel free to explore the project and share feedback or issues.

## Beginner documentation

- [Project overview and architecture](docs/01-project-overview.md)
- [Windows installation and configuration](docs/02-installation-guide.md)
- [Usage, testing, troubleshooting and recovery](docs/03-usage-testing-recovery.md)
