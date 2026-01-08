# M2: API Layer

> Create Next.js API routes that proxy to SkySpark.

---

## Goal

Build a thin API layer that wraps SkySpark operations with proper REST semantics, error handling, and response formatting.

## Deliverables

### Files to Create

- [ ] `app/api/v2/axon/route.ts` - Raw Axon execution
- [ ] `app/api/v2/workspaces/route.ts` - List, Create
- [ ] `app/api/v2/workspaces/[id]/route.ts` - Get, Update, Delete
- [ ] `app/api/v2/workspaces/[id]/dashboards/route.ts` - List dashboards
- [ ] `app/api/v2/agents/route.ts` - List, Create
- [ ] `app/api/v2/agents/[id]/route.ts` - Get, Update, Delete
- [ ] `app/api/v2/conversations/route.ts` - List, Create
- [ ] `app/api/v2/conversations/[id]/route.ts` - Get, Update, Delete
- [ ] `app/api/v2/conversations/[id]/messages/route.ts` - List, Create
- [ ] `lib/api/response.ts` - Response helpers
- [ ] `lib/api/errors.ts` - API error classes

## Implementation Details

### Step 1: Response Helpers

```typescript
// lib/api/response.ts

export function success<T>(data: T, status = 200) {
  return NextResponse.json({ data }, { status });
}

export function error(code: string, message: string, status: number, details?: unknown) {
  return NextResponse.json(
    { error: { code, message, details } },
    { status }
  );
}

export function notFound(resource: string) {
  return error("NOT_FOUND", `${resource} not found`, 404);
}

export function badRequest(message: string, details?: unknown) {
  return error("BAD_REQUEST", message, 400, details);
}
```

### Step 2: Axon Proxy Route

```typescript
// app/api/v2/axon/route.ts

import { getSkySpark } from "@/lib/skyspark";
import { success, error } from "@/lib/api/response";

export async function POST(req: NextRequest) {
  try {
    const { expr } = await req.json();
    
    if (!expr) {
      return badRequest("Missing expr in request body");
    }
    
    const result = await getSkySpark().eval(expr);
    return success(result);
    
  } catch (e) {
    return error("AXON_ERROR", e.message, 500);
  }
}
```

### Step 3: Workspaces CRUD

```typescript
// app/api/v2/workspaces/route.ts

import { getSkySpark } from "@/lib/skyspark";
import { success, badRequest } from "@/lib/api/response";

export async function GET() {
  const workspaces = await getSkySpark().eval("readAll(workspace)");
  return success(workspaces);
}

export async function POST(req: NextRequest) {
  const body = await req.json();
  
  if (!body.dis) {
    return badRequest("Missing dis (display name)");
  }
  
  const workspace = await getSkySpark().eval(`
    instantiate(Workspace).merge({
      dis: "${body.dis}",
      description: ${body.description ? `"${body.description}"` : "null"},
      createdAt: now(),
      updatedAt: now()
    }) |> commit
  `);
  
  return success(workspace, 201);
}
```

```typescript
// app/api/v2/workspaces/[id]/route.ts

export async function GET(
  req: NextRequest,
  { params }: { params: { id: string } }
) {
  try {
    const workspace = await getSkySpark().readById(params.id);
    return success(workspace);
  } catch {
    return notFound("Workspace");
  }
}

export async function PATCH(
  req: NextRequest,
  { params }: { params: { id: string } }
) {
  const body = await req.json();
  const changes = { ...body, updatedAt: "now()" };
  
  const workspace = await getSkySpark().update(params.id, changes);
  return success(workspace);
}

export async function DELETE(
  req: NextRequest,
  { params }: { params: { id: string } }
) {
  await getSkySpark().delete(params.id);
  return new NextResponse(null, { status: 204 });
}
```

### Step 4: Relationship Routes

```typescript
// app/api/v2/workspaces/[id]/dashboards/route.ts

export async function GET(
  req: NextRequest,
  { params }: { params: { id: string } }
) {
  const dashboards = await getSkySpark().eval(`
    readById(@${params.id}).queryAll(@ont.app::Workspace.dashboards)
  `);
  return success(dashboards);
}

export async function POST(
  req: NextRequest,
  { params }: { params: { id: string } }
) {
  const body = await req.json();
  
  const dashboard = await getSkySpark().eval(`
    instantiate(Dashboard).merge({
      dis: "${body.dis}",
      workspaceRef: @${params.id},
      createdAt: now(),
      updatedAt: now()
    }) |> commit
  `);
  
  return success(dashboard, 201);
}
```

### Step 5: Conversation & Messages

```typescript
// app/api/v2/conversations/[id]/messages/route.ts

export async function GET(
  req: NextRequest,
  { params }: { params: { id: string } }
) {
  const messages = await getSkySpark().eval(`
    readAll(message and conversationRef==@${params.id})
      .sort((a,b) => a->createdAt <=> b->createdAt)
  `);
  return success(messages);
}

export async function POST(
  req: NextRequest,
  { params }: { params: { id: string } }
) {
  const body = await req.json();
  
  const message = await getSkySpark().eval(`
    instantiate(Message).merge({
      conversationRef: @${params.id},
      role: "${body.role}",
      content: "${body.content.replace(/"/g, '\\"')}",
      createdAt: now()
    }) |> commit
  `);
  
  return success(message, 201);
}
```

## Acceptance Criteria

- [ ] AC-1: GET /api/v2/workspaces returns workspace list
- [ ] AC-2: POST /api/v2/workspaces creates workspace
- [ ] AC-3: GET /api/v2/workspaces/:id returns single workspace
- [ ] AC-4: PATCH /api/v2/workspaces/:id updates workspace
- [ ] AC-5: DELETE /api/v2/workspaces/:id deletes workspace
- [ ] AC-6: Nested routes work (dashboards, messages)
- [ ] AC-7: Errors return consistent format
- [ ] AC-8: 404 for missing resources

## Test Cases

### Integration Tests

1. ✓ CRUD cycle for workspace
2. ✓ CRUD cycle for agent
3. ✓ CRUD cycle for conversation
4. ✓ Add messages to conversation
5. ✓ Query dashboards for workspace
6. ✓ Error handling for missing resources

## Test Page

`/test/m2` - API testing:
- List workspaces
- Create/Edit/Delete workspace
- Create conversation with messages

## Dependencies

- **Requires:** M1 (SkySpark Client)
- **Enables:** M3 (Type Generation), M5 (Frontend Data)

## Duration

Estimated: 1-2 sessions

---

## Notes

- Keep routes thin - delegate to SkySpark
- Consistent error response format
- Consider rate limiting for production

