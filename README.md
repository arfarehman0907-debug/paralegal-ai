# Adaalat AI

Adaalat AI is a research prototype for multilingual access to legal information in Pakistan. The web app combines document retrieval, a chat interface, document uploads, and optional speech transcription and text-to-speech components.

This repository contains application source only. Legal corpora, uploaded files, caches, logs, virtual environments, and personal case material are excluded.

## Current scope

- Retrieval-augmented legal question answering over a local document corpus.
- English, Urdu, and Roman Urdu interface and response handling.
- PDF and DOCX upload and extraction.
- Optional local Whisper transcription service under `whisper_api/`.
- Optional Groq, OpenAI, and ElevenLabs integrations configured through environment variables.

This is an experimental capstone/research project, not a production legal service. It can produce incomplete or inaccurate answers. Do not rely on it as legal advice or representation; verify citations against current primary sources and consult a qualified advocate. Do not place confidential client or case documents in a publicly shared corpus.

## Requirements

- Python 3.11 recommended for the main server.
- A Groq API key for generated answers.
- Optional: an OpenAI API key for features that use the OpenAI API.
- Optional: FFmpeg and the packages in `whisper_api/requirements.txt` to run local Whisper transcription.

## Run locally

1. Create and activate a virtual environment.
2. Install the main dependencies:

   ```powershell
   python -m pip install -r requirements.txt
   ```

3. Set the required API key in your shell (PowerShell example):

   ```powershell
   $env:GROQ_API_KEY = "your-key"
   ```

   `OPENAI_API_KEY` and `ELEVEN_API_KEY` are optional and should be set in the environment only when those integrations are enabled. Never commit real credentials.

4. Add law documents you are authorized to use to the local `data/` directory. See [`data/README.md`](data/README.md). The repository intentionally does not ship a legal corpus.
5. Start the app:

   ```powershell
   python server.py
   ```

   Open the local address printed by the server.

The optional Whisper service has separate setup notes in [`whisper_api/README.md`](whisper_api/README.md).

## Configuration

The server reads API credentials from environment variables. The `.gitignore` excludes local credentials, user uploads, generated caches, logs, and Python environments.

## Data and privacy

Keep private or personally identifying case files out of this repository. The local app may process uploaded documents and create local user data; review and secure those paths before using it with real users or deploying it.

## License

No license is currently provided. Unless a license is added by the project owner, reuse and redistribution are not granted.

