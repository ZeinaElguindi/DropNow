# DropNow 💬

A real-time peer-to-peer messaging application. Create or join chat rooms instantly with just a room ID — no sign-up required.

## ✨ Features

- **Instant Rooms** — Enter any room ID to start chatting immediately
- **Real-time Messaging** — Messages are delivered instantly via WebSockets
- **No Authentication** — Jump straight into conversations
- **Connection Status** — Live indicator shows your connection state
- **Modern UI** — Clean, responsive design with dark mode support

## 🛠️ Tech Stack

**Frontend**
- Next.js 16
- React
- TailwindCSS
- shadcn/ui

**Backend**
- Python
- FastAPI
- WebSockets

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- Python 3.12+
- Docker (optional)

### Frontend Setup

```bash
cd client
npm install
npm run dev
```

The frontend will be available at `http://localhost:3000`.

### Backend Setup

**Option 1: Local**

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

**Option 2: Docker**

```bash
cd backend
docker build -t dropnow-backend .
docker run -p 8000:8000 dropnow-backend
```

The backend will be available at `http://localhost:8000`.

## 📖 Usage

1. Open `http://localhost:3000`
2. Enter a room ID (e.g., "my-room")
3. Click "Join Room"
4. Share the room ID with others to chat together

## 📁 Project Structure

```
├── client/                 # Next.js frontend
│   ├── src/
│   │   ├── app/
│   │   │   ├── page.tsx           # Homepage
│   │   │   └── room/[roomid]/     # Chat room page
│   │   └── components/ui/         # shadcn components
│   └── package.json
│
└── backend/                # FastAPI backend
    ├── main.py             # WebSocket server
    ├── requirements.txt
    └── Dockerfile
```

## 🔌 API

### WebSocket Endpoint

```
ws://localhost:8000/ws/{room_id}
```

Connect to a room by providing the room ID. Messages sent are broadcast to all other clients in the same room.

**Message Format (JSON)**:
```json
{
  "id": "uuid",
  "text": "Hello!",
  "timestamp": "2024-01-19T12:00:00.000Z"
}
```

## 📄 License

MIT
