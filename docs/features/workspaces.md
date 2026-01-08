# Feature: Workspaces

> Isolated environments for organizing dashboards, agents, and data.

---

## Overview

Workspaces are top-level containers in Jammie. Each workspace has its own dashboards, chat sessions, agents, and configuration. In V2, workspaces are defined in Xeto and persisted in SkySpark Folio.

## Requirements

### Functional

- [ ] FR-1: Create, read, update, delete workspaces
- [ ] FR-2: Workspaces contain dashboards, pages, and items
- [ ] FR-3: Configure shell layout per workspace
- [ ] FR-4: Associate agents with workspaces
- [ ] FR-5: Workspace-scoped chat sessions
- [ ] FR-6: Workspace-scoped rules
- [ ] FR-7: Member management (owner, admin, member, viewer)

### Non-Functional

- Performance: List workspaces < 100ms
- Security: Users only see workspaces they're members of
- Scalability: Support 10,000+ workspaces per instance

## Data Structures

### Xeto Spec

```xeto
// ont.app/workspace.xeto

// Top-level container for user work.
// Contains apps (rail), dashboards, and configuration.
Workspace: OntEntity {
  workspace                                              // Marker for filtering
  dis:           Str                                     // Display name
  description:   Str?                                    // Optional description
  shellLayout:   ShellLayout?                            // Region visibility
  shellConfig:   ShellConfig?                            // AI shell config
  theme:         ThemeConfig?                            // Theme settings
  defaultApp:    Ref?<of:App>                            // Initial active app
  apps:          Query<of:App, via:"workspaceRef">       // Installed apps (rail)
  dashboards:    Query<of:Dashboard, via:"workspaceRef"> // Child dashboards
  conversations: Query<of:Conversation, via:"workspaceRef"> // Chat sessions
  createdAt:     DateTime?
  updatedAt:     DateTime?
}
```

### Generated TypeScript

```typescript
// generated/types/ont-app.ts

interface Workspace {
  id: string;
  workspace: true;  // Marker
  dis: string;
  description?: string;
  shellConfig?: ShellConfig;
  defaultAgent?: string;  // Ref<Agent>
  createdAt?: string;     // DateTime
  updatedAt?: string;
}
```

### Shell Layout & Apps

```xeto
// ont.app/shell-layout.xeto - Controls which regions are visible

ShellLayout: Dict {
  header:           Bool?  { val: true }    // Show header region
  rail:             Bool?  { val: true }    // Show app rail
  primarySidebar:   Bool?  { val: true }    // Show primary sidebar
  secondarySidebar: Bool?                   // Show secondary sidebar
  toolbar:          Bool?                   // Show toolbar
  drawer:           Bool?                   // Show bottom drawer
  sidebarWidth:     Int?   { val: 280 }     // Sidebar width in px
}

// ont.app/app.xeto - Modular unit in rail

App: OntEntity {
  app
  dis:              Str                      // Display name
  icon:             Str                      // Lucide icon name
  sidebarMode:      SidebarMode             // none | list | tree | custom
  objectQuery:      Str?                     // Axon query for sidebar items
  contentTemplate:  Ref?<of:BlockTemplate>  // How to render selected object
  workspaceRef:     Ref<of:Workspace>
}

// Sidebar driven by app's objectQuery - can display any OntEntity
```

### Theme Config

```xeto
ThemeConfig: Dict {
  mode:       ThemeMode?              // "light" | "dark" | "system"
  primary:    Str?                    // Primary color
  background: Str?                    // Background color
}
```

## API Endpoints

### GET /api/v2/workspaces

List all workspaces for current user.

**Response (200):**
```json
{
  "data": [
    {
      "id": "@abc123",
      "dis": "My Workspace",
      "description": "Personal workspace",
      "createdAt": "2025-01-15T10:00:00Z"
    }
  ]
}
```

### POST /api/v2/workspaces

Create a new workspace.

**Request:**
```json
{
  "dis": "New Workspace",
  "description": "Optional description"
}
```

**Response (201):**
```json
{
  "data": {
    "id": "@xyz789",
    "dis": "New Workspace",
    "workspace": true,
    "createdAt": "2025-01-15T10:00:00Z"
  }
}
```

**Axon Implementation:**
```axon
instantiate(Workspace).merge({
  dis: "New Workspace",
  createdAt: now()
}) |> commit
```

### GET /api/v2/workspaces/:id

Get workspace by ID.

**Response (200):**
```json
{
  "data": {
    "id": "@abc123",
    "dis": "My Workspace",
    "workspace": true,
    "shellConfig": { ... }
  }
}
```

**Axon:**
```axon
readById(@abc123)
```

### PATCH /api/v2/workspaces/:id

Update workspace.

**Request:**
```json
{
  "dis": "Updated Name",
  "shellConfig": { ... }
}
```

**Response (200):**
```json
{
  "data": { "id": "@abc123", "dis": "Updated Name", ... }
}
```

**Axon:**
```axon
readById(@abc123).diff({
  dis: "Updated Name",
  updatedAt: now()
}, {update}) |> commit
```

### DELETE /api/v2/workspaces/:id

Delete workspace and all children.

**Response (204):** No content

**Axon:**
```axon
// Delete children first (via queries)
readById(@abc123).queryAll(@ont.app::Workspace.dashboards).each(d => 
  commit(diff(d, null, {remove}))
)
// Delete workspace
commit(diff(readById(@abc123), null, {remove}))
```

### GET /api/v2/workspaces/:id/dashboards

List dashboards in workspace.

**Response (200):**
```json
{
  "data": [
    { "id": "@dash1", "dis": "Overview", ... },
    { "id": "@dash2", "dis": "Analytics", ... }
  ]
}
```

**Axon:**
```axon
readById(@abc123).queryAll(@ont.app::Workspace.dashboards)
```

## UI Components

### WorkspaceList

- Grid of workspace cards
- Create new button
- Search/filter
- Sort by name/date

### WorkspaceCard

- Shows dis, description
- Shows dashboard count
- Click to navigate
- Context menu (edit, delete)

### WorkspaceSettings

- Name and description form
- Shell configuration
- Theme settings
- Danger zone (delete)

### WorkspaceShell

- Renders configured shell regions based on `shellLayout`
- Rail shows workspace apps; clicking app changes sidebar content
- Primary sidebar driven by active app's `sidebarMode` and `objectQuery`
- Content renders selected object via app's `contentTemplate`
- IDE-like: resizable panes, collapsible sidebar (future)

## Test Cases

### Unit Tests

1. ✓ Workspace schema validates correctly
2. ✓ Shell config applies to layout
3. ✓ Query returns related dashboards

### Integration Tests

1. ✓ Create workspace via API
2. ✓ List workspaces for user
3. ✓ Update workspace settings
4. ✓ Delete workspace cascades

### E2E Tests

1. ✓ Navigate to workspace
2. ✓ Create new workspace from UI
3. ✓ Edit workspace settings
4. ✓ Shell renders correctly

## Edge Cases

- Workspace with no dashboards
- Very long workspace name (truncate)
- Delete workspace with active sessions
- Duplicate workspace names (allowed)
- Invalid shell config (fallback to default)

## Related Entities

### Dashboard

```xeto
Dashboard: OntEntity {
  dashboard
  dis:          Str
  workspaceRef: Ref<of:Workspace>
  layout:       DashboardLayout?
  widgets:      Query<of:Widget, via:"dashboardRef">
}
```

### WorkspaceItem (Pages)

```xeto
WorkspaceItem: OntEntity {
  workspaceItem
  workspaceRef: Ref<of:Workspace>
  dis:          Str
  route:        Str                    // e.g., "/tasks"
  icon:         Str?
  config:       List<of:BlockSpec>     // Block configuration
}
```

## Test Pages

- `/test/workspaces` - CRUD operations
- `/test/workspaces/shell` - Shell configuration
- `/test/workspaces/items` - Pages and dashboards

---

## Dependencies

- Requires: SkySpark connection, ont.app specs
- Enables: Dashboards, Chat, Agents

## Migration from V1

1. Export workspaces from SQLite
2. Transform to Xeto format
3. Import via Axon
4. Verify queries work
5. Update frontend to use v2 API

