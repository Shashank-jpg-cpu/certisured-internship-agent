# Certisured Internship AI Support Agent
A Python and LangGraph-backed ReAct-style student support prototype.

## Run locally
Install Python 3.11+, Git and VS Code. Create a virtual environment, then install requirements:
```bash
pip install -r requirements.txt
python db.py
python -m pytest -q
uvicorn web:app --reload
```

Open http://127.0.0.1:8000. Copy .env.example to .env, add a GROQ_API_KEY and set a supported GROQ_MODEL.

## Staging
Host the Python app, install requirements, set the start command to:
```bash
uvicorn web:app --host 0.0.0.0 --port $PORT
```
Set the API key as a server-side secret.

## Production gate
This is not ready for real student data. Replace synthetic information with verified policies. Add a managed database, consent records, privacy notice, staff authentication, rate limits, durable checkpointer, monitoring, and backups. Only then configure internships.certisured.com. No automated offer-letter issuance.
