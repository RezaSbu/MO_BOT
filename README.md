# Mo_Bot — Gemini Chat Client

Mo_Bot is a browser-based chat application built with **React 19**, **TypeScript**, and **Vite 6**. It calls Google Gemini directly from the client with the `@google/genai` SDK. The app supports text chat, image input, optional Google Search grounding, and local chat sessions.

---

## Features

- **Text chat:** sends prompts to `gemini-2.5-flash` via `ai.models.generateContent`.
- **Image input:** attach an image file (`image/*`); it is sent to Gemini as inline base64 data along with the prompt.
- **Optional Web Search grounding:** the **Web Search** toggle enables the Gemini `googleSearch` tool and displays returned grounding sources below assistant replies.
- **Local chat sessions:** sessions are saved in browser `localStorage` (`chatSessions`); users can create, select, and delete sessions. The first user message becomes the session title (up to 30 characters).

- **Copy response:** assistant messages have a copy-to-clipboard button.
- **Optional voice input:** if the browser exposes the Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`), a microphone button dictates text in `en-US`. Support varies by browser.
- **Keyboard send:** `Enter` sends; `Shift+Enter` adds a newline.

---

## Tech Stack

| Layer | Technology |
|---|---|
| UI | React 19, TypeScript ~5.8 |
| Build tool | Vite 6 |
| Styling | Tailwind CSS via CDN (`index.html`), component classes |
| AI SDK | `@google/genai` (`^1.29.0`) |
| Model | `gemini-2.5-flash` (set in `services/geminiService.ts`) |
| Persistence | Browser `localStorage` |

There is **no backend server**, database, authentication, or server-side API proxy in this repository.

---

## Project Structure

```text
MO_BOT/
├── App.tsx                       # App state, sessions, message sending
├── index.tsx                     # React entry point
├── index.html                    # Tailwind CDN + import map + root element
├── types.ts                      # Message/session TypeScript types
├── components/
│   ├── ChatHistory.tsx           # Session sidebar
│   ├── ChatInput.tsx             # Text, image, mic, and Web Search controls
│   ├── Header.tsx
│   ├── Message.tsx               # Message rendering, copy button, sources
│   └── icons.tsx
├── services/
│   └── geminiService.ts          # Gemini API calls (text, image, search)
├── metadata.json                 # AI Studio metadata (microphone permission)
├── vite.config.ts                # Vite config and env injection
├── package.json
└── tsconfig.json
```

---

## Getting Started

### Prerequisites

- Node.js 18+ and npm
- A Google Gemini API key from [Google AI Studio](https://aistudio.google.com/)

> This repository does not include `package-lock.json`; use `npm install` rather than `npm ci`.

### 1. Install dependencies

```bash
npm install
```

### 2. Configure the API key

Create `.env.local` in the project root:

```env
GEMINI_API_KEY=
```

`vite.config.ts` loads this variable with `loadEnv` and exposes it to the client bundle as `process.env.API_KEY` / `process.env.GEMINI_API_KEY`. The variable name is **`GEMINI_API_KEY`**, not `VITE_GEMINI_API_KEY`. Paste the real key only into your untracked local `.env.local`.

`.env.local` matches the existing `*.local` rule in `.gitignore`; keep it out of version control.

### 3. Run locally

```bash
npm run dev
```

Vite is configured for port `3000`; open `http://localhost:3000`.

### 4. Build and preview

```bash
npm run build
npm run preview
```

---

## Configuration and Security Notes

- **Client-side key exposure:** Vite injects the API key into the browser bundle. Anyone using the deployed app can inspect it. Do not use a server-side secret or an unrestricted key here; use a restricted Gemini API key and monitor usage. For a public production app, move Gemini calls behind a backend proxy (not included in this repository).
- **Environment variable:** `GEMINI_API_KEY` is read from Vite env files such as `.env.local`. Do not commit the key file.
- **Web Search:** disabled by default; only when the toggle is enabled does `geminiService.ts` pass `tools: [{ googleSearch: {} }]`.
- **Data storage:** chat sessions remain in the current browser's `localStorage`; they are not synced to a server.

---

## Known Limitations

- No automated tests and no CI workflow.
- No backend, authentication, rate limiting, or server-side key protection.
- No live demo URL or deployment configuration is included in the repository.
- No package lockfile is committed; dependency versions are resolved from `package.json` ranges.
- Browser speech recognition and clipboard behavior depend on browser support/permissions.
- `index.html` loads Tailwind from a CDN and uses an import map; production builds rely on network access for those runtime dependencies.

---

## License

MIT — see [LICENSE](LICENSE).
