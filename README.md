# Drug Safety Alerts: Frontend

A multilingual web app that shows drug and food interaction warnings from a prescription, for patients and for doctors.
Built in a 24-hour hackathon by a team of 3, placed in the top 30. I built the frontend.

## Screenshots

| English | Hindi | Doctor view |
|---|---|---|
| ![English](english.png) | ![Hindi](hindi.png) | ![Doctor view](doctor.png) |

Also available in [Bengali](bengali.png) and [Marathi](marathi.png).

## Features
- Patient alerts in English, Hindi, Bengali and Marathi, with voice
- Doctor view: interactions sorted by severity, with alternatives marked "for clinician review"
- Confirmation step: unclear medicine names are never guessed silently
- Voice assistant: speak medicine names in your language
- Disclaimer shown on every screen

## Tech
HTML, CSS, JavaScript (no framework), Web Speech API, `fetch()`.
Bengali and Marathi voice: a small FastAPI server (`tts_server.py`) using edge-tts, with a gTTS fallback and a
**Live demo (sample data):**
https://vicky18roy.github.io/drug-safety-frontend/
