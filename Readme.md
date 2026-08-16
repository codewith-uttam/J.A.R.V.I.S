# JARVIS: Your Personal AI Assistant

Welcome to the **JARVIS** repository! JARVIS is an advanced, multi-modal, highly customizable AI assistant. It integrates Gemini AI for core intelligence, a sleek web-based graphical user interface (powered by Eel), and extensive automation capabilities spanning software and hardware components.

[![Youtube Video for our AI: Jarvis](./Assets/Images/Thumbnail.png)](https://youtu.be/AgptBVNCzj4?si=oErcoMstu1xlN3dQ)

⭐ **Star us on GitHub — it motivates us a lot!**

---

## 🚀 Features & Capabilities

JARVIS is designed to handle a wide range of tasks and automation. Current and upcoming skills include:
- **Core AI Conversation:** Powered by Gemini AI for contextual and smart responses.
- **Voice Interaction:** Seamless listening and speech generation capabilities.
- **System Automation:** Control PC settings, open software, manage files, and execute scripts.
- **Web Automation:** Smart web browsing, extracting information, searching products, and navigating.
- **Hardware Integration:** Control physical devices via Arduino serial communication.
- **Mobile Integration:** Android App integration synced via Firebase Realtime Database for cross-device file transfer and commands.
- **Various Utilities:** Weather, translation, PDF management, API integration, and much more! (See `Skills.txt` for a full roadmap).

---

## 📂 File Architecture

The repository is structured into modular components to keep the logic clean and maintainable:

- **`main.py`**: The core entry point for the assistant. It initializes the UI, loads skills, and runs the main loop.
- **`Skills.py`**: Central hub linking user commands to specific programmatic functions and features.
- **`Functions/`**: Individual Python modules for specific tasks (e.g., `Listen.py` for STT, `Speak.py` for TTS, etc.).
- **`Interface/`**: Contains the HTML, CSS, and JS files for the graphical frontend. Built dynamically and linked with Python via Eel.
- **`Database/`**: Local caching and SQLite databases.
- **`Hardware/`**: Scripts and code for Arduino and IoT integration.
- **`Mobile/`**: Contains resources/APK for the companion Android app.
- **`Automation/` & `Utils/`**: Helper scripts for system tasks, web scraping, API calls, and text processing.
- **`api_keys.json`**: (User-provided) configuration file for storing private keys (Gemini, Firebase, etc.).

---

## 🛠️ How to Use & Installation

### Prerequisites
- **Python 3.10 or 3.11** (Highly recommended due to `playsound`, `pyaudio`, and Cython compatibility).
- A microphone and speaker system connected.

### 1. Setup the Environment
Clone the repository and install the required dependencies. We recommend using a virtual environment:

```bash
# Clone the repository
git clone https://github.com/codewith-uttam/Jarvis-v13.git
cd Jarvis-v13

# Create and activate a virtual environment
python -m venv .venv
# On Windows:
.\.venv\Scripts\activate

# Install requirements
pip install -r requirements.txt
```

*(Note: Depending on your Python version, you may need to install `pyaudio` manually from a `.whl` file, and ensure Selenium >= 4.6 is installed for built-in ChromeDriver support).*

### 2. Configure API Keys
Copy the template file to configure your credentials:
1. Rename `api_keys.local.json` to `api_keys.json` (or just create a new `api_keys.json`).
2. Fill in the required fields:
   - **`gemini1` / `gemini_keys`**: Your Google Gemini API keys.
   - **`DB_URL` & `Cred_JSON_Filepath`**: Your Firebase database credentials (if using the mobile app).
   - **`com_port`**: The COM port for your Arduino (if using hardware integration).

### 3. Run JARVIS
You can launch JARVIS directly via Python or use the provided batch script:
```bash
python main.py
```
*(Or double-click `Jarvis.bat` on Windows)*

Once running, a GUI will appear. The system will state `"Speak now"`, at which point you can interact with JARVIS via voice commands!

---

## 🤝 Feedback and Contributions

Contributions are always welcome! 

1. See `CONTRIBUTING.md` for ways to get started.
2. Please adhere to this project's `CODE_OF_CONDUCT.md`.

---

## 📝 License

📃 This product is distributed under a proprietary license. You can review the full license agreement at the following link: [GNU AFFERO GENERAL PUBLIC LICENSE](https://github.com/codewith-uttam/Jarvis-v13?tab=AGPL-3.0-1-ov-file).

For non-commercial use, this product is available for free.

---

## 🧑‍💻 Authors

- [@codewith-uttam](https://github.com/codewith-uttam)
