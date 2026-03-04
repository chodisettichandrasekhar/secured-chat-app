# 🔐 Secured Chat Application

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Security](https://img.shields.io/badge/E2E%20Encrypted-AES--256--GCM-blue?style=for-the-badge)

> A fully end-to-end encrypted real-time chat application built with ECDH P-256 key exchange and AES-256-GCM message encryption. Keys never leave your device — the server is zero-knowledge.

---

## ✨ Features

- 🔐 **End-to-End Encryption** — Every message encrypted with AES-256-GCM before leaving the browser
- 🤝 **Diffie-Hellman Key Exchange** — ECDH P-256 handshake establishes shared secret without transmitting private keys
- 👤 **Friend Request System** — Send, receive and accept friend requests by username
- ⚡ **Real-Time Messaging** — Instant delivery via Socket.io with offline message queuing
- 📱 **Fully Responsive** — Mobile-first design with bottom navigation, works on all screen sizes
- 🔒 **Zero-Knowledge Server** — Server only relays ciphertext, cannot read any messages
- 🗄️ **Persistent Storage** — Supabase (PostgreSQL) backend with in-memory fallback

---

## 🛡️ Security Architecture

```
User A                        Server                        User B
  |                              |                              |
  |-- Generate ECDH Key Pair --> |                              |
  |                              | <-- Generate ECDH Key Pair --|
  |-- Send Public Key ---------->|-- Forward Public Key ------> |
  |  <-----------------------------|<-- Send Public Key ---------|
  |                              |                              |
  | Derive Shared Secret         |                Derive Shared Secret
  | (ECDH + own private key)     |             (ECDH + own private key)
  |                              |                              |
  |====== Both sides independently derive the SAME AES-256-GCM key =======|
  |                              |                              |
  |-- Encrypt(message, key) ---> | (sees only ciphertext) ----> Decrypt(ct, key)
```

**Key properties:**
- Private keys are generated in-browser via `window.crypto.subtle` and never transmitted
- Derived AES key is marked `extractable: false` — even JavaScript cannot read the raw bytes
- Each message uses a unique random 12-byte IV — identical messages produce different ciphertext
- Server compromise exposes zero plaintext

---

## 🚀 Live Demo

> Open `SecuredChatApp.html` directly in your browser — no server needed!

**To test real-time messaging:**
1. Open the file in **two browser tabs**
2. Register two different accounts
3. Add one as a friend
4. Start chatting — messages are encrypted end-to-end between tabs

---

## 🗂️ Project Structure

```
secured-chat-app/
├── SecuredChatApp.html          # Standalone frontend (fully self-contained)
├── backend/
│   ├── server.js                # Express + Socket.io backend
│   ├── package.json
│   └── .env                     # Supabase credentials
├── frontend/
│   ├── src/
│   │   ├── main.tsx             # React entry point
│   │   └── styles.css           # Global styles
│   ├── index.html
│   ├── vite.config.ts
│   └── package.json
└── README.md
```

---

## ⚙️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + TypeScript + Vite |
| Styling | Custom CSS (mobile-first) |
| Real-time | Socket.io |
| Backend | Node.js + Express |
| Database | Supabase (PostgreSQL) |
| Encryption | Web Crypto API — ECDH P-256 + AES-256-GCM |
| Standalone | Vanilla JS + BroadcastChannel API |

---

## 🖥️ Running the Full Stack App Locally

### Prerequisites
- Node.js v18+
- A [Supabase](https://supabase.com) project (optional — app works without it)

### Backend
```bash
cd backend
npm install
# Add your Supabase credentials to .env (optional)
node server.js
# Server starts on http://localhost:4000
```

### Frontend
```bash
cd frontend
npm install
npm run dev
# Opens on http://localhost:5173
```

### Standalone (No Server Needed)
```bash
# Just open the HTML file directly in your browser!
open SecuredChatApp.html
```

---

## 🔑 Environment Variables

Create a `.env` file in the `backend/` directory:

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_PUBLISHABLE_DEFAULT_KEY=your_anon_key
VITE_SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
PORT=4000
```

> The app runs in **memory-only mode** if Supabase credentials are not provided.

---

## 📱 Screenshots

### Login Screen
> Secure authentication with Register/Login toggle

### Chat Interface (Desktop)
> Two-column layout — friends list sidebar + encrypted chat panel + security flow visualizer

### Chat Interface (Mobile)
> Full-screen views with bottom navigation bar, back button, safe-area support

---

## 🔮 Future Improvements

- [ ] **Signal Protocol / Double Ratchet** — Perfect Forward Secrecy per message
- [ ] **Key Verification** — QR code safety number comparison (like Signal)
- [ ] **Group Chats** — Sender Keys architecture
- [ ] **File Sharing** — Client-side encrypted file uploads
- [ ] **Push Notifications** — Web Push API with VAPID keys
- [ ] **Redis Adapter** — Horizontal scaling across multiple server instances
- [ ] **Argon2id** — Proper password hashing for production

---

## 👨‍💻 Author

**Chodisettichandrasekhar**

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/chodisettichandrasekhar)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">Built with 🔐 and ❤️ — because privacy matters</p>
