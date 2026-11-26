<div align="center">

# Windows AI Assistant

**A Python-powered desktop assistant exploring voice interaction and Windows automation.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Desktop](https://img.shields.io/badge/Platform-Windows-0078D4?logo=windows&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

</div>

## Overview

Windows AI Assistant is a personal project focused on building a desktop assistant that can interact with the user through voice and a graphical interface.

The project is being developed incrementally, starting with core voice-command functionality and expanding toward AI responses, wake-word detection, and Windows system control.

## Demo

<!-- Replace these paths with screenshots/GIFs captured from the actual application. -->

![Assistant interface](docs/images/assistant-ui.png)

*Main application interface*

![Assistant interaction](docs/images/assistant-demo.gif)

*Example interaction with the assistant*

## Features

- Voice input and command recognition.
- Text-to-speech responses.
- Desktop GUI built with PySide6.
- AI-powered response integration.
- Windows application and system-control functionality as implemented.
- Modular development with room for additional assistant capabilities.

> Features shown in this README should match the current working version. Mark unfinished features as planned rather than completed.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application logic |
| PySide6 | Desktop GUI |
| SpeechRecognition | Speech input |
| pyttsx3 | Text-to-speech |
| AI API | AI-generated responses |
| Windows | Target desktop platform |

## Architecture

```text
User
 │
 ├── Voice input
 │     └── Speech recognition
 │
 ├── Desktop interface
 │     └── PySide6
 │
 ├── Command processing
 │     ├── Local commands
 │     └── AI response handling
 │
 └── Response
       ├── Text output
       └── Speech output