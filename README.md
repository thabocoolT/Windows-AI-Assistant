 <div align="center">

  <img src="assets/branding/sashai-logo.png" alt="SashAI — Your Intelligent Desktop Assistant" width="620">

# Windows AI Assistant

### Powered by SashAI

**YOUR INTELLIGENT DESKTOP ASSISTANT.**

A voice-powered Windows desktop assistant designed to bring intelligent conversations, natural language understanding and everyday computer automation together.

  <br>

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Windows](https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Groq](https://img.shields.io/badge/AI-Groq-F55036?style=for-the-badge)
![PySide6](https://img.shields.io/badge/GUI-PySide6-41CD52?style=for-the-badge&logo=qt&logoColor=white)

![Status](https://img.shields.io/badge/Development-Active-00BFFF?style=for-the-badge)
![License](https://img.shields.io/badge/License-Not%20Yet%20Selected-lightgrey?style=for-the-badge)

[Explore Repository](https://github.com/thabocoolT/Windows-AI-Assistant) · [Report an Issue](https://github.com/thabocoolT/Windows-AI-Assistant/issues)

</div>

---

## Overview

**Windows AI Assistant** is a Python-based desktop application powered by **SashAI**, an AI intelligence layer designed to make interacting with a Windows computer more natural and intuitive.

The assistant, known as **Sasha**, combines voice recognition, AI-powered intent classification, speech synthesis and Windows automation to understand user commands and perform everyday desktop tasks.

Instead of relying exclusively on predefined voice commands, SashAI integrates a Large Language Model through Groq to interpret natural language and determine the appropriate response or action.

The project is being developed incrementally, with the long-term objective of evolving from a voice-controlled desktop assistant into a modular, context-aware AI desktop agent.

## The Vision

The vision behind SashAI is to build an intelligent desktop companion that can understand natural language, interact with the Windows operating system, retrieve information and eventually assist with more complex tasks.

The project focuses on exploring practical applications of:

- Artificial Intelligence and Large Language Models.
- Natural Language Processing and intent classification.
- Speech recognition and speech synthesis.
- Desktop automation and operating system interaction.
- Context management and persistent memory.
- Modular Python software architecture.
- Machine learning and intelligent task automation.

This is an evolving engineering project. Completed functionality and planned capabilities are documented separately throughout this repository.

---

## Application Preview

The project includes a floating desktop interface built with PySide6.

![Windows AI Assistant screenshot](screenshots/screenshot_20260810_205810.png)

The interface provides visual feedback about the assistant's current operating state, including sleeping, listening, thinking and speaking.

_The screenshot above is an existing repository capture._

---

## Technology Stack

The application combines Python libraries, AI services and Windows-specific automation tools.

| Technology                | Purpose                                    |
| ------------------------- | ------------------------------------------ |
| Python                    | Core application development               |
| Groq API                  | AI-powered language processing             |
| Llama 3.1 8B Instant      | Current language model                     |
| SpeechRecognition         | Speech-to-text processing                  |
| Google Speech Recognition | Current speech recognition service         |
| pyttsx3                   | Text-to-speech synthesis                   |
| PySide6                   | Desktop graphical interface                |
| PyAutoGUI                 | Keyboard and system automation             |
| PyCAW                     | Windows audio control                      |
| comtypes                  | Windows COM integration                    |
| python-dotenv             | Environment configuration                  |
| JSON                      | Application configuration and data storage |
| PyInstaller               | Windows executable packaging exploration   |
| Git & GitHub              | Version control and project management     |

---

## Features

### Implemented Functionality

The following features are present in the current application implementation.

| Feature                  | Description                                      | Status      |
| ------------------------ | ------------------------------------------------ | ----------- |
| Voice interaction        | Accepts spoken user commands                     | Implemented |
| Wake-word activation     | Listens for the Sasha wake phrase                | Implemented |
| AI intent classification | Uses Groq to interpret natural language          | Implemented |
| AI conversations         | Generates conversational responses               | Implemented |
| Text-to-speech           | Provides spoken assistant responses              | Implemented |
| Floating GUI             | Displays an animated desktop interface           | Implemented |
| Application launching    | Opens configured Windows applications            | Implemented |
| Volume control           | Increases, decreases and mutes system volume     | Implemented |
| Custom volume            | Supports requested volume percentages            | Implemented |
| Screenshot capture       | Captures desktop screenshots                     | Implemented |
| Google search            | Opens searches in the browser                    | Implemented |
| YouTube search           | Searches YouTube                                 | Implemented |
| File reading             | Locates and reads supported text files           | Implemented |
| Follow-up interaction    | Accepts additional commands after an interaction | Implemented |
| Conversation context     | Maintains a limited in-session message history   | Implemented |

### Current Limitations

Some important limitations remain:

- Wake-word detection currently relies on online speech recognition rather than a dedicated offline wake-word model.
- Speech recognition requires an internet connection.
- AI intent classification and conversational responses require the Groq API.
- Application paths are configured through a JSON file and may need adjustment for different Windows installations.
- Conversation memory is currently maintained in application memory and is not a fully implemented persistent knowledge system.
- The persistent-memory module requires further correction and testing.
- The current GUI is a lightweight floating interface rather than a complete desktop control centre.

---

## System Architecture

The current implementation follows a modular workflow that separates voice input, AI processing, command execution and user interaction.

### High-level architecture

```mermaid
flowchart TD
    A["User"] --> B["Voice Input"]
    B --> C["Speech Recognition"]
    C --> D["Wake Word Detection"]
    D --> E["Command Listener"]

    E --> F["SashAI Intelligence Layer"]
    F --> G["Groq API"]
    G --> H["Intent Classification"]

    H --> I{"Response Type"}

    I -->|Action| J["Command Dispatcher"]
    I -->|Conversation| K["AI Response"]

    J --> L["Windows Automation"]
    J --> M["Application Launcher"]
    J --> N["Desktop Utilities"]

    K --> O["Response Processing"]
    L --> O
    M --> O
    N --> O

    O --> P["Speech Synthesis"]
    O --> Q["PySide6 Interface"]
```

### Command processing workflow

1. Sasha continuously listens for the configured wake phrase.
2. Once activated, the assistant listens for a user command.
3. SpeechRecognition converts the audio into text.
4. The command is passed to the SashAI intelligence layer.
5. Groq processes the request using the configured Llama model.
6. The model returns either an action intent or a conversational response.
7. The application dispatches recognised actions to the appropriate Python modules.
8. Sasha communicates the result through speech and the graphical interface.

### Core application components

| Component              | Responsibility                                  |
| ---------------------- | ----------------------------------------------- |
| `main.py`              | Application entry point and assistant lifecycle |
| `ai_brain.py`          | AI integration and intent classification        |
| `commands.py`          | Command routing and execution                   |
| `listener.py`          | Voice command recognition                       |
| `wake_word.py`         | Wake-word listening                             |
| `speaker.py`           | Spoken responses                                |
| `gui.py`               | Floating desktop interface                      |
| `memory.py`            | In-session conversation history                 |
| `persistent_memory.py` | Experimental persistent user information        |
| `config.py`            | Assistant configuration                         |
| `modules/`             | Desktop automation and utility functionality    |
| `data/apps.json`       | Configured application launch paths             |

---

## Project Structure

```text
Windows-AI-Assistant/
│
├── README.md
├── requirements.txt
├── .gitignore
├── .gitattributes
│
├── assets/
│   └── branding/
│       └── sashai-logo.png
│
├── screenshots/
│   └── screenshot_20260810_205810.png
│
├── assistant/
│   ├── __init__.py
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
│   ├── main.spec
│   ├── qt.conf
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
└── docs/
    └── [Additional documentation]
```

_The existing application files remain in their original locations. The assets and docs directories represent the proposed documentation additions._

---

## Installation

### Requirements

Before installing the application, ensure that you have:

- Windows 10 or Windows 11.
- Python 3.10 or later.
- pip package manager.
- A working microphone.
- Speakers or headphones.
- An active internet connection.
- A Groq API key.

### 1. Clone the repository

Open Windows PowerShell:

```powershell
git clone https://github.com/thabocoolT/Windows-AI-Assistant.git

cd Windows-AI-Assistant
```

### 2. Create a virtual environment

```powershell
python -m venv venv
```

Activate the environment:

```powershell
.\venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, use:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

Install the existing requirements:

```powershell
pip install -r requirements.txt
```

The current requirements file does not yet include every runtime dependency. Install the additional packages imported by the application:

```powershell
pip install groq python-dotenv PySide6 PyAutoGUI pycaw comtypes
```

If PyAudio installation fails, resolve the Windows-specific audio dependency before attempting to run the assistant.

---

## Environment Configuration

SashAI uses the Groq API for AI-powered command interpretation and conversational responses.

### 1. Obtain an API key

Create an API key through the official Groq developer platform:

https://console.groq.com/

### 2. Create the environment file

Create a `.env` file inside the `assistant/` directory:

```text
assistant/
    .env
```

Add your API key:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Replace the placeholder with your actual API key.

### 3. Protect your credentials

Never commit your `.env` file or expose your API credentials in source code, screenshots or public documentation.

The repository's `.gitignore` already excludes `.env` files.

---

## Running the Assistant

After installing dependencies and configuring the API key:

Navigate into the assistant directory:

```powershell
cd assistant
```

Run the application:

```powershell
python main.py
```

The application should initialise its floating graphical interface and start the assistant's voice interaction loop.

Say the configured wake phrase:

**"Hey Sasha"**

Then issue a supported voice command.

### Example interactions

| Voice command                   | Expected action                       |
| ------------------------------- | ------------------------------------- |
| Hey Sasha                       | Activate the assistant                |
| Open Chrome                     | Launch configured Chrome installation |
| What time is it?                | Provide the current time              |
| Increase volume                 | Increase system volume                |
| Mute the volume                 | Mute system audio                     |
| Search Python tutorials         | Open a Google search                  |
| Search YouTube Python tutorials | Open a YouTube search                 |
| Take a screenshot               | Capture the desktop                   |
| Lock my computer                | Lock the Windows session              |
| Read file example.txt           | Attempt to read a supported text file |
| Goodbye                         | Exit the assistant                    |

Some actions depend on configured application paths and available Windows permissions.

**Important:** Shutdown and restart commands are also implemented. Use them carefully because they initiate actual Windows system operations.

---

## Development Roadmap

SashAI is being developed through incremental engineering phases.

The roadmap below distinguishes the current implementation from future development objectives.

| Development phase           | Objective                                            | Status      |
| --------------------------- | ---------------------------------------------------- | ----------- |
| Voice assistant foundation  | Voice recognition, responses and command execution   | Completed   |
| AI integration              | Groq-powered intent classification and conversations | Implemented |
| Desktop interface           | Floating PySide6 interface                           | Implemented |
| Architecture improvements   | Refactor and improve modularity                      | Planned     |
| Persistent AI memory        | Structured, reliable long-term memory                | Planned     |
| Personal knowledge engine   | Document indexing, embeddings and RAG                | Planned     |
| AI agent                    | Multi-step planning and controlled tool execution    | Planned     |
| Machine learning engine     | Data-driven learning and model evaluation            | Planned     |
| Advanced voice intelligence | Improved recognition and wake-word processing        | Planned     |
| GUI improvements            | Professional desktop experience                      | Planned     |
| Testing and packaging       | Automated tests and distribution                     | Planned     |

### Long-term vision

The ultimate objective is to evolve SashAI into a context-aware desktop assistant capable of:

- Remembering useful information across sessions.
- Understanding user preferences and context.
- Searching and retrieving personal documents.
- Planning and executing multi-step tasks.
- Interacting with supported Windows applications.
- Learning useful patterns from collected data.
- Providing more natural voice interactions.
- Executing tools through controlled and permission-aware workflows.

These capabilities represent development goals, not claims about the current implementation.

---

## Engineering Concepts Demonstrated

This project provides practical exposure to several software engineering and AI development concepts.

### Artificial Intelligence

- Large Language Model integration.
- Natural language understanding.
- Intent classification.
- Conversational AI.
- Prompt engineering.
- Structured model responses.

### Voice Intelligence

- Speech-to-text processing.
- Text-to-speech synthesis.
- Voice interaction workflows.
- Wake-word activation.

### Software Engineering

- Modular Python architecture.
- Separation of concerns.
- Function-based command dispatching.
- Configuration management.
- External API integration.
- Desktop application development.
- Operating system integration.

### Future AI and Machine Learning Development

- Persistent memory architecture.
- Embedding-based information retrieval.
- Retrieval-Augmented Generation.
- Model training and evaluation.
- Context-aware task planning.
- Intelligent automation.

---

## Security and Privacy

Security is an important consideration when developing a desktop assistant that interacts with the operating system.

Current and planned security practices include:

- Keeping API credentials in environment variables.
- Excluding sensitive configuration files from version control.
- Avoiding unnecessary exposure of user information.
- Restricting application operations to explicitly supported commands.
- Improving validation of AI-generated structured responses.
- Introducing permission and confirmation mechanisms for sensitive actions.
- Avoiding arbitrary execution of AI-generated operating system commands.

### External Services

The current application communicates with external services:

- Google's speech recognition service for voice transcription.
- Groq for AI-powered intent classification and conversational responses.

Therefore, the current implementation is not fully offline, and users should consider the privacy implications of sending voice-derived text and commands to external services.

---

## Contributing

Contributions, suggestions and constructive feedback are welcome.

If you are interested in improving Windows AI Assistant, you can:

1. Explore the existing repository.
2. Identify bugs or opportunities for improvement.
3. Open an issue describing your proposed change.
4. Discuss significant architectural changes before implementation.
5. Submit changes through a pull request.

Please preserve the existing application functionality and avoid introducing unnecessary dependencies.

---

## Project Development Philosophy

SashAI is being developed with a focus on practical AI engineering rather than simply connecting an application to an external AI API.

The long-term development approach prioritises:

- Understanding the underlying technologies.
- Building modular and maintainable software.
- Implementing real AI and machine learning concepts where appropriate.
- Evaluating functionality through testing.
- Documenting architectural decisions.
- Building reliable and secure desktop automation.

The objective is to demonstrate how AI, Python and software engineering can come together to create a practical intelligent desktop application.

---

<div align="center">

## Windows AI Assistant

### Powered by SashAI

**YOUR INTELLIGENT DESKTOP ASSISTANT.**

Built with Python, AI and a vision for smarter desktop interaction.

[GitHub Repository](https://github.com/thabocoolT/Windows-AI-Assistant)

</div>
