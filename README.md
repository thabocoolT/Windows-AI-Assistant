 <div align="center">

<img src="assets/branding/sashai-logo.png" alt="SashAI — Your Intelligent Desktop Assistant" width="680">

# Windows AI Assistant

### Powered by SashAI

**An intelligent, voice-powered Windows desktop assistant.**

<br>

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Groq-LLM%20Inference-F55036?style=for-the-badge" alt="Groq">
<img src="https://img.shields.io/badge/Llama%203.1-8B%20Instant-7B42BC?style=for-the-badge" alt="Llama 3.1">
<img src="https://img.shields.io/badge/PySide6-Desktop%20GUI-41CD52?style=for-the-badge&logo=qt&logoColor=white" alt="PySide6">

<br><br>

[Architecture](#architecture) &nbsp;·&nbsp;
[Technology Stack](#technology-stack) &nbsp;·&nbsp;
[Features](#implemented-features) &nbsp;·&nbsp;
[Installation](#installation) &nbsp;·&nbsp;
[Roadmap](#roadmap)

</div>

---

## Overview

**Windows AI Assistant** is a Python-based desktop AI assistant powered by **SashAI**, an intelligence layer that combines Large Language Models, voice processing and Windows automation.

Meet **Sasha** — an AI-powered assistant designed to understand natural language, interpret user requests and execute supported desktop operations.

Using Groq-hosted LLM inference, SashAI classifies user commands into structured intents, allowing the application to distinguish between executable actions and conversational requests.

The objective is to evolve the application into a modular, context-aware desktop AI agent capable of understanding, remembering and assisting with increasingly complex tasks.

## Architecture

The application follows a modular processing pipeline connecting voice input, AI inference, intent classification and desktop execution.

```mermaid
flowchart TD
    U(["User"])

    subgraph VOICE["VOICE INTERFACE"]
        A["Microphone"]
        B["Speech Recognition"]
        C["Wake Word Detection"]
        D["Command Listener"]
    end

    subgraph INTELLIGENCE["SASHAI INTELLIGENCE"]
        E["AI Processing"]
        F["Groq API"]
        G["Llama 3.1 8B Instant"]
        H["Intent Classification"]
    end

    subgraph EXECUTION["COMMAND EXECUTION"]
        I{"Intent Router"}
        J["Application Launcher"]
        K["System Automation"]
        L["File & Web Utilities"]
        M["Conversational Response"]
    end

    subgraph INTERFACE["USER INTERFACE"]
        N["Text-to-Speech"]
        O["PySide6 Desktop GUI"]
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

    style INTELLIGENCE fill:#172554,stroke:#38BDF8,color:#FFFFFF
    style VOICE fill:#172033,stroke:#0EA5E9,color:#FFFFFF
    style EXECUTION fill:#211A3B,stroke:#8B5CF6,color:#FFFFFF
    style INTERFACE fill:#102D38,stroke:#22D3EE,color:#FFFFFF
```

### AI Processing Pipeline

| Stage                 | Description                                                     |
| :-------------------- | :-------------------------------------------------------------- |
| Voice Input           | Captures spoken commands through the microphone.                |
| Speech Recognition    | Converts speech into text using Google Speech Recognition.      |
| AI Inference          | Sends the recognised command to the Groq API.                   |
| Intent Classification | Uses Llama 3.1 to identify actions or conversational requests.  |
| Command Routing       | Maps structured intents to application-defined Python handlers. |
| Execution             | Performs the supported Windows operation or utility.            |
| Response              | Returns spoken feedback through the assistant interface.        |

**Core AI concepts:** LLM inference, prompt engineering, natural language understanding, structured JSON output and intent-driven execution.

## Technology Stack

The technology stack is organised around four engineering domains.

### AI & Language Intelligence

<p>
<img src="https://img.shields.io/badge/Groq-LLM%20Inference-F55036?style=flat-square" alt="Groq">
<img src="https://img.shields.io/badge/Llama%203.1-8B%20Instant-7B42BC?style=flat-square" alt="Llama 3.1">
<img src="https://img.shields.io/badge/NLP-Intent%20Classification-2563EB?style=flat-square" alt="Natural Language Processing">
<img src="https://img.shields.io/badge/Prompt%20Engineering-AI%20Processing-0EA5E9?style=flat-square" alt="Prompt Engineering">
<img src="https://img.shields.io/badge/JSON-Structured%20Output-000000?style=flat-square&logo=json&logoColor=white" alt="JSON">
</p>

### Voice & Audio Processing

<p>
<img src="https://img.shields.io/badge/SpeechRecognition-Speech%20to%20Text-2563EB?style=flat-square" alt="SpeechRecognition">
<img src="https://img.shields.io/badge/Google%20Speech-Recognition-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google Speech Recognition">
<img src="https://img.shields.io/badge/pyttsx3-Text%20to%20Speech-0891B2?style=flat-square" alt="pyttsx3">
<img src="https://img.shields.io/badge/PyAudio-Audio%20Input-0E7490?style=flat-square" alt="PyAudio">
</p>

### Desktop Development & Automation

<p>
<img src="https://img.shields.io/badge/Python-Core%20Language-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/PySide6-Desktop%20Interface-41CD52?style=flat-square&logo=qt&logoColor=white" alt="PySide6">
<img src="https://img.shields.io/badge/PyAutoGUI-Desktop%20Automation-6D28D9?style=flat-square" alt="PyAutoGUI">
<img src="https://img.shields.io/badge/PyCAW-Windows%20Audio-334155?style=flat-square" alt="PyCAW">
<img src="https://img.shields.io/badge/comtypes-Windows%20COM-475569?style=flat-square" alt="comtypes">
</p>

### Development & Configuration

<p>
<img src="https://img.shields.io/badge/Git-Version%20Control-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
<img src="https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub">
<img src="https://img.shields.io/badge/VS%20Code-IDE-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white" alt="VS Code">
<img src="https://img.shields.io/badge/python--dotenv-Environment%20Configuration-3776AB?style=flat-square" alt="python-dotenv">
</p>

## Implemented Features

| Feature                  | Description                                                       |
| :----------------------- | :---------------------------------------------------------------- |
| Voice Interaction        | Speech recognition and spoken responses.                          |
| Wake-Word Detection      | Activates the assistant through the configured Sasha wake phrase. |
| AI Intent Classification | Interprets natural language using Groq and Llama 3.1.             |
| Conversational AI        | Generates responses to general user questions.                    |
| Application Launching    | Opens configured Windows applications.                            |
| System Automation        | Controls volume, locks Windows and captures screenshots.          |
| Web Search               | Performs Google and YouTube searches.                             |
| File Reading             | Reads supported local text files.                                 |
| Floating GUI             | Animated desktop interface developed with PySide6.                |
| Follow-up Commands       | Supports additional commands during an interaction.               |
| Conversation Context     | Maintains a limited in-session conversation history.              |

## Application Interface

The assistant operates through a floating desktop interface that displays its current interaction state.

<div align="center">

<img src="screenshots/screenshot_20260810_205810.png" alt="Sasha floating desktop interface" width="720">

_Windows AI Assistant — Sasha desktop interface_

</div>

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
│   ├── logger.py
│   │
│   ├── data/
│   │   └── apps.json
│   │
│   └── modules/
│       ├── datetime_utils.py
│       ├── file_reader.py
│       ├── open_app.py
│       ├── search.py
│       ├── system_control.py
│       └── utilities.py
│
├── screenshots/
│
├── assets/
│   └── branding/
│       └── sashai-logo.png
│
├── requirements.txt
├── .gitignore
├── .gitattributes
└── README.md
```

## Installation

### Requirements

- Windows 10 or Windows 11
- Python 3.10+
- Microphone and audio output
- Internet connection
- Groq API key

### 1. Clone the repository

```powershell
git clone https://github.com/thabocoolT/Windows-AI-Assistant.git

cd Windows-AI-Assistant
```

### 2. Create a virtual environment

```powershell
python -m venv venv

.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

Install the application dependencies:

```powershell
python -m pip install --upgrade pip

pip install -r requirements.txt
```

### 4. Configure the Groq API

Create a `.env` file inside the `assistant/` directory.

```env
GROQ_API_KEY=your_groq_api_key
```

Obtain your API key from the [Groq Developer Console](https://console.groq.com/).

**Security:** Never commit your `.env` file or expose your API credentials publicly.

### 5. Run the application

```powershell
cd assistant

python main.py
```

Once the application starts, activate the assistant using:

**"Hey Sasha"**

## Roadmap

The next development stages focus on transforming the existing assistant into a more capable AI desktop agent.

| Development Area   | Planned Capability                                 |
| :----------------- | :------------------------------------------------- |
| Architecture       | Improved modularity and separation of concerns     |
| Persistent Memory  | Reliable long-term memory using SQLite             |
| Knowledge Engine   | Document indexing, embeddings and RAG              |
| AI Agent           | Multi-step planning and controlled tool execution  |
| Machine Learning   | Data preparation, model training and evaluation    |
| Voice Intelligence | Improved wake-word detection and speech processing |
| Desktop Experience | Enhanced graphical interface and interaction       |

_Roadmap items are planned capabilities, not implemented features._

## Security & Privacy

- API credentials are configured through environment variables.
- Environment files are excluded from version control.
- AI-generated intents are handled through application-defined Python functions rather than arbitrary command execution.
- System-level operations should remain restricted to explicitly supported actions.
- Voice recognition and AI inference currently depend on external services.

**Note:** The current implementation is not fully offline. Speech recognition and AI requests may involve processing through third-party services.

---

<div align="center">

<img src="assets/branding/sashai-logo.png" alt="SashAI" width="300">

### Windows AI Assistant — Powered by SashAI

**YOUR INTELLIGENT DESKTOP ASSISTANT.**

[GitHub Repository](https://github.com/thabocoolT/Windows-AI-Assistant) &nbsp;·&nbsp; [Report an Issue](https://github.com/thabocoolT/Windows-AI-Assistant/issues)

</div>
