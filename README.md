# 💠 Cyan: The Local AI Voice Assistant

![Banner](screenshots/chat_ui.png)
*(A private, offline AI assistant running locally on Python)*

## ⚡ What is Cyan?
Cyan is a **Privacy-First AI Assistant** designed for users who want the power of a Voice AI (like JARVIS or Siri) without sending their personal data to the cloud. 

It runs entirely on your machine using **Ollama** for intelligence and **Piper TTS** for a natural human voice. It remembers your notes, works offline, and features a modern "Mica Dark" interface.

## 🚀 Key Features
- **🗣️ Offline Voice:** Real-time speech-to-text and text-to-speech (Zero API costs).
- **🧠 Local Intelligence:** Powered by `phi3.5` or `llama3.2` via Ollama.
- **📂 The Vault:** A built-in long-term memory system to save notes and code snippets.
- **🎨 Fluent UI:** A modern, dark-themed interface built with CustomTkinter.
- **🛡️ Incognito Mode:** Chat without saving history.

## 📸 Screenshots
| **The Vault (Memory)** | **Settings Dashboard** |
|:---:|:---:|
| ![Vault](screenshots/vault_ui.png) | ![Settings](screenshots/settings_ui.png) |

## 🛠️ Tech Stack
- **Core:** Python 3.10
- **GUI:** CustomTkinter (Fluent Design)
- **AI Backend:** Ollama (Local LLM)
- **Voice Engine:** Piper TTS (Neural Network Speech)
- **Audio:** Pygame & SpeechRecognition

## 📦 Installation Guide

### Prerequisite:
You must have [Ollama](https://ollama.com) installed.
Open your terminal and run: `ollama run llama3.2:1b` (or your preferred model).

### Step 1: Clone the Project
Download this repository to your local machine.

### Step 2: Install Dependencies
Open your terminal in the project folder and run:
pip install -r requirements.txt

### Step 3: Setup Voice Engine (Crucial)
Since high-quality voice models are large files, they are not included in this GitHub repo.
1. Create a folder named `bin` inside the project directory.
2. Download `piper.exe` and the `en_US-amy-medium.onnx` voice model.
3. Place them inside the `bin` folder.
*Note: If you skip this, Cyan will work as a text-only chatbot.*

### Step 4: Launch
Run the application:
python Cyan.py

## 🤝 Contributing
Built by Zeros. Open for contributions!
If you like this project, please drop a ⭐ Star!
