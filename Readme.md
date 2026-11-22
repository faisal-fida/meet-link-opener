# meet-link-opener

Chrome extension plus a small FastAPI WebSocket server that opens a meeting link in a new browser tab when someone presses a button.

## Features

- WebSocket relay (`/ws`) that forwards every received message to all other connected clients.
- Extension popup with an "Open Meet Link" button that sends the message `openMeet`.
- Background service worker that listens on the same WebSocket and opens the meeting URL in a new tab when it receives `openMeet`.

## Tech stack

Python, FastAPI, uvicorn, Chrome Extension (Manifest V3), JavaScript WebSocket API.

## Structure

```
Server/main.py       FastAPI WebSocket relay
Extension/           manifest.json, background.js, popup.html/js, content.js, styles.css, icon.png
```

## Setup and run

Requires Python 3.8+ and a Chromium-based browser.

```
pip install fastapi uvicorn
uvicorn Server.main:app --port 8000
```

1. Edit `MEET_URL` in `Extension/background.js` to your own meeting link.
2. Open `chrome://extensions`, enable Developer mode, choose "Load unpacked" and select the `Extension` folder.

The server must listen on `localhost:8000` because that address is hard-coded in the extension.

## Usage

Start the server, click the extension icon, press "Open Meet Link". Every extension instance connected to the server (including your own background worker) opens the meeting tab.

## Status and limitations

- Early prototype. The server has no authentication and allows all origins; run it locally only.
- The popup's `Ctrl+Shift+Y` shortcut is declared in the manifest, but the listener lives in `popup.js`, which only runs while the popup is open, so the shortcut does not work.
- `content.js` is not registered in the manifest and is unused.
- The service worker may be suspended by Chrome, which closes its WebSocket and stops it receiving messages. There is no reconnect logic.
- The server relays to other clients only, so the popup's own socket does not receive the message.
