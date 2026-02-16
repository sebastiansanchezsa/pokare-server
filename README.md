# POKARE Multiplayer Server

WebSocket server for POKARE — Retrowave Poker multiplayer.

## Deploy to Render

1. Connect this repo to [Render.com](https://render.com)
2. Create a **Web Service**
3. Render auto-detects Node.js and runs `node index.js`
4. The server listens on `process.env.PORT` (Render sets this automatically)

## Local Development

```bash
npm install
npm start
# Server runs on port 3001
```

## Tech Stack
- Node.js 18+
- `ws` WebSocket library
- No database required (in-memory rooms)
