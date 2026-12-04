# AI Text Cleanup & Structuring Workflow

A small Python + LLM application that converts unstructured emails, chat messages, and notes into structured information.

## What it does

- Cleans grammar and formatting while preserving meaning
- Creates a short summary
- Classifies text (Task, Bug, Meeting, Request, Update, Other)
- Estimates priority (Low, Medium, High)
- Extracts explicitly mentioned people, dates, and times
- Identifies action items and key points
- Validates the returned JSON structure
- Exports results as JSON and CSV

## Tech stack

Python, Streamlit, Google Gemini API, JSON, Pandas, python-dotenv.

## Run locally

1. Install Python 3.10 or newer.
2. Open Terminal in this project folder.
3. Create and activate a virtual environment:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

4. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

5. Create your environment file:

   ```bash
   cp .env.example .env
   ```

6. Open `.env` and replace `your_api_key_here` with your Gemini API key.
   Keep `.env` private. Never upload it to GitHub.

7. Start the app:

   ```bash
   streamlit run app.py
   ```

## Example input

> hi team, the client says the dashboard is loading very slowly since monday.
> Need someone from backend to check the API today. Priya will share the error logs
> by 4 pm. This is urgent because the demo is tomorrow. Also update the client once fixed.

## Expected workflow output

The model should identify a Bug/High priority, summarize the slow dashboard issue,
extract Priya and the mentioned times, and produce action items. Exact results may vary
because LLM output is probabilistic.

## Project architecture

```text
User text
   |
   v
Streamlit interface
   |
   v
Prompt + Gemini API
   |
   v
JSON parsing and validation
   |
   +------> Results on screen
   |
   +------> JSON / CSV export
```

## Important limitations

- Requires an internet connection and a valid Gemini API key.
- The model may misread or omit details; review output before relying on it.
- Do not paste passwords, private customer data, or confidential company information.
- This is a learning portfolio project, not a production system.
