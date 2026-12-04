<div align="center">

<img src="assets/banner.svg" alt="DersLoop — Stop scrolling. Start learning." width="100%" />

# DersLoop

**Turn course notes into bite-sized lessons, swipeable cards and listenable reviews.**

![Next.js](https://img.shields.io/badge/Next.js-15-151521?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-19-20232a?style=flat-square&logo=react)
![Electron](https://img.shields.io/badge/Electron-35-232c3c?style=flat-square&logo=electron)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169e1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-6-2d3748?style=flat-square&logo=prisma)
![Status](https://img.shields.io/badge/Status-MVP-a78bfa?style=flat-square)

[Overview](#overview) · [Features](#features) · [Quick start](#quick-start) · [AI configuration](#ai-configuration) · [Architecture](#architecture) · [Türkçe](#türkçe)

</div>

---

## Overview

Studying from a long document can feel overwhelming. DersLoop explores a different approach: take course notes and turn them into a sequence of short, focused learning cards and a podcast-style review. Its interface is built around familiar vertical swipe gestures rather than a traditional document viewer.

Built for students, the project combines a responsive Turkish-language web experience, an Electron desktop wrapper and an optional AI generation pipeline in one TypeScript monorepo.

> [!IMPORTANT]
> DersLoop is an MVP intended for local development and evaluation. The banner illustrates the product concept; it is not an application screenshot. Learning cards are text-based, not generated video files. No public hosted demo or verified production release is claimed.

## The learning loop

![Upload notes, generate content, swipe through cards, listen to reviews](assets/workflow.svg)

1. Register or sign in to your local instance.
2. Upload a course document with a title and optional description/category.
3. Extract text and generate a lesson summary, short cards and a podcast script.
4. Swipe between cards, bookmark useful concepts and listen using browser speech synthesis.
5. Return to the dashboard or saved cards for review.

## Features

![DersLoop feature overview](assets/features.svg)

| Capability | Current implementation |
| --- | --- |
| Document uploads | PDF, TXT, DOCX, PPTX, DOC and PPT extensions accepted by the upload endpoint |
| Text extraction | PDF via `pdf-parse`; UTF-8 TXT. Word and PowerPoint formats use placeholder text in this MVP. |
| Lesson generation | Summary, key points, learning cards and podcast script; OpenAI or mock content |
| Learning feed | Vertical gestures, animated transitions and estimated 15–40 second card durations |
| Saved cards | Bookmark and revisit cards through the saved library |
| Podcast | Turkish browser speech synthesis; no server-generated audio file |
| Accounts | Registration, login and JWT-based sessions |
| Administration | Users, lessons, files, AI logs and prompt settings |
| Cross-platform | Responsive web UI, web app manifest and Electron wrapper; macOS/Windows build configuration |

The PWA manifest is present, but offline support is not implemented or verified. Share and podcast skip controls in the current UI are placeholders.

## Quick start

### Option A — Local development (recommended)

**Requirements:** Node.js 20 or later recommended (repository engine declares 18+), npm, and PostgreSQL 16. Docker Compose can provide the database.

```bash
git clone https://github.com/mwerrtt/dersloop.git
cd dersloop
npm ci
cp .env.example .env
```

Start the local database using the repository's Compose service:

```bash
docker compose up -d postgres
```

For a local PostgreSQL installation instead, provision the database and configure `DATABASE_URL` yourself. Use a unique JWT secret in `.env` and set `NEXT_PUBLIC_APP_URL=http://localhost:3001`. Start in `AI_PROVIDER=mock` mode; no API key is needed.

The workspace scripts run from their package directories. Make the configuration available to both the database and web workspaces (do not commit these files):

```bash
cp .env packages/database/.env
cp .env apps/web/.env.local
npm run db:push
npm run db:seed
npm run dev
```

Open **[http://localhost:3001](http://localhost:3001)**.

For local admin access, the demo seed in [`packages/database/prisma/seed.ts`](packages/database/prisma/seed.ts) defines a sample administrator. Replace that default before using a shared or public environment.

### Option B — Docker Compose

```bash
git clone https://github.com/mwerrtt/dersloop.git
cd dersloop
docker compose up --build
```

The Compose configuration maps host port **3001** to container port 3000. PostgreSQL uses host port 5432. It explicitly selects mock AI mode. The entrypoint attempts Prisma migrations; it does not automatically run the admin/prompt seed. For seed data, use the local workspace commands against the running database.

> [!WARNING]
> The Docker workflow is documented from source and has not been executed for this README. The supplied Compose environment contains development-only secrets and published ports; do not expose it publicly. The entrypoint also suppresses migration failures, so check logs and schema readiness if startup fails.

### Desktop application

Keep the web server running. In a second terminal at the repository root:

```bash
npm run dev:desktop
```

The Electron shell opens `http://localhost:3001` by default. Override the URL with `DERSLOOP_URL` if necessary. It is a wrapper, not a self-contained offline backend.

Build targets configured in the desktop workspace:

```bash
npm run build:desktop --workspace=apps/desktop
# Or choose a platform:
npm run build:mac --workspace=apps/desktop
npm run build:win --workspace=apps/desktop
```

Platform-specific build requirements apply. Installers and signing/notarization have not been verified.

## AI configuration

| Setting | Purpose |
| --- | --- |
| `AI_PROVIDER=mock` | Default, keyless demonstration using templates and sample content |
| `AI_PROVIDER=openai` | Request AI-generated content via OpenAI |
| `OPENAI_API_KEY` | Server-side key for real generation |
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Session signing secret; use a strong unique value |
| `NEXT_PUBLIC_APP_URL` | Web application base URL |

To enable real generation locally, update the web workspace environment file and restart the server:

```dotenv
AI_PROVIDER=openai
OPENAI_API_KEY=your_server_side_key
```

The provider implementation requests `gpt-4o-mini` and expects structured JSON for the lesson title, summary, cards and podcast. Missing keys, failed requests and malformed responses can trigger mock fallback. Check logs and validate generated material against the original notes. A Gemini environment variable exists in the example file but Gemini generation is not implemented in the reviewed provider.

When using Docker, modify its service environment or supply an appropriate Compose override; changing only the root `.env` does not replace the explicitly configured `AI_PROVIDER: mock`.

## Architecture

![DersLoop architecture overview](assets/architecture.svg)

```mermaid
flowchart LR
    U[Student] --> W[Next.js web application]
    E[Electron shell] --> W
    W --> A[Route handlers]
    A --> F[Local uploaded files]
    A --> X[Text extraction]
    X --> G[OpenAI or mock generator]
    G --> A
    A --> P[Prisma]
    P --> D[(PostgreSQL)]
    W --> S[Browser speech synthesis]
```

The upload route stores the submitted file, extracts text, generates learning content and persists the lesson, cards and podcast script. The authenticated API also serves courses, saved cards and administration. Shared types and the database client live in separate npm workspaces.

### Repository map

```text
dersloop/
├── apps/
│   ├── web/                 # Next.js UI, API routes and AI pipeline
│   │   ├── src/app/         # Public, learner and admin pages
│   │   ├── src/components/  # Navigation and shared UI
│   │   ├── src/lib/         # Auth, extraction, AI providers
│   │   └── public/          # Icons and web app manifest
│   └── desktop/             # Electron main process and preload
├── packages/
│   ├── database/            # Prisma client, schema, migrations and seed
│   └── shared/              # Shared types
├── Dockerfile
├── docker-compose.yml
└── .env.example
```

### Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS 3, Framer Motion |
| Backend | Next.js Route Handlers, Zod |
| Database | PostgreSQL 16, Prisma 6 |
| Authentication | jose JWT, HTTP-only cookies, bcryptjs |
| Documents | pdf-parse, Node.js file system |
| Desktop | Electron 35, Electron Builder |
| Infrastructure | Docker Compose, npm workspaces |

### Main routes

| Route | Purpose |
| --- | --- |
| `/app/dashboard` | Course library |
| `/app/upload` | Upload and generate learning material |
| `/app/feed/[lessonId]` | Swipeable card feed |
| `/app/podcast/[lessonId]` | Podcast script and browser narration |
| `/app/saved` | Bookmarked cards |
| `/admin` | Administration dashboard |
| `/api/upload` | Authenticated upload and content generation |
| `/api/ai/generate` | Generate learning content for a course |
| `/api/courses` | Course operations |
| `/api/cards/[id]/save` | Save or unsave a card |

## Development and verification

```bash
npm run db:generate
npm run build
```

The repository does not currently declare a root automated test suite or include a CI workflow. Build commands, desktop packaging and end-to-end flows were not run for this documentation revision.

## Privacy and limitations

- Use non-sensitive sample notes. Uploaded files and extracted text are stored locally by the application and database. Real AI mode sends text to the external provider.
- Mock content may be generic and is not a substitute for reading the source material. AI-generated lessons can be inaccurate.
- Replace default secrets and seeded credentials before any public deployment; review authentication, upload limits, storage, rate limiting and dependency security.
- Full Office document extraction, actual video/audio generation, offline operation and production deployment are not claimed.

## Roadmap ideas

These are suggested future improvements, not committed release dates:

- [ ] Full DOCX/PPTX text extraction and improved file validation
- [ ] Clear AI/mock status indicators and generation error recovery
- [ ] Automated tests and reproducible Docker setup
- [ ] Review quizzes and spaced repetition
- [ ] Improved podcast playback, accessibility and offline behavior
- [ ] Production hardening and verified desktop packages

## Feedback

Report bugs or suggest improvements in [GitHub Issues](https://github.com/mwerrtt/dersloop/issues). Include steps to reproduce, environment details and sanitized sample data. Never share private notes, API keys or session tokens.

The previous README mentioned MIT; a standalone license file was not present at review time. Confirm the intended license with the repository owner before redistribution.

---

## Türkçe

**Kaydır, öğren, geç.** DersLoop, ders notlarını kısa öğrenme kartlarına, özetlere ve podcast metinlerine dönüştürmeyi amaçlayan Türkçe öncelikli bir eğitim teknolojisi projesidir. Uzun notlar yerine dikey kaydırmalı kartlarla tek bir kavrama odaklanabilir, önemli kartları kaydedebilir ve tarayıcı ses senteziyle tekrar yapabilirsin.

Proje Next.js, TypeScript, PostgreSQL ve Prisma üzerine kurulmuştur. Electron masaüstü uygulaması çalışan web sunucusunu açar. Varsayılan mock modu API anahtarı gerektirmez; gerçek OpenAI üretimi isteğe bağlıdır.

**Başlangıç:** Node.js 20+, npm ve PostgreSQL ile yukarıdaki [kurulum adımlarını](#quick-start) uygula. Web uygulaması `http://localhost:3001` adresindedir.

**Mevcut sınırlar:** PDF ve TXT metin çıkarımı mevcut; DOCX/PPTX için örnek içerik kullanılır. Kartlar video dosyası değildir, podcast tarayıcı ses senteziyle okunur. Proje MVP aşamasındadır ve canlı ortam güvenliği doğrulanmamıştır.

---

<div align="center">

**Less scrolling. More understanding.**

Developed by [mwerrtt](https://github.com/mwerrtt)

</div>
