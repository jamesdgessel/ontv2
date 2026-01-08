# V2 Technical Stack

> Technology decisions for the Xeto-first rebuild.

---

## Overview

V2 uses a **minimal stack** where SkySpark handles data persistence and Xeto handles schema definition. The frontend remains Next.js with the block system.

## Stack Decisions

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Data Modeling** | Xeto | Single source of truth for all types |
| **Database** | SkySpark Folio | Haystack-native persistence, no migration |
| **Backend** | SkySpark Axon | Query language with spec awareness |
| **API** | Next.js Route Handlers | Thin layer proxying to SkySpark |
| **Frontend** | Next.js 15 App Router | Server components, streaming |
| **Styling** | Tailwind CSS | Utility-first, theme tokens |
| **UI Components** | shadcn/ui | Accessible, customizable |
| **AI** | Vercel AI SDK | Streaming, multi-provider |
| **Type Generation** | Custom tooling | Xeto → TypeScript codegen |

## Architecture Layers

```
┌─────────────────────────────────────────────────────────────┐
│                      FRONTEND                               │
│  Next.js + Block System + shadcn/ui + Tailwind              │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ REST / Streaming
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    API LAYER                                │
│  Next.js Route Handlers (thin proxy)                        │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ SkySpark Client
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    SKYSPARK                                 │
│  Folio (persistence) + Axon (queries) + Xeto (types)        │
└─────────────────────────────────────────────────────────────┘
```

## Removed from V1

| Technology | V1 | V2 | Reason |
|------------|----|----|--------|
| SQLite | ✓ | ✗ | Folio replaces |
| Drizzle | ✓ | ✗ | Axon replaces |
| Zod schemas | ✓ | ✗ | Xeto validates |
| TypeScript types (manual) | ✓ | Generated | Xeto generates |

## SkySpark Client

```typescript
// lib/skyspark/client.ts
class SkySparkClient {
  // Execute Axon expression
  eval(axon: string): Promise<any>
  
  // CRUD operations (wrap Axon)
  create(spec: string, data: Record<string, any>): Promise<any>
  read(filter: string): Promise<any[]>
  readById(id: string): Promise<any>
  update(id: string, changes: Record<string, any>): Promise<any>
  delete(id: string): Promise<void>
  
  // Queries
  query(entityId: string, querySlot: string): Promise<any[]>
  
  // Companion lib
  companionAdd(xetoSource: string): Promise<void>
  companionRead(name: string): Promise<any>
}
```

## Type Generation Pipeline

```
Xeto Spec Files (.xeto)
        │
        │ xeto-to-ts tool
        ▼
TypeScript Types (.ts)
        │
        │ Build
        ▼
Runtime Type Guards
```

### Generated Files

```
generated/
├── types/
│   ├── ont-os.ts      # OntEntity, mixins
│   ├── ont-app.ts     # Workspace, Dashboard, Widget
│   ├── ont-ai.ts      # Agent, Conversation, Message
│   └── index.ts       # Barrel exports
└── schemas/
    └── index.ts       # Optional Zod for client validation
```

## API Conventions

### Route Structure

```
app/api/
├── v2/
│   ├── axon/route.ts           # POST - Execute Axon
│   ├── workspaces/
│   │   ├── route.ts            # GET list, POST create
│   │   └── [id]/route.ts       # GET, PATCH, DELETE
│   ├── agents/
│   │   ├── route.ts
│   │   └── [id]/route.ts
│   ├── conversations/
│   │   ├── route.ts
│   │   └── [id]/
│   │       ├── route.ts
│   │       └── messages/route.ts
│   └── companion/
│       ├── specs/route.ts      # Manage companion specs
│       └── instances/route.ts  # Manage companion instances
```

### Response Format

```typescript
// Success
{ data: T }

// Error
{ error: { code: string, message: string, details?: any } }

// List
{ data: T[], meta?: { total: number } }
```

## Frontend Architecture

### Block System (Unchanged)

```
app/
├── lib/
│   ├── core/
│   │   ├── types.ts     # Generated from Xeto
│   │   └── schema.ts    # Generated from Xeto
│   ├── registry/
│   ├── renderer/
│   └── context/
└── blocks/
    ├── primitives/
    ├── layout/
    ├── forms/
    ├── composed/
    ├── data/
    └── template/
```

### Data Fetching

```typescript
// Use React Query with SkySpark client
const { data: workspaces } = useQuery({
  queryKey: ['workspaces'],
  queryFn: () => skyspark.read('workspace')
});

// Mutations
const createWorkspace = useMutation({
  mutationFn: (data) => skyspark.create('Workspace', data),
  onSuccess: () => queryClient.invalidateQueries(['workspaces'])
});
```

## Environment Variables

```bash
# SkySpark
SKYSPARK_HOST=http://localhost:8080
SKYSPARK_PROJECT=demo
SKYSPARK_USER=admin
SKYSPARK_PASSWORD=admin

# AI Providers
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## Development Workflow

```bash
# 1. Define spec in Xeto
vim skyspark/src/xeto/ont.app/new-entity.xeto

# 2. Compile Xeto
cd skyspark && bin/xeto compile src/xeto/ont.app

# 3. Generate TypeScript (future tooling)
npm run generate:types

# 4. Implement UI
# Types are available in generated/types/

# 5. Test via API
curl -X POST http://localhost:3000/api/v2/axon \
  -d '{"expr": "readAll(workspace)"}'
```

## Key Patterns

### 1. Axon Proxy Pattern

```typescript
// API route wraps Axon execution
export async function POST(req: NextRequest) {
  const { expr } = await req.json();
  const result = await skyspark.eval(expr);
  return NextResponse.json({ data: result });
}
```

### 2. Spec-Aware CRUD

```typescript
// Create uses instantiate()
const workspace = await skyspark.eval(`
  instantiate(Workspace).merge({dis: "${name}"}) |> commit
`);

// Read uses readAll/read
const workspaces = await skyspark.eval(`readAll(workspace)`);

// Update uses diff + commit
await skyspark.eval(`
  readById(@${id}).diff({dis: "${newName}"}, {update}) |> commit
`);
```

### 3. Generated Types

```typescript
// generated/types/ont-app.ts (auto-generated)
export interface Workspace {
  id: string;
  workspace: true;
  dis: string;
  description?: string;
  shellConfig?: ShellConfig;
  createdAt?: string;
  updatedAt?: string;
}
```

---

## Dependencies

### Runtime

```json
{
  "next": "15.x",
  "@tanstack/react-query": "5.x",
  "ai": "4.x",
  "tailwindcss": "3.x"
}
```

### Development

```json
{
  "typescript": "5.x",
  "@types/node": "20.x",
  "@types/react": "18.x"
}
```

---

*Stack is intentionally minimal. Let Xeto and SkySpark do the heavy lifting.*

