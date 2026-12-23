# My Local AI (mobile)

An AI chat app that installs on a phone's home screen from the browser. It is a progressive web app (PWA) made with HTML, CSS and JavaScript.

## Features

- Chat with AI models from Pollinations (no key needed), Groq, OpenRouter or Google Gemini
- Real photos from Wikipedia and Wikimedia Commons, labelled separately from AI-generated images
- Voice typing, live voice chat and reading replies aloud
- Response styles, saved memory and three themes

## Install

See [HOW_TO_INSTALL_ON_PHONE.txt](HOW_TO_INSTALL_ON_PHONE.txt).

## Privacy

Chats, settings and API keys are saved in the phone's browser storage. Messages are sent to the AI provider you choose so it can reply. Never put an API key in this repository.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app |
| `manifest.webmanifest` | App name and icons for installing |
| `sw.js` | Service worker, which lets the app open offline |
| `icons/` | App icons |
