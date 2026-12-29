&#x20;\<div align="center">

\<img src="assets/branding/sashai-logo.png" alt="SashAI — Your Intelligent Desktop Assistant" width="680">

# Windows AI Assistant

### An AI-powered voice assistant for Windows.

**Powered by SashAI Intelligence**

\<br>

\<a href="[https://github.com/thabocoolT/Windows-AI-Assistant](https://github.com/thabocoolT/Windows-AI-Assistant)"> \<img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)" alt="Python"> \</a> \<img src="[https://img.shields.io/badge/Groq-LLM%20Integration-F55036?style=for-the-badge](https://img.shields.io/badge/Groq-LLM%20Integration-F55036?style=for-the-badge)" alt="Groq"> \<img src="[https://img.shields.io/badge/Llama%203.1-8B-7B42BC?style=for-the-badge](https://img.shields.io/badge/Llama%203.1-8B-7B42BC?style=for-the-badge)" alt="Llama 3.1"> \<img src="[https://img.shields.io/badge/PySide6-Desktop%20GUI-41CD52?style=for-the-badge&logo=qt&logoColor=white](https://img.shields.io/badge/PySide6-Desktop%20GUI-41CD52?style=for-the-badge&logo=qt&logoColor=white)" alt="PySide6">

\<br>

[Overview](#overview) · [Architecture](#architecture) · [Tech Stack](#technology-stack) · [Features](#implemented-features) · [Installation](#installation)

\</div>

---

## Overview

**Windows AI Assistant** is a Python-based intelligent desktop assistant powered by **SashAI**, an AI intelligence layer designed to understand natural language and interact with the Windows operating system.

Meet **Sasha** — a voice-driven assistant that combines Large Language Models (LLMs), speech processing and desktop automation to transform natural language instructions into executable computer tasks.

Unlike traditional rule-based voice assistants, SashAI uses Groq-hosted LLM inference to interpret user requests, classify intents and determine whether a request requires an executable action or a conversational response.

The project explores the engineering behind intelligent desktop agents, combining AI integration, voice interfaces, application automation and modular software architecture.

## Architecture

The current system separates voice processing, AI interpretation, command routing and desktop interaction.

```mermaid
flowchart TD
    U(["User"])

    subgraph VOICE["VOICE INTERFACE"]
        A["Microphone Input"]
        B["Speech Recognition"]
        C["Wake Word Detection"]
        D["Command Listener"]
    end

    subgraph AI["SASHAI INTELLIGENCE"]
        E["AI Processing Layer"]
        F["Groq API"]
        G["Llama 3.1 8B Instant"]
        H["Intent Classification"]
    end

    subgraph EXECUTION["COMMAND EXECUTION"]
        I{"Intent Router"}
        J["Desktop Automation"]
        K["Application Launcher"]
        L["System Utilities"]
        M["Conversational Response"]
    end

    subgraph OUTPUT["USER INTERACTION"]
        N["Text-to-Speech"]
        O["PySide6 Interface"]
    end

    U --> A
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I

    I -->|Action| J
    I -->|Action| K
    I -->|Action| L
    I -->|Conversation| M

    J --> N
    K --> N
    L --> N
    M --> N

    N --> O

    style AI fill:#172554,stroke:#38BDF8,color:#FFFFFF
    style VOICE fill:#172033,stroke:#0EA5E9,color:#FFFFFF
    style EXECUTION fill:#211A3B,stroke:#8B5CF6,color:#FFFFFF
    style OUTPUT fill:#102D38,stroke:#22D3EE,color:#FFFFFF
```

### AI Processing Pipeline

| Stage          | Responsibility                                            |
| -------------- | --------------------------------------------------------- |
| Input          | Capture and transcribe spoken commands                    |
| Interpretation | Process natural language through the LLM                  |
| Classification | Identify action intents or conversational requests        |
| Routing        | Direct recognised intents to Python command handlers      |
| Execution      | Interact with Windows applications and system utilities   |
| Response       | Generate spoken feedback and update the desktop interface |

**AI implementation:** LLM-based inference, prompt engineering, structured JSON responses and intent-driven command execution.

## Technology Stack

The project combines AI inference, voice intelligence, Python application development and Windows automation.

### AI & Language Intelligence

\<p>
\<img src="[https://img.shields.io/badge/Groq-LLM%20Inference-F55036?style=flat-square](https://img.shields.io/badge/Groq-LLM%20Inference-F55036?style=flat-square)" alt="Groq">
\<img src="[https://img.shields.io/badge/Llama%203.1-8B%20Instant-7B42BC?style=flat-square](https://img.shields.io/badge/Llama%203.1-8B%20Instant-7B42BC?style=flat-square)" alt="Llama">
\<img src="[https://img.shields.io/badge/NLP-Intent%20Classification-2563EB?style=flat-square](https://img.shields.io/badge/NLP-Intent%20Classification-2563EB?style=flat-square)" alt="NLP">
\<img src="[https://img.shields.io/badge/Prompt%20Engineering-Implemented-0EA5E9?style=flat-square](https://img.shields.io/badge/Prompt%20Engineering-Implemented-0EA5E9?style=flat-square)" alt="Prompt Engineering">
\<img src="[https://img.shields.io/badge/JSON-Structured%20Responses-000000?style=flat-square&logo=json&logoColor=white](https://img.shields.io/badge/JSON-Structured%20Responses-000000?style=flat-square&logo=json&logoColor=white)" alt="JSON">
\</p>

### Voice Processing

\<p>
\<img src="[https://img.shields.io/badge/SpeechRecognition-Speech%20to%20Text-2563EB?style=flat-square](https://img.shields.io/badge/SpeechRecognition-Speech%20to%20Text-2563EB?style=flat-square)" alt="SpeechRecognition">
\<img src="[https://img.shields.io/badge/Google%20Speech-Recognition-4285F4?style=flat-square&logo=google&logoColor=white](https://img.shields.io/badge/Google%20Speech-Recognition-4285F4?style=flat-square&logo=google&logoColor=white)" alt="Google Speech">
\<img src="[https://img.shields.io/badge/pyttsx3-Text%20to%20Speech-0891B2?style=flat-square](https://img.shields.io/badge/pyttsx3-Text%20to%20Speech-0891B2?style=flat-square)" alt="pyttsx3">
\<img src="[https://img.shields.io/badge/PyAudio-Audio%20Input-0E7490?style=flat-square](https://img.shields.io/badge/PyAudio-Audio%20Input-0E7490?style=flat-square)" alt="PyAudio">
\</p>

### Desktop Development & Automation

\<p>
\<img src="[https://img.shields.io/badge/Python-Core%20Language-3776AB?style=flat-square&logo=python&logoColor=white](https://img.shields.io/badge/Python-Core%20Language-3776AB?style=flat-square&logo=python&logoColor=white)" alt="Python">
\<img src="[https://img.shields.io/badge/PySide6-Desktop%20Interface-41CD52?style=flat-square&logo=qt&logoColor=white](https://img.shields.io/badge/PySide6-Desktop%20Interface-41CD52?style=flat-square&logo=qt&logoColor=white)" alt="PySide6">
\<img src="[https://img.shields.io/badge/PyAutoGUI-Desktop%20Automation-6D28D9?style=flat-square](https://img.shields.io/badge/PyAutoGUI-Desktop%20Automation-6D28D9?style=flat-square)" alt="PyAutoGUI">
\<img src="[https://img.shields.io/badge/PyCAW-Windows%20Audio-334155?style=flat-square](https://img.shields.io/badge/PyCAW-Windows%20Audio-334155?style=flat-square)" alt="PyCAW">
\<img src="[https://img.shields.io/badge/comtypes-Windows%20COM-475569?style=flat-square](https://img.shields.io/badge/comtypes-Windows%20COM-475569?style=flat-square)" alt="comtypes">
\</p>

### Development Tools

\<p>
\<img src="[https://img.shields.io/badge/Git-Version%20Control-F05032?style=flat-square&logo=git&logoColor=white](https://img.shields.io/badge/Git-Version%20Control-F05032?style=flat-square&logo=git&logoColor=white)" alt="Git">
\<img src="[https://img.shields.io/badge/GitHub-Source%20Management-181717?style=flat-square&logo=github&logoColor=white](https://img.shields.io/badge/GitHub-Source%20Management-181717?style=flat-square&logo=github&logoColor=white)" alt="GitHub">
\<img src="[https://img.shields.io/badge/VS%20Code-Development-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white](https://img.shields.io/badge/VS%20Code-Development-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)" alt="VS Code">
\<img src="[https://img.shields.io/badge/python--dotenv-Configuration-3776AB?style=flat-square](https://img.shields.io/badge/python--dotenv-Configuration-3776AB?style=flat-square)" alt="python-dotenv">
\</p>

## Implemented Features

| Capability                  | Implementation                            |
| --------------------------- | ----------------------------------------- |
| Voice interaction           | Speech recognition and spoken responses   |
| Wake-word activation        | Sasha wake phrase recognition             |
| AI intelligence             | Groq-powered LLM inference                |
| Natural language processing | AI-based intent classification            |
| Conversational AI           | Contextual responses using an LLM         |
| Command execution           | Intent-based Python command routing       |
| Application control         | Launch configured Windows applications    |
| System automation           | Volume control, locking and screenshots   |
| Web interaction             | Google and YouTube searches               |
| File interaction            | Read supported local text files           |
| Desktop interface           | Animated PySide6 floating assistant       |
| Follow-up interaction       | Additional commands within an interaction |
| Conversation context        | Limited in-session message history        |

## Application Interface

The assistant runs through a floating PySide6 interface, providing visual feedback during voice interactions.

\<div align="center">

\<img src="screenshots/screenshot_20260810_205810.png" alt="Windows AI Assistant desktop interface" width="720">

**Sasha — Windows AI Assistant**

\</div>

## Repository Structure

```text
Windows-AI-Assistant/
│
├── assistant/
│   ├── main.py
│   ├── ai_brain.py
│   ├── commands.py
│   ├── config.py
│   ├── gui.py
│   ├── listener.py
│   ├── speaker.py
│   ├── wake_word.py
│   ├── memory.py
│   ├── persistent_memory.py
│   │
│   ├── data/
│   │   └── apps.json
│   │
│   └── modules/
│       ├── file_reader.py
│       ├── open_app.py
│       ├── search.py
│       └── system_control.py
│
├── screenshots/
├── assets/
│   └── branding/
│       └── sashai-logo.png
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation

### Prerequisites

- Windows 10/11
- Python 3.10+
- Microphone and audio output
- Internet connection
- Groq API key

### 1. Clone the repository

```powershell
git clone https://github.com/thabocoolT/Windows-AI-Assistant.git

cd Windows-AI-Assistant
```

### 2. Set up the environment

```powershell
python -m venv venv

.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```powershell
pip install -r requirements.txt

pip install groq python-dotenv PySide6 PyAutoGUI pycaw comtypes
```

_Note: The current requirements.txt does not yet include all runtime dependencies. PyAudio may also require additional Windows installation steps._

### 4. Configure the Groq API

Create a `.env` file inside the `assistant/` directory:

```env
GROQ_API_KEY=your_api_key_here
```

Obtain an API key from [Groq Console](https://console.groq.com/).

### 5. Launch Sasha

```powershell
cd assistant

python main.py
```

Activate the assistant using its configured wake phrase:

**"Hey Sasha"**

## Engineering Focus & Roadmap

SashAI is being developed towards a modular, context-aware AI desktop agent.

| Development Area   | Objective                                           | Status      |
| ------------------ | --------------------------------------------------- | ----------- |
| Voice assistant    | Voice input, speech output and commands             | Implemented |
| LLM integration    | AI inference and intent classification              | Implemented |
| Desktop automation | Windows application and system interaction          | Implemented |
| Architecture       | Modular, maintainable system design                 | Planned     |
| Persistent memory  | Structured long-term memory using SQLite            | Planned     |
| Knowledge engine   | Embeddings and Retrieval-Augmented Generation (RAG) | Planned     |
| AI agent           | Multi-step planning and controlled tool execution   | Planned     |
| Machine learning   | Data preparation, model training and evaluation     | Planned     |
| Voice intelligence | Improved wake-word and speech processing            | Planned     |
| Desktop experience | Enhanced graphical interface                        | Planned     |

## Security

- API credentials are stored in environment variables.
- Sensitive environment files are excluded through `.gitignore`.
- AI-generated responses are interpreted through application-defined command handlers.
- Operating system operations should remain restricted to explicitly supported functionality.
- External speech recognition and LLM services require network connectivity and may process user-provided information.

**The application does not currently provide a complete offline or privacy-isolated execution environment.**

---

\<div align="center">

\<img src="assets/branding/sashai-logo.png" alt="SashAI" width="320">

### Windows AI Assistant — Powered by SashAI

**YOUR INTELLIGENT DESKTOP ASSISTANT.**

[Repository](https://github.com/thabocoolT/Windows-AI-Assistant) · [Issues](https://github.com/thabocoolT/Windows-AI-Assistant/issues)

\</div>
