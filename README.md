# Sprig

Sprig is an AI-generated mindmap tool. It turns a prompt into an interactive
mindmap, supports AI-assisted branch editing, and stores mindmaps in Convex.

## Getting started

### Prerequisites

- Node.js 24 or newer (Node.js 24 is selected by `.nvmrc`)
- Bun 1.4
- A Convex deployment
- A Clerk `convex` JWT template for authenticated Convex reads; see
  [`docs/ENV.md`](docs/ENV.md). Keyless Clerk instances cannot create this
  template until they have been claimed.
- A Claude Code or Codex subscription login for AI generation and editing

### Setup

1. Copy `.env.example` to `.env.local`.
2. Set `SPRIG_AI_PROVIDER=claude` (the default) or `SPRIG_AI_PROVIDER=codex`.
3. For Claude, run `claude setup-token` and set its output as
   `CLAUDE_CODE_OAUTH_TOKEN`. For Codex, run `codex login` on the app server.
4. Set `CONVEX_DEPLOYMENT` and
   `NEXT_PUBLIC_CONVEX_URL`.
5. Install the existing dependencies with `bun install`.
6. Start the development server with `bun run dev`.

The application is then available at
[http://localhost:4513](http://localhost:4513).

### Commands

| Command | Purpose |
| --- | --- |
| `bun run dev` | Start the Turbopack development server. |
| `bun run build` | Create a production build with Turbopack. |
| `bun run start` | Run the production server from a completed build. |
| `bun run typecheck` | Check TypeScript types without emitting files. |
| `bun run test` | Run the Vitest suite once. |
| `bun run test:watch` | Run Vitest in watch mode. |
| `bun run test:coverage` | Run the Vitest suite and generate text and HTML coverage reports. |
| `bun run lint` | Check JavaScript and TypeScript files with ESLint. |
| `bun run lint:fix` | Fix ESLint issues that can be corrected automatically. |
| `bun run format` | Format the repository with Prettier. |
| `bun run format:check` | Check repository formatting without changing files. |
| `bun run fix:all` | Apply ESLint fixes, then format the repository. |

## Environment

See [`docs/ENV.md`](docs/ENV.md) for the variables used by Sprig and their
deployment behavior.

## Runtime notes

The proxy runs on the Node.js runtime because Next.js 16 requires it. Session
refreshes therefore run in a single region rather than on the global Edge
network; the associated latency, cold-start, and billing implications are an
accepted consequence of the upgrade.

Authenticated `POST /api/chat` responses expose the active conversation id in
the `x-sprig-thread-id` response header. The client should retain that value and
send it as `threadId` on later turns; omitting it starts a new thread.

## Named localhost

Start the local Portless proxy with `portless proxy start --unprivileged`. Register each alias once.

Run `portless alias brain-bloom 4513`, then `bun run dev`. Open [http://brain-bloom.localhost](http://brain-bloom.localhost).
