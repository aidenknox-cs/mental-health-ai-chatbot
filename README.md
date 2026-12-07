# Mental Health Support AI Chatbot (In Testing)

A private, locally hosted conversational AI assistant built in Python using **Ollama** and Google's **Gemma 3 (4B)** model. Started in October 2026, this project offers supportive mental health check-ins and general wellness guidance while keeping all user conversations completely offline.

## Key Features
* **100% Local & Private:** Runs entirely on the user's machine via Ollama (`gemma3:4b`) so sensitive conversations are never sent to external cloud servers.
* **Anti-Suicide & Crisis Guardrails:** Built-in safety rules detect crisis or self-harm language and direct users to real-world emergency resources rather than attempting clinical intervention.
* **Clear Non-Clinical Boundaries:** Explicitly designed as an informational support tool that does not replace licensed therapists, counselors, or mental health professionals.
* **Structured Data Handling:** Uses Python's `json` library to manage message formatting and structured response handling.

## Tech Stack
* **Language:** Python 3
* **Local LLM Engine:** Ollama (`gemma3:4b`)
* **Libraries:** `ollama`, `json` (built-in)
* **Development Environment:** Python IDLE

## Current Status & What I'm Working On
* **Status:** Active Testing / Work in Progress (Started October 2026)
* **Current Focus:** Testing and refining how the model responds to nuanced and sensitive user prompts to improve empathy, safety boundaries, and response consistency.

## How to Run Locally
1. Install [Ollama](https://ollama.com) on your computer.
2. Open your terminal/command prompt and download the Gemma 3 (4B) model:
   ```bash
   ollama pull gemma3:4b
   ```
3. Install the official Ollama Python library:
   ```bash
   pip install ollama
   ```
4. Download `mental_healthAI.py` from this repository and run it in Python IDLE or your terminal:
   ```bash
   python mental_healthAI.py
   ```

## Disclaimer
*This project is currently in active testing for educational and portfolio purposes. It is not a medical device and does not replace licensed mental health professionals or emergency services. If you or someone you know is in crisis, call or text **988** (Suicide & Crisis Lifeline in the US).*

