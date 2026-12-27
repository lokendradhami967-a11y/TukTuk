# TukTuk — AI Chatbot

> An AI-powered conversational web app for learning, exploring ideas, and getting helpful answers through natural chat.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Features

- Interactive chat UI with message bubbles and safe `textContent` rendering
- `/chat` endpoint backed by OpenAI's `responses.create` API (`gpt-4.1-mini`)
- Input validation, friendly error handling, and server-side API key via `OPENAI_API_KEY`
- Blueprint-based Flask structure with auth & chat routes

## Run Locally

```bash
git clone https://github.com/lokendradhami967-a11y/TukTuk.git
cd TukTuk/tuk_tuk
python -m venv venv
# activate the venv, then:
pip install flask openai
set OPENAI_API_KEY=your-key-here      # macOS/Linux: export OPENAI_API_KEY=...
python main.py
```

> Never commit your API key. `OPENAI_API_KEY` is read from the environment at runtime.

## Structure

```text
tuk_tuk/
├── main.py                    # Flask app entry
└── website/
    ├── __init__.py            # App factory & blueprints
    ├── views.py               # Chat endpoint
    ├── auth.py                # Signup / login routes
    ├── static/                # chat.js, style.css
    └── templates/             # base, chat, login, sign_up, about
```
