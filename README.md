# AgeWell AI — Intelligent Daily Companion for Senior Citizens

**Remind. Protect. Calm. Guide.**

AgeWell AI is a Gemini-powered Tamil voice companion for senior citizens, built at Hack-to-Win, SSN College of Engineering.

## Problem
Aged people forget daily tasks, face confusion with devices, receive scam SMS/WhatsApp messages, and may feel lonely when family is not nearby. Existing apps only send notifications or text replies.

## Solution
- **Voice Companion** — elders speak in Tamil/English, AI replies in voice with the same text on screen, continuous conversation.
- **Reminders** — create by voice, alert at the right time, say "done" to delete.
- **Scam Protection** — screenshot or message check, risk warning explained in Tamil voice.
- **Photo Guide** — show any object in camera, ask by voice, get explained steps in Tamil voice and bullet points.

## Tech Stack
Flask, Gemini API, HTML, CSS, JavaScript, SQLite, Browser Speech Recognition & Synthesis.

## Run Locally (Windows PowerShell)
```powershell
py -m pip install -r requirements.txt
copy .env.example .env
# add your GEMINI_API_KEY in .env
py -m flask --app app run --host=0.0.0.0 --port=5000
```
Open (https://sensor-intensity-projects-admission.trycloudflare.com)

## Team
Joshitha, Kowshika, Deju

## Safety
AI warnings are helpful guidance, not a guarantee. Never share OTP/PIN. Cyber fraud helpline: 1930. Emergency: 112.
