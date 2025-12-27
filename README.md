# Cloudflare Workers React Boilerplate

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=${repositoryUrl})
[cloudflarebutton]

A production-ready fullstack boilerplate for Cloudflare Workers, featuring Durable Objects for scalable stateful entities, a modern React frontend with Shadcn UI, and seamless local development with hot reload.

## Features

- **Serverless Backend**: Hono-based API routing with automatic CORS and logging.
- **Durable Objects**: Multi-tenant storage for entities (e.g., Users, Chats) using a single Global Durable Object with CAS for concurrency.
- **Indexed Entities**: Built-in pagination and listing via prefix indexes.
- **React Frontend**: Vite-powered with React 18, Tanstack Query for data fetching, Router for SPA navigation.
- **UI Library**: Shadcn UI components, Tailwind CSS with custom theming, dark mode support.
- **Type-Safe**: End-to-end TypeScript with shared types between frontend and worker.
- **Development Workflow**: Hot module replacement (HMR), Bun scripting, error reporting.
- **Deployment Ready**: One-command deploy to Cloudflare Workers with SPA asset handling.
- **Mock Data Seeding**: Automatic population of sample users and chats.

## Tech Stack

- **Backend**: Cloudflare Workers, Hono, Durable Objects
- **Frontend**: React 18, Vite, Tanstack React Query, React Router
- **UI**: Shadcn UI, Tailwind CSS, Lucide Icons, Framer Motion
- **State**: Immer, Zustand (extensible)
- **Build Tools**: Bun, TypeScript, ESLint
- **Utilities**: Date-fns, UUID, Sonner (toasts)

## Quick Start

### Prerequisites

- [Bun](https://bun.sh/) (recommended package manager)
- [Cloudflare Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/install-and-update/)
- Node.js (optional, for type generation)

### Installation

1. Clone the repository.
2. Install dependencies:

   ```bash
   bun install
   ```

3. Generate Worker types (one-time):

   ```bash
   bun run cf-typegen
   ```

## Development

Start the development server with hot reload for both frontend and backend:

```bash
bun dev
```

- Frontend: http://localhost:3000 (Vite dev server)
- Backend APIs: http://localhost:8787/api/*

### Scripts

| Script       | Description                          |
|--------------|--------------------------------------|
| `bun dev`    | Start dev server (frontend + worker) |
| `bun build`  | Build for production                 |
| `bun lint`   | Run ESLint                           |
| `bun preview`| Preview production build             |
| `bun deploy` | Build and deploy to Cloudflare       |

## Usage Examples

### API Endpoints

All APIs follow `{ success: boolean, data?: T, error?: string }` response format.

- **Users**:
  ```bash
  GET /api/users?limit=10&cursor=abc  # List users (paginated)
  POST /api/users                    # { name: string } → Create user
  DELETE /api/users/:id              # Delete user
  POST /api/users/deleteMany         # { ids: string[] } → Bulk delete
  ```

- **Chats**:
  ```bash
  GET /api/chats?limit=10&cursor=abc # List chats
  POST /api/chats                    # { title: string } → Create chat
  GET /api/chats/:chatId/messages    # List messages
  POST /api/chats/:chatId/messages   # { userId: string, text: string }
  DELETE /api/chats/:id              # Delete chat
  POST /api/chats/deleteMany         # Bulk delete
  ```

Test with `curl` or frontend UI (demo data auto-seeds on first request).

### Frontend Customization

- **Pages**: Edit `src/pages/HomePage.tsx` and add routes in `src/main.tsx`.
- **Components**: Use Shadcn UI (`@/components/ui/*`), extend `AppLayout` for sidebar.
- **API Calls**: Use `api()` helper in `src/lib/api-client.ts`.
- **Theme**: Toggle with `useTheme()` hook.
- **Queries**: Tanstack Query setup in `src/main.tsx`.

## Project Structure

```
├── src/                 # React frontend
├── worker/              # Cloudflare Worker backend
├── shared/              # Shared types & mocks
├── src/components/ui/   # Shadcn UI components
└── worker/entities.ts   # Extend for new entities
```

**Backend Entities**: Extend `IndexedEntity` in `worker/entities.ts`. Routes auto-load from `worker/user-routes.ts`.

**DO NOT MODIFY**:
- `worker/core-utils.ts` (core storage logic)
- `worker/index.ts` (route loader)

## Deployment

Deploy to Cloudflare Workers with a single command:

```bash
bun deploy
```

Or manually:

1. Login: `wrangler login`
2. Deploy: `wrangler deploy`
3. Custom domain: Edit `wrangler.jsonc`.

SPA assets are served automatically. Durable Objects use SQLite storage (free tier supported).

[cloudflarebutton]

### Production Config

- Set `compatibility_date` in `wrangler.jsonc`.
- Add secrets: `wrangler secret put NAME`.
- Enable Observability in dashboard.

## Architecture

- **Storage**: Single `GlobalDurableObject` per-location namespaces entities (e.g., `user:uuid`).
- **Concurrency**: CAS (Check-And-Set) prevents race conditions.
- **Listing**: Prefix indexes (`sys-index-root`) for efficient pagination.
- **Frontend-Backend Sync**: Shared types ensure type safety.

## Contributing

1. Fork & clone.
2. Install: `bun install`.
3. Dev: `bun dev`.
4. PR to `main`.

## License

MIT. See [LICENSE](LICENSE) for details.