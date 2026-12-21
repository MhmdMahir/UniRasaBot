# UniRasaBot: Windows installation and configuration

## Get the repository

Open PowerShell in a parent folder of your choice. If the repository is private, use an authorized GitHub sign-in. For an existing clone, open that folder instead.

```powershell
git clone https://github.com/MhmdMahir/UniRasaBot.git
cd UniRasaBot
git switch main
```

Install Git and [Python 3.10](https://www.python.org/downloads/). The simplest path is the existing Streamlit frontend, which uses its configured remote REST URL. If that endpoint is down, a compatible local backend must be configured before chat works.

From root:
```powershell
py -3.10 --version
py -3.10 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run actions/app.py
```
Open the Local URL printed by Streamlit. Expect a TARUMT FAQ input. A working remote service is needed for replies; do not send sensitive personal data.

## Local backend (dependency gap)
Use a separate Python 3.10 environment for Rasa and rasa-sdk. Ask the maintainer for the original versions compatible with models/20260523-223903-chilly-knot.tar.gz; do not guess a version or combine conflicting frontend and backend packages. Once installed, from the repo root:
```powershell
rasa --version
rasa data validate
rasa shell --model models/20260523-223903-chilly-knot.tar.gz
```
For a REST service, enable the REST channel in credentials.yml, set a local action_endpoint in endpoints.yml if custom actions are needed, start rasa run actions in another terminal, then start:
```powershell
rasa run --enable-api --model models/20260523-223903-chilly-knot.tar.gz --port 7860
```
Point the URL in a local copy of actions/app.py to http://127.0.0.1:7860/webhooks/rest/webhook. Neither a working Rasa dependency installation nor the hosted API is verified here. Docker build needs a complete backend manifest before it can be relied on.

---
Source reviewed: `015a8fb1ab54` on `main`. Instructions checked against tracked files; installations, live services and tests were not executed for this documentation change.
