# Arabic question generator

Paste an Arabic text or upload a PDF, and get questions about it with their answers. The interface, the prompts and the questions are all in Arabic. Built with Flask and Google Gemini.

> This is a proof of concept (POC) only, not a production system.

**Sample output:** [a 10-question quiz](docs/Arabic%20Quiz.pdf) generated from a short Arabic story.

## What it generates

- **Multiple-choice questions**, each with three options and one correct answer
- **Comprehension questions**, each with an expected answer

By default the model picks how many questions fit the text. Through the API you can set the number of each type.

## How it works

1. **Read the input.** Text is used as it is. For a PDF, Gemini extracts the text, so scanned Arabic pages can work too.
2. **Build the prompt.** An Arabic prompt asks for full coverage of the text, believable wrong options and no repeated questions.
3. **Generate.** The request includes a JSON schema, so the answer comes back as structured data that the page can show directly.

## Run it

You need Python 3.9 or later and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/AliiAssi/arabic-ai-question-generator.git
cd arabic-ai-question-generator
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp app/.env.example app/.env   # then add your key
python run.py
```

Then open http://localhost:5000.

The default model in `.env.example` is an experimental one from 2025. If it is no longer available, set `GENAI_MODEL` to a current Gemini model.

## API

| Endpoint | Method | What it does |
|---|---|---|
| `/generate` | POST | Multiple-choice questions from text or a PDF |
| `/advanced-generate` | POST | The same, with a set number of each question type |
| `/health` | GET | Service status |
| `/stats` | GET | Usage numbers |
| `/admin/dashboard` | GET | Live usage dashboard |

The dashboard has no login, so add one before you put the app online.

## Where things are

| Path | What it is |
|---|---|
| `app/prompts/arabic` | Arabic prompts |
| `app/services` | Question generation, PDF reading and usage tracking |
| `app/config` | Settings and JSON schemas |
| `docs/benchmarking.pdf` | My comparison of language models for Arabic learning, from published benchmarks |

## License

[MIT](LICENSE)
