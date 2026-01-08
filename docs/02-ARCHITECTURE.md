# V2 Architecture

> System architecture for the Xeto-first platform.

---

## System Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           BROWSER                                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │   Blocks    │  │    Shell    │  │    Chat     │  │  Generative │    │
│  │   System    │  │   Layout    │  │   Panel     │  │     UI      │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
│                              │                                          │
│                    React Query / SWR                                    │
└─────────────────────────────────────────────────────────────────────────┘
                               │
                               │ HTTP / SSE
                               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        NEXT.JS API LAYER                                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │  Workspace  │  │   Agent     │  │    Chat     │  │   Axon      │    │
│  │   Routes    │  │   Routes    │  │   Routes    │  │   Proxy     │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
│                              │                                          │
│                    SkySpark Client                                      │
└─────────────────────────────────────────────────────────────────────────┘
                               │
                               │ REST + Auth
                               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         SKYSPARK                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                          FOLIO                                   │   │
│  │  Workspace │ Dashboard │ Agent │ Conversation │ Message │ ...   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                          AXON                                    │   │
│  │  read() │ readAll() │ commit() │ query() │ instantiate()        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                          XETO                                    │   │
│  │  ont.os │ ont.app │ ont.ai │ companion                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

## Data Flow

### Create Entity

**CRITICAL:** Always use `instantiate()` to prefill spec defaults, then merge overrides.

```
Browser                     API                      SkySpark
   │                         │                          │
   │  POST /api/v2/workspaces │                          │
   │  {dis: "My Workspace"}   │                          │
   ├─────────────────────────►│                          │
   │                          │  instantiate(@Workspace) │
   │                          │  .merge({dis: "..."})    │
   │                          │  .commit                 │
   │                          ├─────────────────────────►│
   │                          │                          │
   │                          │      {id: @..., ...}     │
   │                          │◄─────────────────────────┤
   │     {data: {...}}        │                          │
   │◄─────────────────────────┤                          │
```

**Why `instantiate()` first:** Ensures all slot defaults from spec are applied before merging user data. Never create raw dicts without instantiating the spec first.

### Read Entity

```
Browser                     API                      SkySpark
   │                         │                          │
   │  GET /api/v2/workspaces │                          │
   ├─────────────────────────►│                          │
   │                          │  readAll(workspace)      │
   │                          ├─────────────────────────►│
   │                          │                          │
   │                          │      [{...}, {...}]      │
   │                          │◄─────────────────────────┤
   │     {data: [...]}        │                          │
   │◄─────────────────────────┤                          │
```

### Query Relationships

```
Browser                     API                      SkySpark
   │                         │                          │
   │  GET /api/v2/workspaces │                          │
   │      /{id}/dashboards   │                          │
   ├─────────────────────────►│                          │
   │                          │  readById(@id)           │
   │                          │  .queryAll(              │
   │                          │    @ont.app::Workspace   │
   │                          │    .dashboards)          │
   │                          ├─────────────────────────►│
   │                          │                          │
   │                          │      [{...}, {...}]      │
   │                          │◄─────────────────────────┤
   │     {data: [...]}        │                          │
   │◄─────────────────────────┤                          │
```

## Xeto Library Structure

```
skyspark/src/xeto/
├── ont.os/                    # Core base specs
│   ├── lib.xeto               # Library pragma
│   └── specs.xeto             # OntEntity, mixins
│
├── ont.app/                   # Application entities
│   ├── lib.xeto               # Library pragma
│   ├── workspace.xeto         # Workspace spec
│   ├── dashboard.xeto         # Dashboard spec
│   ├── widget.xeto            # Widget specs
│   ├── widget-types.xeto      # Widget type choices
│   ├── widget-config.xeto     # Widget config types
│   ├── shell-config.xeto      # Shell configuration
│   ├── data-source.xeto       # Data source specs
│   └── instances.xeto         # Default instances
│
├── ont.ai/                    # AI entities
│   ├── lib.xeto               # Library pragma
│   ├── agent.xeto             # Agent spec
│   ├── conversation.xeto      # Conversation spec
│   ├── message.xeto           # Message spec
│   ├── tool.xeto              # Tool spec
│   ├── tool-call.xeto         # Tool call records
│   ├── tool-impl.xeto         # Tool implementations
│   └── instances.xeto         # Default agents
│
└── ont.block/                 # Block system (V2 addition)
    ├── lib.xeto               # Library pragma
    ├── base.xeto              # Block base spec
    ├── primitives.xeto        # Primitive block specs
    ├── layout.xeto            # Layout block specs
    ├── forms.xeto             # Form block specs
    ├── composed.xeto          # Composed block specs
    ├── data.xeto              # Data block specs
    └── template.xeto          # Template block specs
```

## Xeto Design Principles

**CRITICAL:** All Xeto specs MUST follow these patterns. Review before implementing any entity.

> 📖 **Full Reference:** See [xeto-guide.md](./xeto/xeto-guide.md) for comprehensive documentation on all Xeto features.

### 0. FLAT ARCHITECTURE (Most Important!)

> **NEVER embed children as nested JSON. All queryable things are flat entities linked via Refs.**

This follows the `sys.comp` pattern where components form trees via `parentRef`, not nested dicts.

```xeto
// ❌ WRONG - Nested children
Dashboard: Entity {
  widgets: List<of:Dict> [
    { type:"chart", x:0, y:0 }   // Embedded!
    { type:"table", x:1, y:0 }   // Can't query independently
  ]
}

// ✅ CORRECT - Flat entities with refs
Dashboard: Entity {
  widgets: Query<of:Widget, via:"dashboardRef">  // Query finds children
}

Widget: Entity {
  dashboardRef: Ref<of:Dashboard>  // Child links to parent
}
```

**Why?**
- Query by type: `readAll(widget and chartWidget)`
- Update independently without touching parent
- Fine-grained permissions
- Reusable across contexts
- Lean, normalized data

**Rule:** If you might `readAll(x)` it, make it a flat Entity.

### 1. Global Slots

Define common slots ONCE in `OntEntity` using `*` prefix. Subtypes inherit automatically.

```xeto
// ont.os - SINGLE DEFINITION
OntEntity: Entity <abstract> {
  ont
  *dis: Str?           // Global - all subtypes get this
  *createdAt: DateTime?
  *updatedAt: DateTime?
  *sortOrder: Int?
  *archived: Marker?
}

// ont.app - DO NOT repeat globals
Workspace: OntEntity {
  workspace
  dis: Str              // OK: override to make required
  shellConfig: ShellConfig?
  // createdAt, updatedAt, etc. inherited automatically
}
```

### 2. Choice Pattern (NOT Enum)

Use Choice for any type/status/mode that needs marker-based filtering.

```xeto
// ❌ WRONG - cannot filter by marker
MessageRole: Enum { user, assistant, system, tool }

// ✅ CORRECT - enables readAll(message and userRole)
MessageRole: Choice
UserRole: MessageRole { userRole }
AssistantRole: MessageRole { assistantRole }
SystemRole: MessageRole { systemRole }
ToolRole: MessageRole { toolRole }
```

**Apply to:** `WidgetType`, `ChartType`, `DataSourceType`, `MessageRole`, `ToolCallStatus`, `ParticipantMode`, `MemoryStrategy`, `ResponseStyle`, etc.

### 3. Bidirectional Queries

Always define both forward and inverse queries for relationships.

```xeto
Workspace: OntEntity {
  // Inverse query - finds children pointing to this
  dashboards: Query<of:Dashboard, inverse:"ont.app::Dashboard.workspace">
}

Dashboard: OntEntity {
  workspaceRef: Ref<of:Workspace>
  // Forward query - navigates to parent
  workspace: Query<of:Workspace, via:"workspaceRef">
}
```

### 4. Single Definition Rule

Value types defined ONCE in ont.os, never duplicated.

```xeto
// ont.os - ONLY definition
GridPosition: Dict { x: Int, y: Int, w: Int, h: Int }

// ont.app - IMPORT, don't redefine
Widget: OntEntity {
  position: GridPosition  // Uses ont.os::GridPosition
}
```

### 5. No `ph` Dependency

Keep ont.* libraries domain-agnostic. Depend only on `sys` and `ont.os`.

```xeto
// ont.os/lib.xeto
depends: {
  { lib: "sys", versions: "5.0.x" }  // Only sys
}

// ont.app/lib.xeto  
depends: {
  { lib: "sys", versions: "5.0.x" }
  { lib: "ont.os", versions: "0.1.x" }  // Only sys + ont.os
}
```

### Quick Reference Table

| Pattern | Use When | Example |
|---------|----------|---------|
| **Flat Entity** | Might query it independently | `Widget`, `App`, `Dashboard` |
| **Inline Dict** | Small value, never queried | `GridPosition`, `StyleConfig` |
| **Ref to Entity** | Reusable/shared | `blockTemplate: Ref<of:BlockTemplate>` |
| Global `*slot` | Slot appears in 2+ types | `*createdAt`, `*dis` |
| Choice | Need `readAll(x and marker)` | `MessageRole`, `WidgetType` |
| Inverse Query | Parent-child relationship | `Workspace.dashboards` |
| Via Query | Navigate to parent | `Dashboard.workspace` |

### Flat Architecture Decision Tree

```
Should this be a flat Entity or inline Dict?

Will you ever:
├── Query it independently? → Entity
│   readAll(widget and chartWidget)
├── Update it without touching parent? → Entity
│   diff(@widget-1, {dis:"New Name"})
├── Share/reuse it across contexts? → Entity
│   blockTemplate: Ref<of:BlockTemplate>
├── Apply permissions to it? → Entity
│   Only admin can edit this widget
└── None of the above? → Inline Dict
    position: GridPosition { x:0, y:0 }
```

## Entity Hierarchy

### Application Entities (ont.app)

```
OntEntity (ont.os) ← provides globals: dis, createdAt, updatedAt, sortOrder, archived...
├── Workspace
│   ├── dashboards ↔ Dashboard[]     (bidirectional)
│   └── items ↔ WorkspaceItem[]      (bidirectional)
├── Dashboard
│   ├── workspaceRef → Workspace
│   ├── workspace ← Query            (inverse navigation)
│   └── widgets ↔ Widget[]           (bidirectional)
├── Widget
│   ├── dashboardRef → Dashboard
│   ├── dashboard ← Query            (inverse navigation)
│   └── widgetType: WidgetType       (Choice for marker filtering)
└── DataSource
    ├── workspaceRef → Workspace
    ├── workspace ← Query            (inverse navigation)
    └── sourceType: DataSourceType   (Choice for marker filtering)
```

### AI Entities (ont.ai)

```
OntEntity (ont.os) ← provides globals: dis, createdAt, updatedAt, sortOrder, archived...
├── Agent
│   ├── conversations ↔ Conversation[]  (bidirectional)
│   ├── memoryStrategy: MemoryStrategy  (Choice)
│   └── responseStyle: ResponseStyle    (Choice)
├── Conversation
│   ├── agentRef → Agent
│   ├── agent ← Query                   (inverse navigation)
│   ├── workspaceRef → Workspace
│   ├── workspace ← Query               (inverse navigation)
│   ├── messages ↔ Message[]            (bidirectional)
│   └── participantMode: ParticipantMode (Choice)
├── Message
│   ├── conversationRef → Conversation
│   ├── conversation ← Query            (inverse navigation)
│   ├── toolCalls ↔ ToolCall[]          (bidirectional)
│   └── role: MessageRole               (Choice for marker filtering!)
├── Tool
│   └── category: ToolCategory          (Choice)
└── ToolCall
    ├── messageRef → Message
    ├── message ← Query                 (inverse navigation)
    ├── toolRef → Tool
    ├── tool ← Query                    (inverse navigation)
    └── status: ToolCallStatus          (Choice for marker filtering!)
```

### Block Specs (ont.block)

```
BlockSpec (base)
├── Primitives
│   ├── TextBlock
│   ├── IconBlock
│   ├── ButtonBlock
│   └── ...
├── Layout
│   ├── ContainerBlock
│   └── GridBlock
├── Forms
│   ├── InputBlock
│   ├── SelectBlock
│   └── ...
├── Composed
│   ├── CardBlock
│   ├── AlertBlock
│   └── ...
├── Data
│   ├── BoundTableBlock
│   └── FilterBlock
└── Template
    ├── RepeatBlock
    └── ConditionalBlock
```

## Component Architecture

### Frontend Components

```
app/
├── (app)/                     # Authenticated routes
│   ├── layout.tsx             # Shell wrapper
│   └── w/[workspaceId]/       # Workspace pages
│       ├── page.tsx           # Dashboard
│       └── [route]/page.tsx   # Dynamic pages
│
├── lib/
│   ├── core/                  # Generated types
│   │   ├── types.ts           # From Xeto
│   │   └── index.ts
│   ├── context/               # React contexts
│   │   ├── scope-context.tsx
│   │   └── block-context.tsx
│   ├── registry/              # Block registry
│   │   ├── registry.ts
│   │   └── define.ts
│   └── renderer/              # Block renderer
│       ├── renderer.tsx
│       └── error-boundary.tsx
│
├── blocks/                    # Block implementations
│   ├── primitives/
│   ├── layout/
│   ├── forms/
│   ├── composed/
│   ├── data/
│   └── template/
│
├── shell/                     # App shell
│   └── shell.tsx
│
└── components/                # Shared UI
    └── ui/                    # shadcn/ui
```

### API Routes

```
app/api/v2/
├── axon/
│   └── route.ts               # Execute Axon expressions
│
├── workspaces/
│   ├── route.ts               # List, Create
│   └── [id]/
│       ├── route.ts           # Get, Update, Delete
│       └── dashboards/
│           └── route.ts       # List dashboards
│
├── dashboards/
│   ├── route.ts
│   └── [id]/
│       ├── route.ts
│       └── widgets/
│           └── route.ts
│
├── agents/
│   ├── route.ts
│   └── [id]/
│       └── route.ts
│
├── conversations/
│   ├── route.ts
│   └── [id]/
│       ├── route.ts
│       └── messages/
│           └── route.ts
│
├── ai/
│   └── chat/
│       └── route.ts           # Streaming chat
│
└── companion/
    ├── specs/
    │   └── route.ts           # Manage companion specs
    └── instances/
        └── route.ts           # Manage companion instances
```

## State Management

### Server State (SkySpark)

All persistent state lives in SkySpark Folio:
- Workspaces, Dashboards, Widgets
- Agents, Conversations, Messages
- User data, Settings

Access via React Query:

```typescript
// Read
const { data } = useQuery(['workspace', id], () => 
  skyspark.readById(id)
);

// Mutate
const mutation = useMutation(
  (data) => skyspark.create('Workspace', data),
  { onSuccess: () => queryClient.invalidateQueries(['workspaces']) }
);
```

### Client State

Minimal client state via Zustand/Context:
- UI state (modals, panels, selections)
- Block variables (form inputs, filters)
- Theme preferences

```typescript
// Block context for variables
const { vars, setVar } = useBlockContext();

// Shell state
const { sidebarOpen, toggleSidebar } = useShell();
```

## Authentication Flow

```
Browser                   Next.js                  SkySpark
   │                         │                         │
   │  Login form             │                         │
   ├────────────────────────►│                         │
   │                         │  Authenticate           │
   │                         ├────────────────────────►│
   │                         │  Session token          │
   │                         │◄────────────────────────┤
   │  Set cookie             │                         │
   │◄────────────────────────┤                         │
   │                         │                         │
   │  Subsequent requests    │                         │
   │  (with cookie)          │                         │
   ├────────────────────────►│  Forward auth           │
   │                         ├────────────────────────►│
```

## Error Handling

### API Errors

```typescript
// Consistent error response
interface ApiError {
  error: {
    code: string;      // 'NOT_FOUND', 'VALIDATION_ERROR', etc.
    message: string;   // Human-readable
    details?: any;     // Additional context
  }
}

// Example
{
  error: {
    code: 'VALIDATION_ERROR',
    message: 'Invalid workspace configuration',
    details: { field: 'shellConfig', reason: 'Invalid layout' }
  }
}
```

### Block Errors

```typescript
// Error boundary catches block render errors
// Shows fallback UI with error details
<BlockErrorBoundary>
  <BlockRenderer config={config} />
</BlockErrorBoundary>
```

## Performance Considerations

### Caching

- React Query handles client-side caching
- SkySpark caches compiled Xeto specs
- Next.js caches API routes where appropriate

### Streaming

- AI responses stream via SSE
- Large data sets can stream from SkySpark
- Block rendering progressive where possible

### Code Splitting

- Blocks lazy-loaded by category
- Routes code-split automatically
- shadcn/ui components tree-shaken

---

*Architecture prioritizes simplicity and leverages SkySpark's capabilities.*

