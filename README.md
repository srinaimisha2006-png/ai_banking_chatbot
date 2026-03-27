# AI Banking ChatBot

A voice-enabled chatbot that provides banking support with time-based greetings and comprehensive banking knowledge.

## Features

### 🎙️ Voice I/O
- **Browser-based speech recognition** (Web Speech API) for real-time speech-to-text
- **Server-side fallback STT** using Vosk for offline speech recognition
- **Text-to-speech (TTS)** via browser SpeechSynthesis API or server-side pyttsx3

### ⏰ Time-Based Greetings
- **Dynamic greetings** that change based on the current time:
  - Morning (5 AM - 12 PM): "Good morning! How can I help you with your banking today?"
  - Afternoon (12 PM - 5 PM): "Good afternoon! What banking question can I answer for you?"
  - Evening (5 PM - 9 PM): "Good evening! How can I assist you?"
  - Night (9 PM - 5 AM): "It's a bit late, but I'm still here! How can I help with your banking needs?"

### 💰 Banking Knowledge
The chatbot answers questions in two ways:

1. **Dataset-based answers** (from `dataset.json`)
   - Exact matches and fuzzy matching for FAQ entries
   - ~46 common banking questions with curated answers
   - Highest confidence (when score ≥ 0.7)

2. **General banking knowledge** (broader coverage)
   - Keyword-based answers for topics: accounts, cards, transfers, loans, interest, fees, security, investments, bills, deposits, withdrawals, rates, limits, fraud, payments
   - Fallback for any banking-related question
   - Helps blind and normal users alike with accessible responses

### ♿ Accessibility
- **Voice input for blind users** — speak questions naturally
- **Voice output** — responses read aloud via TTS
- **Text input/output** — also available for all users
- **Keyboard-friendly UI** — press Enter to send, Shift+Enter for new line

---

## Setup & Installation

### 1. Install Dependencies
```bash
pip install -r ai_banking_chatbot/requirements.txt
```

On Windows, if PyAudio fails to install:
```bash
pipwin install pyaudio
pip install -r ai_banking_chatbot/requirements.txt
```

### 2. Run the Server
```bash
python -m ai_banking_chatbot.server
```

The server will start on `http://127.0.0.1:5000/`

### 3. Open in Browser
Visit `http://127.0.0.1:5000/` in your web browser.

---

## Usage

### Text Chat
1. Type your banking question in the input box
2. Press **Enter** to send
3. The bot responds with an answer and confidence score

### Voice Chat
1. Click the **🎙️ Voice** button to start recording
2. Speak your banking question clearly
3. Click **⏹️ Stop** when done speaking
4. The bot transcribes and responds

### Text-to-Speech
- Toggle **🔊 TTS** button to enable/disable voice responses
- If browser TTS is unavailable, click **🔈 Play (server)** to use server TTS

### Examples
- "How do I open a savings account?"
- "What are ATM withdrawal limits?"
- "Tell me about your investment options"
- "How to report fraud?"
- "What are credit card fees?"

---

## API Endpoints

### GET `/api/greeting`
Returns a time-based greeting.
```json
{
  "greeting": "Good afternoon! What banking question can I answer for you?"
}
```

### GET `/api/dataset`
Returns the FAQ dataset (46 Q&A pairs).
```json
[
  {"question": "hello", "answer": "Hello! How can I help..."},
  ...
]
```

### POST `/api/chat`
Send a question and get an answer.
**Request:**
```json
{"message": "how to open a savings account?"}
```
**Response:**
```json
{
  "answer": "To open a savings account, bring a valid ID...",
  "score": 1.0,
  "question": "how to open a savings account?"
}
```

### GET `/api/tts` (POST)
Generate speech from text (server-side TTS).
**Request:**
```json
{"text": "Hello! How can I help you?"}
```
**Response:** 
WAV audio file (audio/wav)

### POST `/api/stt`
Transcribe audio (server-side STT via Vosk).
**Request:**
Raw WAV audio bytes
**Response:**
```json
{"text": "how to open a savings account"}
```

---

## Architecture

```
ai_banking_chatbot/
├── server.py              # HTTP server, REST API endpoints
├── chatbot.py             # Chat logic, greeter, banking KB
├── index.html             # Web UI with voice support
├── dataset.json           # FAQ dataset (46 entries)
├── models/                # Vosk speech recognition model
│   └── vosk-model-small-en-us-0.15/
├── requirements.txt       # Python dependencies
└── tools/                 # Testing utilities
    ├── check_server.py    # Test dataset & chat endpoints
    ├── smoke_test.py      # Basic smoke tests
    └── ...
```

### Key Technologies
- **Backend:** Python 3.11, built-in HTTP server with threading
- **Frontend:** Vanilla JavaScript, Web Speech API, Web Audio API
- **Speech Recognition:** Web Speech API (browser) + Vosk (server)
- **Text-to-Speech:** SpeechSynthesis API (browser) + pyttsx3 (server)
- **Matching:** SequenceMatcher similarity for fuzzy Q&A lookup

---

## Testing

Run the included test script:
```bash
python test_features.py
```

This tests:
- ✓ Time-based greeting endpoint
- ✓ General banking Q&A
- ✓ Voice endpoints (if configured)

Manual testing:
1. Visit http://127.0.0.1:5000/
2. Try asking: "how do I invest money?"
3. Listen to the time-based greeting
4. Toggle voice and TTS buttons
5. Test microphone (if supported)

---

## Troubleshooting

### Server won't start
- **Port 5000 in use:** Kill other processes: `taskkill /PID <PID> /F`
- **Import errors:** Reinstall dependencies: `pip install -r ai_banking_chatbot/requirements.txt`

### Voice not working
- **Browser doesn't support Web Speech API:** Use server STT instead (click Voice button)
- **Microphone not found:** Check browser permissions and device
- **Server STT not available:** Ensure `vosk` and model are installed

### Answers not helpful
- **Not in dataset?** Check general banking KB in `chatbot.py`
- **Low confidence score?** Rephrase the question more clearly
- **Want new FAQs?** Add entries to `dataset.json` and reload

---

## Customization

### Add New FAQ
Edit `ai_banking_chatbot/dataset.json`:
```json
[
  {"question": "your question here?", "answer": "your answer here"},
  ...
]
```

### Add General Banking Topics
Edit `chatbot.py`, expand `GENERAL_BANKING_KB` dictionary:
```python
GENERAL_BANKING_KB = {
    'your_keyword': 'Your detailed answer here...',
    ...
}
```

### Change Server Port
Edit `server.py`:
```python
PORT = 5000  # Change this
```

---

## Built For Accessibility

This chatbot is designed to be helpful for:
- **Blind users** — Voice input/output with accessible UI
- **Low-vision users** — High-contrast dark/light themes
- **Motor disability users** — Keyboard shortcuts and voice control
- **All users** — Text, voice, or hybrid interaction modes

---

## License
MIT License. See LICENSE file for details.

---

## Support
For issues or feature requests, contact banking-chatbot@example.com or visit your nearest branch.
