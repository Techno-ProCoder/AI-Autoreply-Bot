# AI Chat Auto-Reply Bot

An automated desktop chat responder built in Python that reads incoming messages from the screen, verifies the sender, and sends context-aware, persona-styled replies using OpenAI's GPT API.

## Features
- **GUI & Clipboard Automation:** Uses `PyAutoGUI` and `pyperclip` to select, copy, paste, and send messages directly in a desktop/browser chat window.
- **Sender Verification:** Parses chat timestamps and sender names to trigger replies only when a specific target sender sends the latest message.
- **Persona-Driven AI Responses:** Integrates OpenAI's `gpt-3.5-turbo` with custom system prompts to generate natural, bilingual (English/Hindi) conversational replies based on chat history.
- **Screen Coordinate Calibration:** Includes a helper utility (`01_get_cursor.py`) to map exact screen coordinates for different display resolutions.

## Tech Stack
- **Language:** Python
- **APIs:** OpenAI API (`gpt-3.5-turbo`)
- **Libraries:** `PyAutoGUI`, `pyperclip`, `time`
