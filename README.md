# Ori

**An AI friend that remembers you, adapts to you, and can write first.**

Ori is a chat app for the web and Android. It streams replies, remembers what matters about you across chats, understands photos and files, and (in the Android app) can message you first, for example to pick up a conversation you left unfinished.

**[Open Ori](https://ori-002.vercel.app)** · **[Download the Android app](https://github.com/introvert47/ori/releases/latest)**

![Platform](https://img.shields.io/badge/platform-web%20%7C%20Android-3D2BE0?style=flat-square) ![Backend](https://img.shields.io/badge/backend-Cloudflare%20Workers-f38020?style=flat-square) ![Version](https://img.shields.io/badge/version-1.6-FFD23F?style=flat-square)

---

## Features

**Chat**

* Streaming replies with safe Markdown rendering (code blocks with copy buttons, tables, lists)
* Edit a sent message, regenerate a reply, stop a reply while it is being written
* Photos and files (up to 18 MB per message) understood by the AI
* Voice input on the web, share and copy buttons on replies, save a chat as a text file
* A home screen with quick starters (Plan, Learn, Write, Talk) and a greeting by name
* Choose how Ori talks to you: Friend, Creative Writer or Concise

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
* Opt-in: a one-time permission page after sign-in and a switch in Settings

**Accounts and privacy**

* Sign in with Google, or continue as a guest (guest chat history isn't persisted on the server)
* Delete your account and everything stored with it from Settings
* No ads, no tracking scripts; libraries load with Subresource Integrity on the web and are bundled inside the app

**Look and feel**

* A redesigned app with a face: Ori peeks up on the home screen, follows your pointer with its eyes, and keeps you company in chat
* Twelve themes (Ori, Paper, Sky, Mint, Lavender, Peach, Rose, Sunset, Dark, Forest, Plum, Black) plus Auto
* Adjustable text size and Enter-key behaviour
* Settings shows how many messages you have left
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

* **Two AI providers, one load balancer.** Text goes to Groq first. Gemini handles photos and files, and takes over when Groq fails. Several API keys per provider rotate automatically, with per-minute and per-day limits tracked in D1 and spacing enforced by a Durable Object. If a key is rate limited or used up, the next one takes its place.
* **Streaming** is plain Server-Sent Events from the Worker to the page.
* **Stateless Worker.** Everything durable lives in D1 (chats, memory, summaries, usage, push tokens). The only in-memory state is a short token cache.
* **Requests are idempotent.** Every send carries a request id, so a retry after a dropped connection never charges or answers twice, and the client can recover the reply that was already written.
* **Fair limits.** Signed-in users get 25 messages per 5 hours, guests 5, with a daily budget for guests so one busy day cannot use up all the keys. A failed request is refunded.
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

## Design decisions worth knowing

* **Security.** The Worker verifies Firebase tokens itself (signature, issuer, audience, expiry). State-changing requests must come from an allowed origin. The admin page is locked after repeated wrong passwords. Model replies are sanitised with DOMPurify after Markdown rendering, remote images are never auto-loaded, and links open with `noopener`.
* **Privacy by default.** Guest chat records are not stored persistently on the server. Notification text on the lock screen is generic. Deleting an account removes chats, memory, feedback, sessions and notification tokens.
* **Cost control.** Memory extraction runs only on messages long enough to be worth it; summaries are created only for long chats; background tasks use whichever key is free.
* **No framework on purpose.** The web app is one file so it loads fast, works inside the Android WebView, and can be deployed by copying a single file.

---

## Status

Version **1.6** is the current release, with a full redesign of the web and Android app.

---

## Author

Built by **Hamza Nasir** ([@introvert47](https://github.com/introvert47)).
