# M7: App Shell

> IDE-style modular shell with workspace-controlled regions and app-driven sidebars.

---

## Goal

Build a flexible app shell where workspaces define the overall layout structure, and apps control their own sidebar/content behavior.

## Architecture Principle: Flat + Refs

> **CRITICAL:** All shell entities (Workspace, App, etc.) are **flat records linked via Refs**, not nested JSON blobs.

```xeto
// ✅ CORRECT - Flat entities, Query relationships
Workspace → apps: Query<of:App>
App → workspaceRef: Ref<of:Workspace>

// ❌ WRONG - Would be nested JSON
Workspace { apps: [ {...}, {...} ] }
```

This follows `sys.comp` pattern—entities form trees via refs, enabling:
- Independent queries: `readAll(app and workspaceRef==@w)`
- Independent updates
- Fine-grained permissions
- Reusable apps across workspaces

## Core Concepts

### Hierarchy

```
Workspace
├── shellLayout      → Enabled regions (rail, sidebar, header, etc.)
├── theme            → Colors, fonts
└── apps[]           → Installed apps
    └── App
        ├── icon/label    → Shown in rail
        ├── sidebarMode   → "none" | "list" | "tree" | "custom"
        ├── objectQuery   → Query for sidebar items (dashboards, records, etc.)
        ├── template      → How to render selected object in content
        └── sidebarConfig → Custom sidebar blocks (if mode=custom)
```

### Shell Regions

```
┌─────────────────────────────────────────────────────────┐
│                        HEADER                            │
├──────┬──────────┬───────────────────────┬───────────────┤
│      │          │       TOOLBAR          │               │
│      │ PRIMARY  ├───────────────────────┤   SECONDARY   │
│ RAIL │ SIDEBAR  │       CONTENT         │    SIDEBAR    │
│      │          ├───────────────────────┤               │
│      │          │       DRAWER          │               │
└──────┴──────────┴───────────────────────┴───────────────┘
```

- **Rail**: App selector (icons). Always visible when enabled.
- **Primary Sidebar**: Driven by active app's `sidebarMode` and `objectQuery`.
- **Content**: Renders selected object using app's `template`.
- **Secondary Sidebar**: Optional. Context panels, properties, AI chat.
- **Toolbar/Drawer**: Per-app or global actions.

## App Patterns

### Pattern 1: Page App (no sidebar)

```xeto
// Simple single-page app
SettingsApp: App {
  dis: "Settings"
  icon: "settings"
  sidebarMode: None                // No sidebar
  defaultPage: PageRef<of:SettingsPage>
}
```

### Pattern 2: Object List App (sidebar with list)

```xeto
// Dashboard browser - sidebar lists objects
DashboardApp: App {
  dis: "Dashboards"
  icon: "layout-dashboard"
  sidebarMode: List                // Show list of objects
  objectQuery: "readAll(dashboard and workspaceRef==@workspace)"
  itemTemplate: DashboardListItem  // How to render each item
  contentTemplate: DashboardView   // How to render selected item
}
```

### Pattern 3: Tree App (hierarchical sidebar)

```xeto
// File explorer style
ExplorerApp: App {
  dis: "Explorer"
  icon: "folder"
  sidebarMode: Tree
  objectQuery: "readAll(folder and workspaceRef==@workspace)"
  childQuery: "queryAll(@ont.app::Folder.children)"
  itemTemplate: FolderTreeItem
  contentTemplate: FolderContentView
}
```

### Pattern 4: Custom Sidebar App

```xeto
// Full control over sidebar
CustomApp: App {
  dis: "Custom"
  icon: "puzzle"
  sidebarMode: Custom
  sidebarConfig: [
    { type: "search", props: { placeholder: "Search..." }}
    { type: "nav-list", props: { items: [...] }}
    { type: "divider" }
    { type: "text", props: { content: "Quick Actions" }}
  ]
}
```

## Deliverables

### Xeto Specs to Create

- [ ] `ont.app/shell-layout.xeto` - Shell region config
- [ ] `ont.app/app.xeto` - App spec with sidebar modes
- [ ] Update `ont.app/workspace.xeto` - Add `apps` and `shellLayout`

### Files to Create

- [ ] `app/shell/shell.tsx` - Main shell component
- [ ] `app/shell/regions/rail.tsx` - App rail with icons
- [ ] `app/shell/regions/sidebar.tsx` - Dynamic sidebar renderer
- [ ] `app/shell/regions/header.tsx` - Header region
- [ ] `app/shell/regions/toolbar.tsx` - Toolbar region
- [ ] `app/shell/regions/drawer.tsx` - Drawer region
- [ ] `app/shell/regions/content.tsx` - Content area
- [ ] `app/shell/context/shell-context.tsx` - Shell state (active app, selected object)
- [ ] `app/shell/hooks/use-sidebar-objects.ts` - Fetch sidebar items via query
- [ ] `app/shell/index.ts` - Barrel exports

## Implementation Details

### Step 1: Xeto Specs

```xeto
// ont.app/shell-layout.xeto

// Shell layout configuration
ShellLayout: Dict {
  header:           Bool?  { val: true }    // Show header
  rail:             Bool?  { val: true }    // Show app rail
  primarySidebar:   Bool?  { val: true }    // Show primary sidebar
  secondarySidebar: Bool?                    // Show secondary sidebar
  toolbar:          Bool?                    // Show toolbar
  drawer:           Bool?                    // Show bottom drawer
  railPosition:     RailPosition?           // "left" | "right"
  sidebarWidth:     Int?  { val: 280 }      // Primary sidebar width
}

RailPosition: Enum { left, right }

// App installed in workspace
App: OntEntity {
  app
  dis:              Str
  icon:             Str                      // Lucide icon name
  route:            Str?                     // Optional route prefix
  sidebarMode:      SidebarMode             // How sidebar behaves
  objectQuery:      Str?                     // Axon query for sidebar items
  childQuery:       Str?                     // For tree mode: children query
  itemTemplate:     Ref?<of:BlockTemplate>  // Render sidebar item
  contentTemplate:  Ref?<of:BlockTemplate>  // Render selected object
  sidebarConfig:    List?<of:BlockSpec>     // Custom sidebar (if mode=custom)
  defaultPage:      Ref?<of:Page>           // Static page (if mode=none)
  sortOrder:        Int?                     // Rail order
}

// Sidebar behavior modes
SidebarMode: Choice <sealed>
NoneSidebarMode: SidebarMode { none }       // No sidebar, just content
ListSidebarMode: SidebarMode { list }       // Flat list of objects
TreeSidebarMode: SidebarMode { tree }       // Hierarchical tree
CustomSidebarMode: SidebarMode { custom }   // Custom block config
```

```xeto
// ont.app/workspace.xeto (updated)

Workspace: OntEntity {
  workspace
  dis:           Str
  description:   Str?
  shellLayout:   ShellLayout?               // Layout configuration
  theme:         ThemeConfig?               // Theme settings
  apps:          Query<of:App, via:"workspaceRef">  // Installed apps
  defaultApp:    Ref?<of:App>               // Initial active app
  dashboards:    Query<of:Dashboard, via:"workspaceRef">
  createdAt:     DateTime?
  updatedAt:     DateTime?
}
```

### Step 2: Shell Context

```typescript
// app/shell/context/shell-context.tsx

interface ShellState {
  // Active app in rail
  activeApp: App | null;
  setActiveApp: (app: App) => void;
  
  // Selected object in sidebar
  selectedObject: OntEntity | null;
  setSelectedObject: (obj: OntEntity | null) => void;
  
  // Sidebar state
  sidebarCollapsed: boolean;
  toggleSidebar: () => void;
  
  // Secondary panels
  secondarySidebarContent: Block[] | null;
  setSecondarySidebar: (content: Block[] | null) => void;
}

const ShellContext = createContext<ShellState | null>(null);

export function ShellProvider({ workspace, children }: Props) {
  const [activeApp, setActiveApp] = useState<App | null>(
    workspace.defaultApp ?? workspace.apps[0] ?? null
  );
  const [selectedObject, setSelectedObject] = useState<OntEntity | null>(null);
  const [sidebarCollapsed, setSidebarCollapsed] = useState(false);
  
  // Reset selected object when app changes
  useEffect(() => {
    setSelectedObject(null);
  }, [activeApp]);
  
  return (
    <ShellContext.Provider value={{
      activeApp,
      setActiveApp,
      selectedObject,
      setSelectedObject,
      sidebarCollapsed,
      toggleSidebar: () => setSidebarCollapsed(prev => !prev),
    }}>
      {children}
    </ShellContext.Provider>
  );
}
```

### Step 3: Shell Component

```typescript
// app/shell/shell.tsx

export function Shell({ workspace, children }: ShellProps) {
  const layout = workspace.shellLayout ?? defaultLayout;
  
  return (
    <ShellProvider workspace={workspace}>
      <div className="h-screen flex flex-col">
        {/* Header */}
        {layout.header && <HeaderRegion workspace={workspace} />}
        
        <div className="flex-1 flex overflow-hidden">
          {/* Rail */}
          {layout.rail && <RailRegion />}
          
          {/* Primary Sidebar - driven by active app */}
          {layout.primarySidebar && <PrimarySidebarRegion />}
          
          {/* Main Content */}
          <div className="flex-1 flex flex-col overflow-hidden">
            {layout.toolbar && <ToolbarRegion />}
            <ContentRegion>{children}</ContentRegion>
            {layout.drawer && <DrawerRegion />}
          </div>
          
          {/* Secondary Sidebar */}
          {layout.secondarySidebar && <SecondarySidebarRegion />}
        </div>
      </div>
    </ShellProvider>
  );
}
```

### Step 4: Rail Component

```typescript
// app/shell/regions/rail.tsx

export function RailRegion() {
  const { activeApp, setActiveApp } = useShell();
  const { data: apps } = useWorkspaceApps();
  
  return (
    <aside className="w-14 border-r flex flex-col items-center py-2 gap-1">
      {apps?.map(app => (
        <button
          key={app.id}
          onClick={() => setActiveApp(app)}
          className={cn(
            "w-10 h-10 rounded-lg flex items-center justify-center",
            "hover:bg-accent transition-colors",
            activeApp?.id === app.id && "bg-accent text-accent-foreground"
          )}
          title={app.dis}
        >
          <Icon name={app.icon} className="w-5 h-5" />
        </button>
      ))}
    </aside>
  );
}
```

### Step 5: Dynamic Sidebar

```typescript
// app/shell/regions/sidebar.tsx

export function PrimarySidebarRegion() {
  const { activeApp, sidebarCollapsed } = useShell();
  
  if (!activeApp || sidebarCollapsed) return null;
  
  // Render based on app's sidebar mode
  switch (activeApp.sidebarMode) {
    case "none":
      return null;
    case "list":
      return <ListSidebar app={activeApp} />;
    case "tree":
      return <TreeSidebar app={activeApp} />;
    case "custom":
      return <CustomSidebar app={activeApp} />;
  }
}

function ListSidebar({ app }: { app: App }) {
  const { selectedObject, setSelectedObject } = useShell();
  const { data: items, isLoading } = useSidebarObjects(app.objectQuery);
  
  if (isLoading) return <SidebarSkeleton />;
  
  return (
    <aside className="w-[280px] border-r overflow-y-auto">
      <div className="p-2">
        <h3 className="px-2 py-1 text-sm font-medium text-muted-foreground">
          {app.dis}
        </h3>
        <nav className="space-y-1">
          {items?.map(item => (
            <SidebarItem
              key={item.id}
              item={item}
              template={app.itemTemplate}
              selected={selectedObject?.id === item.id}
              onClick={() => setSelectedObject(item)}
            />
          ))}
        </nav>
      </div>
    </aside>
  );
}

function SidebarItem({ item, template, selected, onClick }) {
  // If template provided, use BlockRenderer
  // Otherwise, default rendering
  if (template) {
    return (
      <BlockRenderer 
        config={[template]} 
        scope={{ item }}
        onClick={onClick}
        className={cn(selected && "bg-accent")}
      />
    );
  }
  
  return (
    <button
      onClick={onClick}
      className={cn(
        "w-full px-2 py-1.5 text-left text-sm rounded-md",
        "hover:bg-accent transition-colors",
        selected && "bg-accent"
      )}
    >
      {item.dis}
    </button>
  );
}
```

### Step 6: Content Rendering

```typescript
// app/shell/regions/content.tsx

export function ContentRegion({ children }: { children: ReactNode }) {
  const { activeApp, selectedObject } = useShell();
  
  // If no app, render children (fallback)
  if (!activeApp) {
    return <main className="flex-1 overflow-auto p-4">{children}</main>;
  }
  
  // App with sidebar mode "none" - render defaultPage
  if (activeApp.sidebarMode === "none" && activeApp.defaultPage) {
    return (
      <main className="flex-1 overflow-auto">
        <PageRenderer pageRef={activeApp.defaultPage} />
      </main>
    );
  }
  
  // App with objects - render selected object via template
  if (selectedObject && activeApp.contentTemplate) {
    return (
      <main className="flex-1 overflow-auto">
        <BlockRenderer 
          config={[activeApp.contentTemplate]}
          scope={{ object: selectedObject }}
        />
      </main>
    );
  }
  
  // No selection - show placeholder or children
  return (
    <main className="flex-1 overflow-auto p-4">
      {children ?? <EmptyState message="Select an item from the sidebar" />}
    </main>
  );
}
```

## IDE-like Features (Future)

These can be layered on:

- [ ] **Resizable panes**: drag to resize sidebar widths
- [ ] **Panel system**: tabbed panels in secondary sidebar
- [ ] **Split views**: multiple content panes
- [ ] **Persisted layout**: save user's preferred sizes/collapsed state
- [ ] **Command palette**: `Cmd+K` quick actions
- [ ] **Keyboard navigation**: arrow keys in sidebar, shortcuts

## Acceptance Criteria

- [ ] AC-1: Workspace `shellLayout` controls which regions are visible
- [ ] AC-2: Rail displays installed apps with icons
- [ ] AC-3: Clicking app in rail changes active app
- [ ] AC-4: Active app's `sidebarMode` controls sidebar rendering
- [ ] AC-5: `objectQuery` fetches items for sidebar
- [ ] AC-6: Selecting sidebar item renders via `contentTemplate`
- [ ] AC-7: Apps with `sidebarMode: none` render `defaultPage`
- [ ] AC-8: Custom sidebar mode renders `sidebarConfig` blocks

## Test Cases

### Unit Tests

1. ✓ Shell renders with minimal workspace config
2. ✓ Rail shows all workspace apps in sortOrder
3. ✓ Switching apps updates activeApp context
4. ✓ Sidebar mode determines sidebar component

### Integration Tests

1. ✓ objectQuery fetches dashboards for DashboardApp
2. ✓ Selecting dashboard renders via contentTemplate
3. ✓ Custom sidebar renders block config

### E2E Tests

1. ✓ Navigate to workspace → shell renders
2. ✓ Click app in rail → sidebar updates
3. ✓ Click sidebar item → content updates
4. ✓ Collapse/expand sidebar persists

## Test Page

`/test/m7` - Shell configurations:
- Minimal shell (no rail, no sidebar)
- Dashboard app (list sidebar)
- Settings app (no sidebar)
- Custom app (custom sidebar blocks)

## Dependencies

- **Requires:** M4 (Block System), M5 (Data Layer)
- **Enables:** M8 (Layout Blocks), Workspaces feature

## Duration

Estimated: 2-3 sessions

---

## Notes

- Shell is config-driven, not hard-coded
- Apps are modular: add new app = add record + optional templates
- Sidebar can display any OntEntity type
- Content templates get `object` in scope
- User layout prefs stored in localStorage (later: user record)
