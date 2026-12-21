# UniRasaBot: Project overview and architecture

UniRasaBot is an English TAR UMT FAQ chatbot built to learn conversational AI and deployment. A Streamlit UI sends user messages to a Rasa REST endpoint. Rasa classifies intents, uses rules/stories to select a response or action, and returns messages. The repository includes a pretrained model snapshot, FAQ content and test results.

| File | Function |
|---|---|
| config.yml | Tokenizer, regex/lexical/count-vector features, DIETClassifier, ResponseSelector, fallback, Memoization/Rule/TED policies |
| domain.yml | Intents, entities, responses and actions |
| data/nlu.yml | Labeled utterances |
| data/rules.yml, data/stories.yml | Conversation behavior |
| actions/actions.py | Custom course-info action using rasa_sdk |
| actions/app.py | Streamlit frontend with REST requests |
| models/ | Trained Rasa archive |
| tests/test_stories.yml | Story tests |
| results/ | Existing evaluation artifacts (not new test results) |
| Dockerfile, rasa-backend/ | Deployment copy |
| tarumt_updated.jsonl, TARC_FAQ_JSON.txt | FAQ-related reference data |

The Rasa YAML schema version is 3.1; this is not an exact Python package version. Python 3.10 is specified in Docker. The checked-in requirements file pins only requests 2.33.1 and streamlit 1.57.0; it does not install Rasa. No verified exact backend Rasa version or complete backend lock is present in the inspected files. The separate Docker context has no requirements.txt, and the root Dockerfile runs rasa despite its incomplete dependency list.

---
Source reviewed: `015a8fb1ab54` on `main`. Instructions checked against tracked files; installations, live services and tests were not executed for this documentation change.
