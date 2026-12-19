# Adaalat AI

Adaalat AI is a research prototype for multilingual access to legal information in Pakistan. The current code provides a web chat interface, local document retrieval, PDF/DOCX/TXT uploads, and optional speech integrations.

The proposal describes a broader roadmap. WhatsApp delivery, Sindhi voice support, legal document drafting, handwritten FIR OCR, case-law validation, court alerts, a lawyer workspace, and offline language-model answering are not implemented in this repository.

## Current capabilities

- Retrieval-augmented question answering over documents you place in the local `data/` directory.
- English, Urdu, and Roman Urdu interface and response handling.
- Local PDF, DOCX, and TXT upload and text extraction for question context.
- Optional Groq answer generation and OpenAI language processing.
- Optional local Whisper transcription service under `whisper_api/`.
- Optional ElevenLabs text-to-speech; without `LOCAL_ONLY=1`, the app may use gTTS as a fallback.

This is an experimental capstone/research project, not a production legal service. It can produce incomplete or inaccurate answers. Do not rely on it as legal advice or representation; verify citations against current primary sources and consult a qualified advocate.

## Requirements

- Python 3.11 or newer for the main server.
- A Groq API key for generated answers, unless running with `LOCAL_ONLY=1`.
- Optional OpenAI and ElevenLabs API keys for those integrations.
- Optional: FFmpeg and the packages in `whisper_api/requirements.txt` for local Whisper transcription.

## Run locally

1. Create and activate a virtual environment:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. Install the main dependencies:

   ```powershell
   python -m pip install -r requirements.txt
   ```

3. Set the Groq key for this PowerShell session:

   ```powershell
   $env:GROQ_API_KEY = "your-key"
   ```

   Optional credentials are `OPENAI_API_KEY`, `ELEVEN_API_KEY`, and `ELEVEN_VOICE_ID`. Set secrets in the environment; do not commit them.

4. Add law documents you are authorized to use to `data/`. See [`data/README.md`](data/README.md). The repository intentionally does not include a legal corpus.
5. Start the app:

   ```powershell
   python server.py
   ```

   Open `http://127.0.0.1:5510/` in your browser. The server binds to `127.0.0.1` by default. It has no authentication; do not expose it to a network or the public internet.

To run without Groq or OpenAI requests, set `$env:LOCAL_ONLY = "1"` before starting. In this mode, answers come only from matching local documents; if there is no match, the app explains that it could not find an answer. This disables server-side TTS too; the browser may use its built-in speech synthesis. Embedding retrieval is off by default. It can be enabled with `RAG_USE_EMBEDDINGS=1` after installing `requirements-embeddings.txt`; the first use may download a model.

## Optional Whisper service

See [`whisper_api/README.md`](whisper_api/README.md) for setup. The first model run may download Whisper weights. Once available locally, transcription runs on the machine. The service binds to loopback by default.

## Privacy and data handling

- The chat UI stores conversation history in browser `localStorage`.
- Uploaded files and demo signup records are stored in the local, Git-ignored `user_data/` directory. The app has no user authentication or access-control layer; keep it local and use synthetic data only.
- With provider integrations enabled, questions and relevant document excerpts can be sent to Groq or OpenAI for answers and language processing. TTS requests may send response text to ElevenLabs or gTTS. Do not submit confidential client or case records.
- `LOCAL_ONLY=1` disables Groq, OpenAI, server-side TTS, and embedding model loads. It does not make external browser services or operating-system speech engines private.
- Query text and document names are not written to application logs. Runtime uploads, user data, caches, and logs are excluded from Git.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `HOST` | `127.0.0.1` | Main server bind address. |
| `PORT` | `5510` | Main server port. |
| `GROQ_API_KEY` | unset | Enables Groq answer generation. |
| `GROQ_MODEL` | `openai/gpt-oss-20b` | Primary Groq model. |
| `GROQ_FALLBACK_MODEL` | `openai/gpt-oss-120b` | Fallback Groq model. |
| `OPENAI_API_KEY` | unset | Optional language-processing integration. |
| `ELEVEN_API_KEY` | unset | Optional ElevenLabs TTS key. |
| `LOCAL_ONLY` | `0` | Disable server-side external AI/TTS calls and embedding model loads. |
| `RAG_USE_EMBEDDINGS` | `0` | Enable optional multilingual embedding retrieval. |

The `.gitignore` excludes local credentials, user uploads, generated caches, logs, and Python environments. The repository does not include a license; reuse and redistribution are not granted unless the project owner adds one.

