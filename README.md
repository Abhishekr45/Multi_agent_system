# ResearchMind

ResearchMind is a Streamlit multi-agent research application. Enter a topic and four specialized components work together to search for current information, scrape a relevant source, write a structured report, and critique the result.

## Features

- Search agent for recent web information
- Reader agent for extracting content from a selected URL
- Writer chain for producing an introduction, findings, conclusion, and sources
- Critic chain for scoring the report and identifying improvements
- Expandable raw outputs and Markdown report download
- Responsive dark interface with readable white generated text

## Tech stack

Python, Streamlit, LangChain, Mistral AI, Tavily Search, Requests, BeautifulSoup, and python-dotenv.

## Setup

Create and activate a virtual environment in Windows PowerShell:

```powershell
python -m venv .venv
& .venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
pip install -r requirements.txt
```

Add the credentials used by the integrations to a `.env` file. At minimum, configure the Mistral and Tavily API keys expected by your environment.

## Run

```powershell
python -m streamlit run app.py
```

Open the local URL printed by Streamlit, usually `http://localhost:8501`.

## Project structure

| File               | Purpose                                        |
| ------------------ | ---------------------------------------------- |
| `app.py`           | Streamlit interface and pipeline orchestration |
| `agents.py`        | Search, reader, writer, and critic components  |
| `tools.py`         | Web search and URL scraping tools              |
| `pipline.py`       | Additional pipeline wiring                     |
| `requirements.txt` | Python dependencies                            |

### Live

https://multiagentsystem-jubmluskk8h9ppf8jyiwri.streamlit.app/
