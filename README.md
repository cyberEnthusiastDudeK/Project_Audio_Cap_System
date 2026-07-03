# Audio Caption Management System (ACMS)

> **Production-ready** audio upload, transcription, and synchronized caption management system.
> Built per SRS v1.0 (June 2026).

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Vercel (Edge/Serverless)              │
│  ┌──────────────────────────────────────────────────┐   │
│  │          Next.js 14 App Router (TypeScript)      │   │
│  │  /dashboard  /audio/[id]  /search                │   │
│  │  API Routes: /api/audio /api/transcripts         │   │
│  └──────────────────────────────────────────────────┘   │
└──────────────────────────┬──────────────────────────────┘
                           │
             ┌─────────────┼─────────────┐
             ▼             ▼             ▼
    ┌──────────────┐ ┌──────────┐ ┌──────────────┐
    │ Supabase DB  │ │ Supabase │ │ Render.com   │
    │ PostgreSQL15 │ │ Storage  │ │ FastAPI      │
    │ + Prisma 5   │ │ (audio)  │ │ Whisper Svc  │
    └──────────────┘ └──────────┘ └──────────────┘
```

---

## Quick Start

### Prerequisites

- Node.js 20+
- Python 3.11+
- Docker + Docker Compose (for local full-stack)
- Supabase account
- Upstash account (rate limiting)

### 1. Clone & Install

```bash
git clone <repo-url>
cd Audio_Caption_Management_System

# Next.js web app
cd web && npm install

# Python Whisper service
cd ../whisper-service && pip install -r requirements.txt
```

### 2. Configure Environment

```bash
cp .env.example web/.env.local
# Fill in all values in web/.env.local
```

### 3. Database Setup

```bash
cd web

# Push schema to Supabase
npx prisma db push

# Or run migration SQL directly in Supabase SQL Editor:
# prisma/migrations/0001_initial/migration.sql
```

### 4. Start Development

```bash
# Terminal 1: Next.js
cd web && npm run dev

# Terminal 2: Whisper service
cd whisper-service && uvicorn app.main:app --reload
```

### 5. Docker (Full Stack)

```bash
cp .env.example .env
# Fill in Supabase credentials
docker-compose up --build
```

---

## Environment Variables

See [.env.example](.env.example) for all required variables.

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | Supabase PostgreSQL connection pool URL |
| `DIRECT_URL` | Supabase PostgreSQL direct URL (for migrations) |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Service role key (server-side only) |
| `SUPABASE_STORAGE_BUCKET` | Private storage bucket name |
| `WHISPER_SERVICE_URL` | URL of the Python Whisper service |
| `WHISPER_WEBHOOK_SECRET` | Shared secret for webhook validation |
| `WHISPER_MODEL_SIZE` | Whisper model: `tiny`, `base`, `small`, `medium`, `large-v3` |
| `UPSTASH_REDIS_REST_URL` | Upstash Redis for rate limiting |
| `UPSTASH_REDIS_REST_TOKEN` | Upstash Redis token |
| `NEXTAUTH_SECRET` | NextAuth.js secret (32 random bytes) |

---

## Supabase Setup

1. Create a new Supabase project
2. Run `prisma/migrations/0001_initial/migration.sql` in the **SQL Editor**
3. Create a **private** storage bucket named `acms-audio`
4. Copy connection strings to `.env.local`

---

## Deployment

### Next.js → Vercel

```bash
cd web
npx vercel --prod
```

Set all environment variables in Vercel project settings.

### Whisper Service → Render

1. Push this repo to GitHub
2. Create a new **Web Service** on Render from the `whisper-service/` directory
3. Select **Docker** runtime
4. Configure environment variables from `.env.example`
5. Or use `render.yaml` for IaC deployment

---

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/audio` | Upload audio file |
| `GET` | `/api/audio` | List audio files (paginated) |
| `GET` | `/api/audio/:id` | Get audio + transcript (polling endpoint) |
| `PATCH` | `/api/audio/:id` | Update filename, description, tags |
| `DELETE` | `/api/audio/:id` | Soft delete |
| `PATCH` | `/api/audio/:id/confirm` | Confirm upload complete |
| `POST` | `/api/audio/:id/reprocess` | Requeue for transcription |
| `GET` | `/api/transcripts/:audioId` | Get transcript + segments |
| `PATCH` | `/api/transcripts/segments/:id` | Inline edit segment |
| `DELETE` | `/api/transcripts/:audioId` | Soft delete transcript |
| `GET` | `/api/search` | Full-text + filter search |
| `POST` | `/api/internal/transcripts/:id` | Webhook from Whisper service |

---

## Security

- **File validation**: MIME type + magic bytes (`file-type` package)
- **Storage**: Private Supabase bucket, signed URLs (1-hour expiry)
- **Rate limiting**: 20 uploads/IP/hour (Upstash)
- **Validation**: Zod strict schemas on all inputs
- **CORS**: Application origin only (no wildcards in production)
- **Webhook**: `x-webhook-secret` header validation

---

## Testing

```bash
# Unit + Integration tests
cd web && npx vitest run

# E2E tests
cd web && npx playwright test

# Python tests
cd whisper-service && pytest
```

---

## SRS Compliance

| Section | Requirement | Status |
|---------|-------------|--------|
| §4 | Database schema (Users, AudioFiles, Transcripts, Segments) | ✅ |
| §5 | StorageProvider abstraction + SupabaseStorageProvider | ✅ |
| §6 | Upload module (FR-UPL-001 to FR-UPL-005) | ✅ |
| §7 | Processing module (FR-PROC-001 to FR-PROC-007) | ✅ |
| §8 | Audio player (FR-PLY-001 to FR-PLY-003) | ✅ |
| §9 | Caption viewer (FR-CAP-001 to FR-CAP-005) | ✅ |
| §10 | CRUD module | ✅ |
| §11 | Search module | ✅ |
| §12 | API layer | ✅ |
| §13 | Security (NFR-SEC) | ✅ |
| §14 | WCAG 2.1 AA accessibility | ✅ |
| §15 | UI pages (Dashboard, Audio Detail, Search) | ✅ |
| §16 | Design tokens | ✅ |
| §17 | Python Whisper service | ✅ |
| §19 | Test suite | ✅ |
| §20 | All deliverables | ✅ |
