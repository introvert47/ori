# Ori

A Neo-Brutalist daily AI companion that remembers, adapts, and has opinions — built by **Hamza Nasir**.

**Live App:** [ori-002.vercel.app](https://ori-002.vercel.app/)

---

## Features

- **Conversational AI Companion:** Adapts to your tone and language (English, Urdu, and Roman Urdu code-switching) with selectable personas (*Default*, *Creative Writer*, *Concise & Direct*).
- **Persistent Memory Bank:** Learns relevant context across conversations and lets you view or delete individual memories in **Settings → Memory Bank**.
- **Smart Real-Time Search:** Automatically routes time-sensitive queries (news, weather, prices, scores, current roles) to live web search while keeping regular chats fast.
- **Guest Mode & Google Upgrade:** Start chatting right away as a Guest (10 messages / 5 hours stored locally), or sign in with Google (40 messages / 5 hours) to sync history and automatically import your guest chats.
- **4 Neo-Brutalist Themes:** Switch between **Paper**, **Midnight**, **Mint**, and **Lavender** in Settings.
- **Rich Chat Controls:**
  - Streaming responses with **Stop Generation** and **Regenerate**
  - **Text-to-Speech** (`Play` / `Stop`) and **Voice Input** (speech-to-text)
  - **Chat Search** in the sidebar, **Export Chat** (`.txt`), and **Image/File Attachments** (Google sign-in)
- **Security & Rate Limiting:** Firebase Auth + HttpOnly session cookies, DOMPurify HTML sanitization, and distributed per-key rate limiting via Cloudflare Durable Objects.

---

## Tech Stack

- **Frontend:** Vanilla HTML/CSS/JavaScript, [Marked](https://marked.js.org/), [DOMPurify](https://github.com/cure53/DOMPurify), Firebase Authentication (hosted on Vercel)
- **Backend:** Cloudflare Workers, Cloudflare D1 (SQLite), Cloudflare Durable Objects
- **AI Providers:** Groq & Google Gemini (with Search Grounding & multi-key rotation)

---

## Usage Limits

| Mode | Limit (per 5 hours) | Persistence |
| --- | --- | --- |
| Guest | 10 messages | Local browser storage (auto-imported on Google sign-in) |
| Google Sign-In | 40 messages | Cloud database + Memory Bank + File uploads |

---

## Contributing & Issues

Found a bug or want to contribute? Reach out at **hn3156359@gmail.com**.
