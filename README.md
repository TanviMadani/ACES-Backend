# ACES Backend API

Express.js API for ACES website.

## Setup
1. Create `.env` with:
   ```
   MONGO_URI=your-mongodb-atlas-uri
   PORT=5000
   ```
2. Install and run:
   ```
   npm install
   node server.js
   ```

## Endpoints
- `GET /health` - Health check
- `POST /api/join` - Submit join request
- `POST /api/contact` - Submit contact request

## Deploy on Render
- Root directory: `.` (this repo root)
- Build command: `npm install`
- Start command: `node server.js`
- Environment: `MONGO_URI`, `PORT=5000`
