# UniRasaBot: Usage, testing, troubleshooting and recovery

Ask a simple campus FAQ, then an unknown question and verify fallback rather than claiming every answer is correct. After a compatible backend is installed, from root run rasa data validate, rasa test and optionally rasa train (save the original model first). For a local REST smoke check in PowerShell:
```powershell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:7860/webhooks/rest/webhook -ContentType application/json -Body '{"sender":"test-user","message":"hello"}'
```
Expect a JSON array of bot responses if the channel is configured. Existing results/ reports are historical, not proof of present model accuracy.
| Issue | Action |
|---|---|
| rasa not found | Backend requirements incomplete; install confirmed Rasa versions separately |
| Model incompatible | Restore original version or retrain after validating data |
| Frontend requests fail | Verify local/remote URL, service health and REST channel |
| Action errors | Check custom action service and endpoint |
| Large clone | Model archive and cache are tracked; ensure enough disk |

Hugging Face Spaces Docker deployment needs a repaired dependency manifest and a protected, narrowly scoped endpoint; avoid exposing wildcard CORS or public unauthenticated API for production. Backup model archive, YAML training data and exact environment pip freeze; preserve any local config separately, never include tokens. Avoid committing training caches or private chat histories.

---
Source reviewed: `015a8fb1ab54` on `main`. Instructions checked against tracked files; installations, live services and tests were not executed for this documentation change.
