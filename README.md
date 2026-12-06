# TalkSync

A Chrome extension that shows live translated captions on top of a Google Meet call. The idea is that people who don't share a language can follow a meeting without switching to another tool.

## How it works

- The extension (`extension/`) adds a small overlay to the Meet tab. You can drag it around and pick the source and target languages.
- Captions are sent to the backend (`backend/main.py`) over a WebSocket.
- The backend translates them with Gemini, and falls back to Google Translate when Gemini isn't available.
- It keeps a running transcript of the call that you can fetch or clear.

## Running it locally

Backend:

~~~bash
cd backend
pip install -r requirements.txt
# put GEMINI_API_KEY=your-key in a .env file
uvicorn main:app --reload --port 8000
~~~

Extension: open `chrome://extensions`, turn on Developer mode, click **Load unpacked** and choose the `extension` folder. Then join a Meet call and open TalkSync from the toolbar.

## Stack

FastAPI, WebSockets, Gemini API, Google Translate, Chrome extension (Manifest V3), plain JavaScript.
