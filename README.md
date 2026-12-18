# Ori

**An AI friend that remembers you, adapts to you, and can write first.**

Ori is a chat app for the web and Android. It streams replies, remembers what matters about you across chats, understands photos and files, and (in the Android app) can message you first, for example to pick up a conversation you left unfinished.

**[Open Ori](https://ori-002.vercel.app)** · **[Download the Android app](https://github.com/introvert47/ori/releases/latest)**

![Platform](https://img.shields.io/badge/platform-web%20%7C%20Android-ffe600?style=flat-square) ![Backend](https://img.shields.io/badge/backend-Cloudflare%20Workers-f38020?style=flat-square) ![Version](https://img.shields.io/badge/version-1.4-121212?style=flat-square)

---

## Features

**Chat**

* Streaming replies with safe Markdown rendering (code blocks with copy buttons, tables, lists)
* Edit a sent message, regenerate a reply, stop a reply while it is being written
* Photos and files (up to 18 MB per message) understood by the AI
* Voice input on the web, share and copy buttons on replies, chat export
* A home screen with quick starters (Plan, Learn, Write, Talk) and a greeting by name

**Memory**

* Ori learns durable facts about you ("lives in Faisalabad", "studying for an exam") and uses them in later chats
* A Memory Bank where you can see, edit, delete, or pause everything Ori remembers
* Long chats are summarised automatically so Ori keeps the thread without sending the whole history every time
* Works in every language: memory checks do not depend on any English word list

**Ori writes first (Android app)**

* Picks up an unfinished chat, or checks in after a few quiet days
* Only between 09:00 and 21:00 in your own time zone, at most once per day
* Waits longer after an unanswered message and stops after three ignored ones until you open the app
* The lock-screen text never contains the real message
* Opt-in: a one-time permission page after sign-in, a switch in Settings, and a "send me a test notification" button

**Accounts and privacy**

* Sign in with Google, or continue as a guest (guest chat history isn't persisted on the server)
* Delete your account and everything stored with it from Settings
* No ads, no tracking scripts; libraries load with Subresource Integrity on the web and are bundled inside the app

**Polish**

* Five themes (Paper, Midnight, Mint, Lavender, Auto), adjustable text size, Enter-key behaviour
* History grouped by day, with search
* Offline banner, character counter, reduced-motion support
* In-app updates for Android, downloaded from GitHub Releases

---

## How it works

```mermaid
flowchart LR
    subgraph Client
        W[Web app<br/>single index.html]
        A[Android app<br/>Capacitor + native plugin]
    end
    W -->|Firebase ID token| API
    A -->|Firebase ID token| API
    subgraph Cloudflare
        API[Worker<br/>backend.js]
        D1[(D1 database)]
        DO[Durable Object<br/>key rate limiter]
        CRON[Hourly cron]
    end
    API --> D1
    API <--> DO
    CRON --> API
    API -->|primary| GROQ[Groq]
    API -->|files + fallback| GEM[Gemini]
    API -->|push| FCM[Firebase Cloud Messaging]
    FCM --> A
    W & A -.->|sign-in| FB[Firebase Auth]
```

* **Two AI providers, one load balancer.** Text goes to Groq first. Gemini handles photos and files, and takes over when Groq fails. Several API keys per provider rotate automatically (starting at `0` with contiguous indices if your loader expects sequential keys), with per-minute and per-day limits tracked in D1 and spacing enforced by a Durable Object. If a key is rate limited or exhausted, the next one is used.
* **Streaming** is plain Server-Sent Events from the Worker to the page.
* **Stateless Worker.** Everything durable lives in D1 (chats, memory, summaries, usage, push tokens). The only in-memory state is a short token cache.
* **Requests are idempotent.** Every send carries a request id, so a retry after a dropped connection never charges or answers twice, and the client can recover the reply that was already written.
* **Fair limits.** Signed-in users get 40 messages per 5 hours, guests 10, with a daily budget for guests so one busy day cannot use up all the keys. A failed request is refunded.
* **Ori writes first** through an hourly cron trigger: it picks eligible people, asks the AI for one short message based on their memory and chat, saves it into the chat, and sends a notification through Firebase Cloud Messaging.

---

## Tech stack

| Part | Technology |
| --- | --- |
| Web app | One self-contained `index.html` (vanilla JS, CSS variables), `marked` + `DOMPurify`, `highlight.js` |
| Android app | Capacitor, a small custom native plugin (updates, sharing, notification settings), `@capacitor-firebase/authentication`, `@capacitor-firebase/messaging` |
| Backend | Cloudflare Worker, D1 (SQLite), Durable Objects, cron triggers |
| AI | Groq (primary text), Google Gemini (files, fallback, background tasks) |
| Auth | Firebase Authentication (Google and anonymous), verified in the Worker with the Firebase public keys |
| Push | Firebase Cloud Messaging (HTTP v1, service-account signed in the Worker) |

---

## Project structure

```
.
├── backend.js                # the whole Cloudflare Worker
├── web/
│   └── index.html            # the web app (also bundled into the Android app)
├── android/                  # Capacitor Android project + custom native plugin
│   └── app/src/main/java/com/hamza/ori/OriNativePlugin.java
├── scripts/                  # build helpers: bundle web, patch Android, version, sign, release
├── assets/                   # icon and splash sources
├── docs/screenshots/         # images used in this README
└── package.json
```

> Note: If your `main` branch only contains a root `index.html` and `README.md` (for example, after a single-file export), update this tree to match what is committed in the repo.

---

## Run it yourself

### 1. Backend (Cloudflare)

1. Create a **D1 database** and a **Worker** from `backend.js`.

2. Add these **bindings**:

   | Type | Name | Notes |
   | --- | --- | --- |
   | D1 database | `DB` | your database |
   | Durable Object | `RATE_LIMITER` | class `RateLimiter` (exported by `backend.js`) |

3. Add these **variables and secrets**:

   | Name | Example / notes |
   | --- | --- |
   | `FIREBASE_PROJECT_ID` | your Firebase project id |
   | `ALLOWED_ORIGIN` | comma-separated list, e.g. `https://your-site.app,https://localhost` (the second is the Android app) |
   | `GROQ_KEY_0` … `GROQ_KEY_2` | Groq API keys (use contiguous `0`-based indices; more keys = more capacity) |
   | `GEMINI_KEY_0` … `GEMINI_KEY_4` | Gemini API keys (use contiguous `0`-based indices) |
   | `ADMIN_USER`, `ADMIN_PASS` | protect the `/admin` dashboard |
   | `FCM_SERVICE_ACCOUNT` | *optional*: the full JSON of a Firebase service account key, needed only for "Ori writes first" |

4. Add a **cron trigger** `0 * * * *` (every hour) if you use push notifications.

5. Create the core tables once (the Worker creates every other table by itself on the first request; confirm column definitions against `backend.js` before running):

   ```sql
   CREATE TABLE users (uid TEXT PRIMARY KEY, is_guest INTEGER NOT NULL DEFAULT 0, created_at INTEGER NOT NULL, last_seen_at INTEGER NOT NULL);
   CREATE TABLE messages (id INTEGER PRIMARY KEY AUTOINCREMENT, uid TEXT NOT NULL, chat_id TEXT NOT NULL, role TEXT NOT NULL, content TEXT NOT NULL, created_at INTEGER NOT NULL);
   CREATE TABLE sessions (session_id TEXT PRIMARY KEY, uid TEXT NOT NULL, expires_at INTEGER NOT NULL, created_at INTEGER NOT NULL);
   CREATE TABLE memory_facts (id INTEGER PRIMARY KEY AUTOINCREMENT, uid TEXT NOT NULL, fact TEXT NOT NULL, created_at INTEGER NOT NULL);
   CREATE TABLE usage (uid TEXT PRIMARY KEY, window_start INTEGER NOT NULL, message_count INTEGER NOT NULL DEFAULT 0);
   CREATE TABLE provider_key_state (provider TEXT NOT NULL, key_index INTEGER NOT NULL, minute_window INTEGER NOT NULL DEFAULT 0, minute_count INTEGER NOT NULL DEFAULT 0, day_window INTEGER NOT NULL DEFAULT 0, day_count INTEGER NOT NULL DEFAULT 0, PRIMARY KEY (provider, key_index));
   ```

   > This is the minimum the code relies on. If you already run an older Ori database, nothing needs to change.

### 2. Firebase

1. Create a project, enable **Google** and **Anonymous** sign-in.
2. Add your website domain under authorised domains.
3. Put your web config in `web/index.html` (the `firebaseConfig` block).
4. For Android: add an Android app with your signing certificate's SHA-1 and place `google-services.json` in `android/app/`.

### 3. Web

Host `web/index.html` anywhere static (Vercel, Cloudflare Pages, GitHub Pages) and point it at your Worker URL.

### 4. Android

Requirements: Node.js, JDK 17, Android SDK.

```bash
npm install
npm run release -- 1.4      # bundles the web app, syncs Android, signs and builds ori.apk
```

You need a release keystore and `android/keystore.properties` (never commit either). Upload the resulting `ori.apk` to a GitHub release tagged `v1.4`. Confirm your release script and in-app updater both expect the `v` prefix; the app checks that repository for updates and only accepts files from the official release URL.

---

## Design decisions worth knowing

* **Security.** The Worker verifies Firebase tokens itself (signature, issuer, audience, expiry). State-changing requests must come from an allowed origin. Admin access is throttled with basic rate limiting (confirm whether your deployment uses Durable Object or edge rules). Model replies are sanitised with DOMPurify after Markdown rendering (and verify highlighted code blocks are safe), remote images are never auto-loaded, and links open with `noopener`.
* **Privacy by default.** Guest chat records are not stored persistently on the server. Notification text on the lock screen is generic. Deleting an account removes chats, memory, feedback, sessions and notification tokens.
* **Cost control.** Memory extraction runs only on messages long enough to be worth it; summaries are created only for long chats; background tasks use whichever key is free.
* **No framework on purpose.** The web app is one file so it loads fast, works inside the Android WebView, and can be deployed by copying a single file.

---

## Status

Version **1.4** is released. The project is feature-complete and in maintenance mode.

---

## Author

Built by **Hamza Nasir** ([@introvert47](https://github.com/introvert47)).
