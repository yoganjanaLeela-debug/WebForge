# Web Forge - Groq Connected

This package contains:

- `frontend/index.html` - Web Forge frontend connected to the backend.
- `backend/server.js` - Express backend using only Groq API.

## 1. Add your Groq key

Open:

```text
backend/.env
```

Replace:

```env
GROQ_API_KEY=your_groq_api_key_here
```

with your real Groq API key.

## 2. Start backend

```cmd
cd backend
npm install
node server.js
```

Expected output:

```text
Groq backend running on port 3001
```

## 3. Open frontend

Open:

```text
frontend/index.html
```

The frontend calls:

```text
http://localhost:3001/api/prompt
```

## 4. CMD test

```cmd
curl -X POST http://localhost:3001/api/prompt ^
-H "Content-Type: application/json" ^
-d "{\"prompt\":\"Hello Web Forge\"}"
```

## Deploy

### Render backend
Build command:

```text
npm install
```

Start command:

```text
node server.js
```

Environment variables:

```env
NODE_ENV=production
PORT=10000
CLIENT_ORIGIN=https://your-vercel-site.vercel.app
API_RATE_LIMIT=120
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=llama-3.3-70b-versatile
```

### Vercel frontend

Before deploying frontend, change this line inside `frontend/index.html`:

```js
window.WEB_FORGE_API_URL = "https://your-render-backend.onrender.com";
```

or edit the existing default backend URL from localhost to your Render URL.
