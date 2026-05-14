# Postack 📮

A React + TypeScript + Vite frontend for a small bulletin-board / micro-blog system. Built as the companion frontend to my [bbs-webserver](https://github.com/maxweinsteinn/bbs-webserver) FastAPI backend.

Originally built as university coursework for UATX Software Engineering (Spring 2026).

---

## What it does

Postack is a Substack-style feed app. Users pick a username, post short messages (max 500 characters), browse a real-time-ish feed, and interact via heart reactions and @mentions.

**Highlights:**
- **Real-time feed** with 3-second background polling and a sticky "↑ N new posts" banner so content never jumps under the user
- **`@mentions`** rendered as clickable links to user profiles (lookbehind/lookahead regex avoids email false-positives)
- **Optimistic updates** on posting, deleting, and reactions — UI reflects changes instantly with rollback on server failure
- **Honest "not real auth"** UX — the app tells the user there's no password and asks "Is this you?" instead of pretending to authenticate
- **Discord-style sidebar** with deterministic colored avatars per user
- **Infinite scroll** via IntersectionObserver
- **Keyboard shortcut overlay** triggered by `?` or a floating help button
- **Dark theme** with deliberate type, spacing, and color tokens (Substack-orange accents)

---

## Run it locally

You need both the backend and the frontend running.

**Terminal 1 — backend** (clone [bbs-webserver](https://github.com/maxweinsteinn/bbs-webserver)):

```bash
cd bbs-webserver
# set up venv however you do
uvicorn main:app --port 8000
```

**Terminal 2 — frontend** (this repo):

```bash
npm install
npm run dev
```

Open `http://localhost:5173/`.

The backend URL is read from `VITE_API_BASE`, defaulting to `http://localhost:8000`. Set it in `.env` to point at a deployed backend.

---

## Architecture

```
src/
  api/          # typed fetchers (one file per resource)
  hooks/        # React Query wrappers (one hook per resource)
  components/   # shared UI (Layout, PostRow, ComposeForm, ReactionButton, ...)
  pages/        # one folder per route (Feed, Compose, UserProfile, ...)
  lib/          # pure helpers (avatar colors, time formatting, error text)
tests/          # Vitest + React Testing Library
```

**Stack decisions:**

| Concern | Choice | Why |
|---|---|---|
| Data fetching | React Query | Built-in optimistic updates (`useMutation` + `onMutate`/`onError`/`onSettled`) and polling (`refetchInterval`) — both first-class features I'd otherwise hand-roll error-prone state for. |
| Styling | CSS Modules | Built into Vite, scoped automatically, zero extra dependencies. No utility-class soup in the JSX. |
| Routing | `react-router-dom` with flat URLs (`/posts/42`, `/users/alice`) | Mirrors the backend's flat resource model. URLs survive username changes. |
| State persistence | `localStorage` via React Context | The "currently acting as" username persists across refresh and stays in sync across tabs via `storage` events. |
| Race conditions | `AbortController` via React Query's `signal` | The search box cancels in-flight requests when you type fast. |

---

## Testing

```bash
npm test
```

14 tests across 3 files: `@mention` parser, `PostRow` render/interaction, and the `formatRelativeTime` helper.

---

## Build

```bash
npm run build
```

Outputs a static bundle in `dist/` (~92 KB gzipped) suitable for any static host.

---

## License

MIT
