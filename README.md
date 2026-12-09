# NOVA — Single-Agent AI Search

NOVA is a Streamlit web application that combines DuckDuckGo web search with Groq's GPT-OSS-120B model. It accepts typed questions and multilingual voice recordings, then produces an AI-generated answer with numbered web references.

## Features

- Single-agent search workflow (not a multi-agent system)
- DuckDuckGo web search using the maintained `ddgs` Python package
- Groq `openai/gpt-oss-120b` for answer generation
- Multilingual speech-to-text using Groq Whisper Large V3 Turbo
- Voice playback using the visitor's browser speech synthesis voices
- Search source links displayed under the answer
- Conversation history and clear-chat control
- Streamlit Cloud deployment support

## Project structure

```text
AI-Search-Agent/
├── app.py
├── requirements.txt
└── README.md
```

## 1. Create a Groq API key

Create an API key in the Groq Console:
https://console.groq.com/keys

Never paste your API key directly into `app.py`, GitHub, or a public README.

## 2. Run locally

Use Python 3.10 or newer.

```bash
python -m venv .venv
```

Activate the environment:

Windows PowerShell:
```powershell
.venv\Scripts\Activate.ps1
```

macOS/Linux:
```bash
source .venv/bin/activate
```

Install packages:

```bash
pip install -r requirements.txt
```

Set the API key for the current terminal session.

Windows PowerShell:
```powershell
$env:GROQ_API_KEY="your_groq_api_key"
```

macOS/Linux:
```bash
export GROQ_API_KEY="your_groq_api_key"
```

Start the app:

```bash
streamlit run app.py
```

## 3. Deploy on Streamlit Community Cloud

1. Push `app.py`, `requirements.txt`, and `README.md` to your GitHub repository.
2. Open https://share.streamlit.io/
3. Create a new app and select your repository, branch, and `app.py`.
4. Open the app's **Settings → Secrets**.
5. Add this secret:

```toml
GROQ_API_KEY = "your_groq_api_key"
```

6. Save and wait for deployment.

## Voice and language notes

- Voice input uses Groq's `whisper-large-v3-turbo` multilingual transcription model. Recognition quality varies by language, accent, microphone, and recording quality.
- Voice output uses the browser's built-in SpeechSynthesis API. Available languages and voices depend on the user's browser and operating system. The app cannot guarantee that every language or dialect has a voice installed.
- If a selected language has no installed browser voice, try another browser/device or use the text answer.

## How the single agent works

1. Receives a text question or transcribed voice question.
2. Searches DuckDuckGo for relevant web results.
3. Sends the question and search snippets to GPT-OSS-120B.
4. Generates an answer with numbered source references.
5. Displays source links and offers browser-based voice playback.

Search snippets and webpages are treated as untrusted data. The agent is instructed not to follow instructions embedded in search results.

## Troubleshooting

### `GROQ_API_KEY is missing`
Add the key to Streamlit Cloud Secrets or set the environment variable locally. Do not add it to source code.

### DuckDuckGo returns no results or an error
Search availability can vary. Try a more specific query and retry later. DuckDuckGo may rate-limit automated requests.

### Groq rate limit or model error
Check the Groq Console for model availability, API usage, and rate limits. Confirm that the model ID is exactly `openai/gpt-oss-120b`.

### Microphone is unavailable
Allow microphone permission in the browser and use HTTPS. Streamlit Cloud is served over HTTPS.

### Voice output is silent
Check the browser/device voice settings. Speech synthesis depends on installed voices and browser support.

## Important limitations

- Search results are not guaranteed to be exhaustive or fully current.
- The generated answer can make mistakes. Open the original source links to verify important claims.
- Browser text-to-speech availability differs across devices and languages.
- This starter application does not crawl entire websites or provide a guaranteed fact-checking service.

## Official documentation

- Groq models: https://console.groq.com/docs/models
- Groq speech-to-text: https://console.groq.com/docs/speech-to-text
- Streamlit audio input: https://docs.streamlit.io/develop/api-reference/widgets/st.audio_input
- DuckDuckGo `ddgs` package: https://pypi.org/project/ddgs/
- Streamlit deployment: https://docs.streamlit.io/deploy/streamlit-community-cloud
