# ResearchMind — Multi-Agent AI System

ResearchMind is a Streamlit app that coordinates multiple specialized AI agents (search, reader/scraper, writer, critic) to produce a research report on a given topic.

## Quickstart

1. Create and activate a Python virtual environment (Windows PowerShell):

```powershell
python -m venv .venv
& .venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Run the app:

```powershell
streamlit run app.py
```

4. Open the URL printed by Streamlit (usually http://localhost:8501).

## Project structure

- `app.py` — Streamlit UI and pipeline orchestration
- `agents.py` — agent builders and integrations
- `tools.py` — helper utilities
- `pipline.py` — pipeline wiring (if present)
- `requirements.txt` — Python dependencies

## Notes

- Ensure your OpenAI/LLM API keys or other secrets are available in environment variables before running agents.
- Customize styles in `app.py` under the CSS block if you want different colors or fonts.

## License

Add a license file as needed.
