# LCEL Translator Demo

A minimal example demonstrating LangChain Expression Language (LCEL) with a FastAPI backend (served via LangServe) and a Streamlit client. It translates input text into a target language using a Groq-hosted model.

## Requirements
- Python 3.10+
- A Groq API key (`GROQ_API_KEY`)

## Setup
1. Clone the repo and create a virtual environment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Copy the env example and add your key:
   ```bash
   cp .env.example .env
   # then edit .env to set GROQ_API_KEY
   ```

## Run the backend (FastAPI + LangServe)
```bash
uvicorn serve:app --host 127.0.0.1 --port 8000 --reload
```
This exposes the chain at `http://127.0.0.1:8000/chain`.

## Run the client (Streamlit UI)
```bash
streamlit run client.py
```
Type text to translate and submit. The client calls the backend endpoint.

## Environment Variables
- `GROQ_API_KEY`: Your Groq API key (required)

## Files
- `serve.py`: Defines LCEL chain and serves via FastAPI/LangServe.
- `client.py`: Streamlit UI calling the `/chain/invoke` endpoint.
- `simplellmLCEL.ipynb`: Notebook with step-by-step exploration.

## Notes
- Default model is `Gemma2-9b-It` via `langchain-groq`.
- For production, consider error handling, input validation, and auth.
