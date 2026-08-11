# mundoaescala-writer

Minimal [Google ADK](https://adk.dev/) agent scaffold for drafting blog posts for **Mundo A Escala** (modelismo, miniaturas y escalas).

Writing logic and tools are placeholders — extend `blog_writer/agent.py` as you grow the workflow.

## Setup

Requires Python 3.10+.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Copy the env template into the agent package and set a [Gemini API key](https://aistudio.google.com/app/apikey):

```bash
cp blog_writer/.env.example blog_writer/.env
# edit blog_writer/.env and set GOOGLE_API_KEY
```

## Run

From the repo root (with the venv activated):

```bash
adk run blog_writer
```

Or open the ADK web UI (development only):

```bash
adk web
```

Then open http://localhost:8000 and select `blog_writer`.
