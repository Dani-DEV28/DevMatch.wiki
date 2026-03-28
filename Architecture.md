# Architecture

## System Overview

DevMatch is built on a modern serverless architecture using Next.js and InsForge BaaS.

```mermaid
graph TB
    subgraph "Client Layer"
        A[Next.js 15 App Router]
        B[Tailwind CSS UI]
        C[InsForge SDK]
    end
    
    subgraph "InsForge BaaS"
        D[GitHub OAuth]
        E[PostgreSQL]
        F[Edge Functions]
        G[WebSocket Server]
        H[AI Gateway]
    end
    
    subgraph "External APIs"
        I[GitHub API]
    end
    
    A --> C
    C --> D
    C --> E
    C --> F
    C --> G
    F --> I
    F --> H
```

## Data Flow

### User Onboarding
1. User clicks "Sign in with GitHub"
2. InsForge handles OAuth flow
3. Backend fetches GitHub profile via `/api/github-user`
4. User record created in `users` table
5. Skills extracted via `/api/analyze-github`

### Match Generation
1. User visits dashboard
2. Frontend calls `matches` edge function
3. Function queries current user's skills
4. Scores all other users based on:
   - Shared skills (+15 pts each)
   - Complementary skills (+10 pts)
   - Location match (+10 pts)
5. Returns top 10 sorted by score

### Realtime Notifications
1. New user joins → Database trigger fires
2. Trigger calculates shared skills with existing users
3. If 2+ skills match, publishes to `matches:user:{id}` channel
4. WebSocket broadcasts to subscribed clients
5. Frontend displays toast notification

## Key Design Decisions

### Why InsForge?
- **Zero infrastructure setup** — Database, auth, and hosting in one platform
- **Built-in realtime** — WebSocket without managing Socket.IO servers
- **Edge functions** — Deploy API logic without server management

### Why Next.js?
- **App Router** — Clean API route organization
- **Server Components** — Reduce client-side JavaScript
- **Vercel deployment** — One-click from GitHub

## File Organization

```
src/
├── app/                    # Next.js routes
│   ├── api/               # API routes (GitHub proxy)
│   ├── dashboard/         # Main app page
│   ├── profile/[id]/      # User profiles
│   └── events/            # Event management
├── components/            # React components
├── hooks/                 # Custom hooks
│   └── useRealtime.ts    # WebSocket management
└── lib/                   # Utilities
    ├── insforge.ts       # SDK client
    └── dev-auth.ts       # Dev bypass auth
```
