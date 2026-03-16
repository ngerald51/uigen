# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Setup (first time)
npm run setup         # install deps + prisma generate + prisma migrate dev

# Development
npm run dev           # Start dev server on http://localhost:3000

# Build
npm run build && npm start

# Testing
npm run test          # Vitest

# Linting
npm run lint          # ESLint (Next.js config)

# Database
npm run db:reset      # Force-reset SQLite database (destructive)
```

Run a single test file: `npx vitest run src/path/to/__tests__/file.test.tsx`

Environment: add `ANTHROPIC_API_KEY` to `.env` (optional — falls back to mock provider).

## Architecture

**UIGen** is a Next.js 15 (App Router) AI-powered React component generator with live preview. Users describe components in chat; Claude generates/edits files in a virtual file system; the preview renders them live via Babel.

### Core Data Flow

```
User message → POST /api/chat (streaming)
  → Claude (claude-haiku-4-5) with two tools: str_replace_editor + file_manager
  → Tool calls update VirtualFileSystem (in-memory)
  → FileSystemContext broadcasts changes
  → PreviewFrame re-renders via Babel JSX compilation
  → Project state (messages + VFS) persisted to SQLite as JSON strings
```

### Virtual File System (`src/lib/file-system.ts`)

All files exist only in memory — no disk I/O. `VirtualFileSystem` is a class with create/read/update/delete/rename operations on an in-memory tree. It serializes to/from JSON for Prisma persistence. The AI tools (`str_replace_editor`, `file_manager`) operate on this VFS via the `FileSystemContext`.

### AI Agent Loop (`src/app/api/chat/route.ts`)

Uses Vercel AI SDK's `streamText` with `maxSteps: 40` (4 for mock). The LLM generates text interleaved with tool calls; tool results feed back into the next step. Two tools:
- `str_replace_editor` — create, view, or edit files (str-replace semantics)
- `file_manager` — rename or delete files

### State Management

Two React contexts wire everything together:
- **`ChatProvider`** (`src/lib/contexts/chat-context.tsx`) — wraps Vercel AI SDK's `useChat`, owns chat messages and dispatches tool call results back to the SDK
- **`FileSystemProvider`** (`src/lib/contexts/file-system-context.tsx`) — owns the `VirtualFileSystem` instance; processes incoming tool calls from the chat stream

### Mock Provider (`src/lib/provider.ts`)

When `ANTHROPIC_API_KEY` is absent, a `MockLanguageModel` (implements `LanguageModelV1`) returns deterministic demo components (Counter, Form, Card). Matches the real streaming interface so no other code changes.

### Auth & Persistence

- JWT sessions via `jose` (7-day expiry), managed in `src/lib/auth.ts` and `src/middleware.ts`
- Server Actions in `src/actions/` handle signUp/signIn/signOut and project CRUD
- Prisma + SQLite: two models — `User` and `Project`; `messages` and `data` fields are JSON-serialized strings
- Anonymous projects are supported (`userId` is nullable)

### Preview Rendering (`src/components/preview/PreviewFrame.tsx`)

Compiles JSX on the fly with `@babel/standalone` and renders inside an iframe. Reads files directly from `FileSystemContext`.

### Key Paths

| Path | Role |
|------|------|
| `src/app/api/chat/route.ts` | Streaming LLM endpoint + tool execution |
| `src/lib/file-system.ts` | Virtual file system core |
| `src/lib/provider.ts` | Claude API vs. mock provider selection |
| `src/lib/contexts/` | Chat + file system global state |
| `src/lib/tools/` | Tool definitions for the LLM |
| `src/lib/prompts/generation.tsx` | System prompt for component generation |
| `src/components/preview/PreviewFrame.tsx` | Babel + iframe live preview |
| `src/actions/` | Server Actions (auth, project CRUD) |
| `prisma/schema.prisma` | DB schema (User, Project) |
