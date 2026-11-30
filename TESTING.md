# Local Verification Notes

Verified locally with an untracked `.env` (ignored by `.gitignore`):

1. Started server:
   - `uvicorn web:app --reload`
   - Server running at `http://127.0.0.1:8000` (`Application startup complete.`)
2. Tested chat UI at `http://127.0.0.1:8000`:
   - Question: `Tell me about the AI program`
   - Result: Returned **Agentic AI (AI)** overview (`6 weeks`, unconfirmed fee and timings, referred to staff).
3. Tested consent-based inquiry form at `http://127.0.0.1:8000`:
   - Submitted inquiry with consent checkbox checked for program `AI`
   - Result: `Staff follow-up requested, no admission promised`
