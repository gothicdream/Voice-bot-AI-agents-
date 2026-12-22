Download the tesseract-ocr-w64-setup-5.4.0.20240606
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:081327,50:12365A,100:087E8B&amp;height=230&amp;section=header&amp;text=DREAMS%20AI&amp;fontSize=72&amp;fontColor=FFFFFF&amp;fontAlignY=37&amp;animation=fadeIn&amp;desc=VOICE%20BOT%20%2F%20INTELLIGENT%20AGENTS&amp;descSize=16&amp;descAlignY=62" width="100%" alt="DREAMS AI — Voice Bot and Intelligent Agents" />

# Voice Bot AI Agents

### Listen. Understand. Act.

**A voice-first AI assistant project that combines conversational intelligence, local language models, desktop automation, memory and live observability.**

[![Python](https://img.shields.io/badge/Python-081327?style=for-the-badge&logo=python&logoColor=FFD43B)](https://www.python.org/)
[![LiveKit](https://img.shields.io/badge/LiveKit-081327?style=for-the-badge&logoColor=FFFFFF)](https://livekit.io/)
[![Ollama](https://img.shields.io/badge/Ollama-081327?style=for-the-badge&logo=ollama&logoColor=FFFFFF)](https://ollama.com/)
[![Deepgram](https://img.shields.io/badge/Deepgram-081327?style=for-the-badge&logo=deepgram&logoColor=13E6A6)](https://deepgram.com/)
[![ElevenLabs](https://img.shields.io/badge/ElevenLabs-081327?style=for-the-badge&logo=elevenlabs&logoColor=FFFFFF)](https://elevenlabs.io/)

[![MongoDB](https://img.shields.io/badge/MongoDB-081327?style=for-the-badge&logo=mongodb&logoColor=47A248)](https://www.mongodb.com/)
[![Redis](https://img.shields.io/badge/Redis-081327?style=for-the-badge&logo=redis&logoColor=FF4438)](https://redis.io/)
[![React](https://img.shields.io/badge/React-081327?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-081327?style=for-the-badge&logo=typescript&logoColor=3178C6)](https://www.typescriptlang.org/)
[![Docker](https://img.shields.io/badge/Docker-081327?style=for-the-badge&logo=docker&logoColor=2496ED)](https://www.docker.com/)

[![Stars](https://img.shields.io/github/stars/gothicdream/Voice-bot-AI-agents-?style=flat-square&color=0EA5A8&labelColor=081327)](https://github.com/gothicdream/Voice-bot-AI-agents-/stargazers)
[![Forks](https://img.shields.io/github/forks/gothicdream/Voice-bot-AI-agents-?style=flat-square&color=0EA5A8&labelColor=081327)](https://github.com/gothicdream/Voice-bot-AI-agents-/forks)
[![Last commit](https://img.shields.io/github/last-commit/gothicdream/Voice-bot-AI-agents-?style=flat-square&color=0EA5A8&labelColor=081327)](https://github.com/gothicdream/Voice-bot-AI-agents-/commits/main/)
![Stage](https://img.shields.io/badge/stage-research%20prototype-087E8B?style=flat-square&labelColor=081327)

[Overview](#01--overview) · [Features](#02--core-capabilities) · [Architecture](#03--architecture) · [Quick start](#06--getting-started) · [Roadmap](#09--roadmap)

</div>

---

## 01 / Overview

What if an AI assistant could do more than answer questions — and actually interact with your workspace?

**Dreams AI / JARVIS** explores that idea through a modular voice assistant. It brings together a streaming speech pipeline, a locally hosted language model, tool execution, conversation memory and a web-based observability dashboard.

The project also includes a separate **double-clap desktop automation** experiment. Its broader direction is conversational automation for customer support, lead qualification, appointment scheduling and escalation to human agents.

<div align="center">

| 🎙️ LISTEN | 🧠 REASON | ⚡ ACT | 📊 OBSERVE |
| :---: | :---: | :---: | :---: |
| Speech recognition | Local LLM inference | Desktop tools | Session metrics |

</div>

> **Project status:** Development prototype. The source contains voice-agent, desktop automation and monitoring modules. Business integrations such as production telephony, appointment booking and human handoff are goals, not verified end-to-end features.

## 02 / Core capabilities

| Capability | What the project contains |
| :--- | :--- |
| 🎙️ **Conversational voice** | LiveKit agent sessions with Silero speech activity detection, Deepgram transcription and ElevenLabs speech output. |
| 🧠 **Local intelligence** | Ollama-backed Llama models with a configured secondary LLM. |
| ⚡ **Intent routing** | A shortcut path for selected commands such as time, media controls and system status. |
| 💻 **Desktop automation** | Application launch/focus/close, media actions, browser navigation and system utilities. |
| 👁️ **Screen context** | OCR-based screen text, active window and selected-text utilities. |
| 💾 **Memory** | In-session context, Redis-backed conversation history and MongoDB fact storage. |
| 📊 **Observability** | Speech, model and tool metrics, hardware monitoring and a React dashboard. |
| 👏 **Clap-triggered workflow** | Separate microphone listener with configurable double-clap detection, a personalized spoken welcome and application shortcuts. |

## 03 / Architecture

### From voice to action

```mermaid
flowchart TD
    A[User microphone or LiveKit room] --> B[Silero VAD]
    B --> C[Deepgram STT]
    C --> D[Intent router]
    D -->|Supported direct command| E[Desktop tool]
    D -->|Conversation| F[Ollama LLM]
    F --> G[Agent tools]
    F --> H[Response text]
    G --> H
    E --> H
    H --> I[ElevenLabs TTS]
    I --> J[Spoken response]
    F <--> K[Working memory]
    K <--> L[Redis and MongoDB]
    C -. Metrics .-> M[Metrics collector]
    F -. Metrics .-> M
    I -. Metrics .-> M
    G -. Tool metrics .-> M
    M --> N[WebSocket metrics server]
    N --> O[React dashboard]
    classDef input fill:#081327,stroke:#2DD4BF,color:#FFFFFF,stroke-width:2px;
    classDef process fill:#12365A,stroke:#369BA3,color:#FFFFFF;
    classDef output fill:#087E8B,stroke:#2DD4BF,color:#FFFFFF;
    class A input;
    class B,C,D,E,F,G,H,I,K,L,M,N process;
    class J,O output;
```

This diagram summarizes the intended data flow based on the agent and memory code. It is not a guarantee that the fast path cancels all regular model processing.

### Separate desktop activation workflow

```mermaid
flowchart LR
    A[Microphone] --> B[RMS and transient detection]
    B --> C[Double-clap trigger]
    C --> D[Configured app and browser actions]
    C --> E[Cached or generated welcome audio]
    classDef base fill:#12365A,stroke:#369BA3,color:#FFFFFF;
    classDef action fill:#087E8B,stroke:#2DD4BF,color:#FFFFFF;
    class A,B,C base;
    class D,E action;
```

The desktop listener in `jarvis.py` is independent of the LiveKit agent worker.

## 04 / Intelligence, memory & observability

### Configured voice pipeline

| Layer | Configuration in source |
| :--- | :--- |
| Voice activity detection | Silero VAD |
| Speech-to-text | Deepgram Nova-2, English |
| Primary language model | Ollama · `llama3.2:3b` |
| Secondary language model | Ollama · `llama3:latest` |
| Speech output | ElevenLabs; an Edge TTS fallback is referenced |
| Interruption handling | Enabled in the LiveKit session |

**Memory design**

| Memory layer | Storage | Intended responsibility |
| :--- | :--- | :--- |
| Working | In-process | Active app, project, task and action context |
| Short-term | Redis | Restore room-specific conversation history; configured TTL of 3,600 seconds |
| Long-term | MongoDB | Store and retrieve remembered facts |

**Metrics captured by the agent**

- STT duration
- LLM time to first token (TTFT)
- TTS time to first byte (TTFB)
- Tool duration and success/failure
- Direct-route events and conversation activity

The metrics server is configured at `ws://localhost:8765`. The dashboard is a separate React/TypeScript application. No measured latency or accuracy benchmark is claimed.

## 05 / Repository structure

```text
Voice-bot-AI-agents-/
├── backend/
│   ├── agent.py                  # LiveKit voice agent worker
│   ├── DREAMS_SYSTEM_PROMPT.py    # Agent persona and instructions
│   ├── router.py                 # Intent routing
│   ├── tools.py                  # Agent-callable tools
│   ├── app_controller.py         # Desktop app control
│   ├── fallback_llm.py           # LLM fallback experiments
│   ├── memory.py                 # Working, short- and long-term memory
│   ├── metrics_collector.py      # Observability data collection
│   ├── metrics_server.py         # Metrics WebSocket
│   ├── monitor.py                # Model monitoring
│   ├── monitor_CPU.py            # CPU monitoring
│   └── system_monitor.py         # System utilities
├── dashboard/
│   └── dashboard/
│       ├── src/                  # Dashboard frontend
│       ├── public/
│       ├── package.json
│       └── vite.config.ts
├── jarvis.py                     # Double-clap desktop assistant
├── voice_bot.ipynb                # Notebook experiments
├── dreams_system_prompt.py        # Root prompt module
├── docker-compose.yml             # MongoDB and Redis
├── requirements.txt
├── JARVIS_Implementation_Plan.pdf
└── README.md
```

This tree highlights the main source files and omits environment folders and miscellaneous files.

## 06 / Getting started

### 1. Clone the repository

```bash
git clone https://github.com/gothicdream/Voice-bot-AI-agents-.git
cd Voice-bot-AI-agents-
```

Use Python 3.10+ as a starting point, a compatible Node.js version for the dashboard, Docker, Ollama and a working microphone. Windows is recommended for desktop tools that rely on Windows applications or paths.

### 2. Create a virtual environment

```bash
python -m venv .venv
```

**Windows PowerShell**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

### 3. Install Python dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The current root requirements file does not cover every import. Depending on the component you use, these additional packages may be needed:

```bash
python -m pip install livekit-plugins-openai livekit-plugins-silero
python -m pip install numpy sounddevice elevenlabs websockets
python -m pip install psutil pyautogui pygetwindow pillow pytesseract AppOpener pyperclip ddgs
```

For OCR, install [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) separately and adjust the Windows executable path in `backend/tools.py` if needed. Review the remaining imports and resolve compatible package versions before running the agent.

### 4. Start the memory services

With Docker running, from the repository root:

```bash
docker compose up -d
docker compose ps
```

| Service | Local address |
| :--- | :--- |
| MongoDB | `mongodb://localhost:27017` |
| Redis | `redis://localhost:6379/0` |

The Compose file starts the two data services, not the complete stack. Its default configuration exposes unauthenticated development services; restrict their host bindings to loopback before starting and do not expose them publicly.

### 5. Prepare local models

Install and start [Ollama](https://ollama.com/), then download the models referenced in the worker:

```bash
ollama pull llama3.2:3b
ollama pull llama3:latest
ollama list
```

The voice agent uses the local OpenAI-compatible Ollama endpoint `http://127.0.0.1:11434/v1`.

### 6. Configure credentials

Create a local `.env` file. Replace placeholder values with your own credentials:

```dotenv
LIVEKIT_URL=wss://your-livekit-server
LIVEKIT_API_KEY=your_livekit_api_key
LIVEKIT_API_SECRET=your_livekit_api_secret
DEEPGRAM_API_KEY=your_deepgram_api_key
ELEVENLABS_API_KEY=your_elevenlabs_api_key
ELEVENLABS_VOICE_ID=your_voice_id
MONGO_URI=mongodb://localhost:27017
REDIS_URL=redis://localhost:6379/0
LIVEKIT_LLM_TIMEOUT=60
```

Consult the installed provider SDKs for additional settings. Never commit this file, API keys, session data or cached private audio.

### 7. Run the agent worker

After resolving the missing `fallbacks` import referenced in `backend/agent.py` (including its `EdgeTTS` class), try the worker from the project root:

```bash
python backend/agent.py dev
```

Connect using a configured LiveKit room/client. The current checkout needs dependency and import cleanup before a clean installation can be assumed to work.

### 8. Launch the observability dashboard

Open a second terminal at the repository root:

```bash
cd dashboard/dashboard
npm ci
npm run dev
```

Open the local URL printed by Vite. The agent must be running and serving metrics for live data to appear.

### Optional: run the clap-driven desktop assistant

Review the constants at the top of `jarvis.py` first. The script can open browser windows, play media and launch/focus applications as soon as a valid trigger is detected. Disable unintended actions and configure your own welcome text and voice.

```bash
python jarvis.py
```

Try two distinct claps within the configured detection window. Stop with Ctrl+C when finished. The microphone must be available to the process.

## 07 / Example interactions

Illustrative commands for the voice agent:

| You say | Intended action |
| :--- | :--- |
| "What time is it?" | Return the current time via the direct tool route. |
| "Check my system performance." | Inspect local hardware and system status. |
| "Pause the music." | Send a media control action. |
| "Open my browser." | Launch or focus an application. |
| "Read the text on my screen." | Use OCR to extract visible screen text. |
| "What app am I using?" | Report the active window. |

Actual behavior depends on the selected model, supported OS, permissions and installed dependencies.

## 08 / Technology stack

| Layer | Technologies |
| :--- | :--- |
| Backend | Python, asyncio, LiveKit Agents |
| Audio | Deepgram, Silero, ElevenLabs, NumPy, sounddevice |
| Local model | Ollama, Llama 3.2 and Llama 3 |
| Desktop & screen | PyAutoGUI, PyGetWindow, Tesseract OCR, Pillow, psutil, AppOpener |
| Data | MongoDB, Motor, Redis |
| Metrics | WebSocket, custom event instrumentation |
| Frontend | React, TypeScript, Vite, Tailwind CSS, Recharts, TanStack Query |
| Infrastructure | Docker Compose |

FastAPI, Uvicorn and Google Generative AI are also declared in the root requirements, but that alone does not establish them as active components of the LiveKit runtime.

## 09 / Roadmap

- [x] Source modules for streaming voice and local LLM fallbacks
- [x] Agent tools, direct intent routing and working memory
- [x] MongoDB/Redis integration and monitoring dashboard source
- [x] Double-clap desktop activation and TTS welcome
- [ ] Resolve missing imports and maintain a reproducible dependency manifest
- [ ] Add setup templates, automated tests and a documented end-to-end demo
- [ ] Validate interruption handling, fallback behavior and tool authorization
- [ ] Publish reproducible latency and reliability measurements
- [ ] Connect consent-based customer communication and appointment workflows
- [ ] Integrate verified human escalation and production-grade access controls
- [ ] Add an explicit project license

## 10 / Contributing

Contributions, experiments and technical feedback are welcome.

1. Fork the repository.
2. Create a focused feature branch.
3. Make and test your changes.
4. Open a [pull request](https://github.com/gothicdream/Voice-bot-AI-agents-/pulls) with a clear description.

Report reproducible bugs through [GitHub Issues](https://github.com/gothicdream/Voice-bot-AI-agents-/issues). Never include credentials, private conversations, screen captures or personal information in public reports.

## 11 / Credits & responsible use

Built by **[gothicdream](https://github.com/gothicdream)** and repository contributors.

This is a development project, not a certified production contact-center platform. Run desktop actions only on machines you are authorized to control. Review microphone, screen and clipboard access, protect stored conversations, disclose AI participation to users, and obtain appropriate consent before real-world voice deployments.

No license was visible at the reviewed repository root. Contact the maintainers before reusing or redistributing code.

---

<div align="center">

### Intelligence you can talk to. Actions you can see.

**VOICE AI · LOCAL LLMS · AUTOMATION · OBSERVABILITY**

If this project inspires you, consider giving it a ⭐ on [GitHub](https://github.com/gothicdream/Voice-bot-AI-agents-).

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:081327,50:12365A,100:087E8B&amp;height=120&amp;section=footer" width="100%" alt="Decorative navy and teal waving footer" />

</div>
