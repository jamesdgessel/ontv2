# Xeto Library: ont.app

> Application entities for workspaces, dashboards, and widgets.

---

## Overview

`ont.app` defines the core application entities that make up the Jammie UI. This includes workspaces, dashboards, widgets, and their configurations.

## Key Principles

1. **Inherit globals from OntEntity** - Never repeat `dis`, `createdAt`, etc.
2. **Use Choice for type enums** - Enables marker-based filtering
3. **Define bidirectional queries** - Both forward and inverse
4. **Single definition for value types** - Import from `ont.os`

## Library Pragma

```xeto
// ont.app/lib.xeto
pragma: Lib <
  doc: "Ontologent application entities"
  version: "0.1.0"
  depends: {
    { lib: "sys", versions: "5.0.x" }
    { lib: "ont.os", versions: "0.1.x" }
  }
  org: {
    dis: "Ontologent"
    uri: "https://ontologent.com"
  }
>
```

## Entity Hierarchy

```
OntEntity (ont.os) - provides globals: dis, description, icon, createdAt, etc.
├── Workspace
│   └── dashboards → Dashboard[]
├── Dashboard
│   ├── workspaceRef → Workspace
│   ├── workspace ← Query (inverse)
│   └── widgets → Widget[]
├── Widget
│   ├── dashboardRef → Dashboard
│   └── dashboard ← Query (inverse)
├── WorkspaceItem (pages)
│   └── workspaceRef → Workspace
└── DataSource
    └── workspaceRef → Workspace
```

## Specs

### Workspace

```xeto
// ont.app/workspace.xeto

// Top-level container for user work.
// Contains dashboards and preferences.
Workspace: OntEntity {
  workspace                                              // Marker for filtering
  dis: Str                                               // Override: make required
  // description, icon, createdAt, updatedAt - inherited from globals
  
  shellConfig:   ShellConfig?                            // Shell layout config
  defaultAgent:  Ref?<of:Agent>                          // Default AI agent
  theme:         ThemeConfig?                            // Workspace theme
  
  // Bidirectional queries
  dashboards:    Query<of:Dashboard, inverse:"ont.app::Dashboard.workspace">
  items:         Query<of:WorkspaceItem, inverse:"ont.app::WorkspaceItem.workspace">
  conversations: Query<of:Conversation, inverse:"ont.ai::Conversation.workspace">
}
```

### Dashboard

```xeto
// ont.app/dashboard.xeto

// A dashboard containing widgets.
Dashboard: OntEntity {
  dashboard                                              // Marker
  dis: Str                                               // Override: make required
  // description, icon, sortOrder, createdAt, updatedAt - inherited
  
  workspaceRef: Ref<of:Workspace>                        // Parent workspace
  layout:       DashboardLayout?                         // Grid layout config
  route:        Str?                                     // URL route
  
  // Bidirectional queries
  workspace: Query<of:Workspace, via:"workspaceRef">     // Navigate to parent
  widgets:   Query<of:Widget, inverse:"ont.app::Widget.dashboard">
}

DashboardLayout: Dict {
  columns:   Int "12"                                    // Grid columns
  rowHeight: Int "80"                                    // Row height in px
  gap:       Int "4"                                     // Gap between widgets
}
```

### Widget

```xeto
// ont.app/widget.xeto

// A widget on a dashboard.
Widget: OntEntity {
  widget                                                 // Marker
  // dis, icon, sortOrder, createdAt, updatedAt - inherited
  
  dashboardRef: Ref<of:Dashboard>                        // Parent dashboard
  widgetType:   WidgetType                               // Widget type (Choice)
  position:     GridPosition                             // Grid position (from ont.os)
  config:       WidgetConfig?                            // Type-specific config
  
  // Bidirectional query
  dashboard: Query<of:Dashboard, via:"dashboardRef">     // Navigate to parent
}
```

### Widget Types (Choice Pattern)

**CRITICAL:** Use Choice, not Enum, for type classification. This enables marker-based filtering.

```xeto
// ont.app/widget-types.xeto

// Widget type classification using Choice pattern.
// Each subtype adds a marker tag for filtering.
WidgetType: Choice

ChartWidget: WidgetType { chartWidget }    // readAll(widget and chartWidget)
TableWidget: WidgetType { tableWidget }    // readAll(widget and tableWidget)
CardWidget: WidgetType { cardWidget }      // readAll(widget and cardWidget)
StatWidget: WidgetType { statWidget }      // readAll(widget and statWidget)
BlockWidget: WidgetType { blockWidget }    // readAll(widget and blockWidget)
```

**Why Choice over Enum:**
- Enum: `widgetType: "chart"` - can only filter by string match
- Choice: `chartWidget` marker - can filter: `readAll(widget and chartWidget)`

### Widget Config

```xeto
// ont.app/widget-config.xeto

// Base widget configuration.
WidgetConfig: Dict <abstract>

// Chart widget configuration.
ChartWidgetConfig: WidgetConfig {
  chartType:   ChartType                                 // Chart subtype
  dataSource:  Ref<of:DataSource>
  xAxis:       Str
  yAxis:       Str
  groupBy:     Str?
}

// Chart type using Choice pattern
ChartType: Choice
LineChart: ChartType { lineChart }
BarChart: ChartType { barChart }
AreaChart: ChartType { areaChart }
PieChart: ChartType { pieChart }
ScatterChart: ChartType { scatterChart }
DonutChart: ChartType { donutChart }

// Table widget configuration.
TableWidgetConfig: WidgetConfig {
  dataSource: Ref<of:DataSource>
  columns:    List<of:TableColumn>
  pageSize:   Int "10"
  sortable:   Bool "true"
}

TableColumn: Dict {
  field:  Str
  label:  Str?
  width:  Int?
  align:  ColumnAlign?
}

// Column alignment using Choice
ColumnAlign: Choice
LeftAlign: ColumnAlign { leftAlign }
CenterAlign: ColumnAlign { centerAlign }
RightAlign: ColumnAlign { rightAlign }

// Block widget configuration.
BlockWidgetConfig: WidgetConfig {
  blocks: List<of:Dict>                                  // Block JSON config
}
```

### Shell Config

```xeto
// ont.app/shell-config.xeto

// App shell layout configuration.
ShellConfig: Dict {
  header:           Dict?                                // Header block config
  rail:             Dict?                                // Rail block config
  primarySidebar:   Dict?                                // Primary sidebar
  toolbar:          Dict?                                // Content toolbar
  secondarySidebar: Dict?                                // Secondary sidebar
  bottomDrawer:     Dict?                                // Bottom drawer
  contentLayout:    ContentLayout?                       // Content area
}

ContentLayout: Dict {
  direction: LayoutDirection?
  padding:   Int?
  gap:       Int?
}

// Layout direction using Choice
LayoutDirection: Choice
RowLayout: LayoutDirection { rowLayout }
ColumnLayout: LayoutDirection { columnLayout }
```

### Workspace Item (Pages)

```xeto
// ont.app/workspace-item.xeto

// A page or item in a workspace (not a dashboard).
WorkspaceItem: OntEntity {
  workspaceItem
  dis: Str                                               // Override: required
  // icon, sortOrder, createdAt, updatedAt - inherited
  
  workspaceRef: Ref<of:Workspace>
  itemType:     WorkspaceItemType
  route:        Str                                      // URL route
  config:       List<of:Dict>                            // Block config JSON
  
  // Bidirectional query
  workspace: Query<of:Workspace, via:"workspaceRef">
}

// Item type using Choice
WorkspaceItemType: Choice
PageItem: WorkspaceItemType { pageItem }
SettingsItem: WorkspaceItemType { settingsItem }
SearchItem: WorkspaceItemType { searchItem }
```

### Data Source

```xeto
// ont.app/data-source.xeto

// A data source for widgets and blocks.
DataSource: OntEntity {
  dataSource
  dis: Str                                               // Override: required
  // description, createdAt, updatedAt - inherited
  
  workspaceRef: Ref<of:Workspace>
  sourceType:   DataSourceType
  config:       DataSourceConfig
  
  // Bidirectional query
  workspace: Query<of:Workspace, via:"workspaceRef">
}

// Source type using Choice
DataSourceType: Choice
AxonSource: DataSourceType { axonSource }
RestSource: DataSourceType { restSource }
MockSource: DataSourceType { mockSource }
GraphqlSource: DataSourceType { graphqlSource }

DataSourceConfig: Dict {
  // For axon
  query: Str?
  // For rest
  url:     Str?
  method:  HttpMethod?
  headers: Dict?
  // For mock
  data:    List?<of:Dict>
}

// HTTP method using Choice
HttpMethod: Choice
GetMethod: HttpMethod { getMethod }
PostMethod: HttpMethod { postMethod }
PutMethod: HttpMethod { putMethod }
DeleteMethod: HttpMethod { deleteMethod }
```

### Theme Config

```xeto
// ont.app/theme-config.xeto

ThemeConfig: Dict {
  mode:       ThemeMode?
  primary:    Str?                                       // Primary color
  background: Str?                                       // Background color
  accent:     Str?                                       // Accent color
  font:       Str?                                       // Font family
}

// Theme mode using Choice
ThemeMode: Choice
LightTheme: ThemeMode { lightTheme }
DarkTheme: ThemeMode { darkTheme }
SystemTheme: ThemeMode { systemTheme }
```

## Instances

```xeto
// ont.app/instances.xeto

// Default workspace template
@default-workspace: Workspace {
  dis: "New Workspace"
  description: "A blank workspace"
}

// Starter dashboard
@starter-dashboard: Dashboard {
  dis: "Overview"
  layout: DashboardLayout { columns: 12, rowHeight: 80, gap: 4 }
}

// Default shell config
@default-shell: ShellConfig {
  header: {
    id: "header"
    type: "header"
    children: [{
      id: "logo"
      type: "text"
      props: { content: "Jammie", variant: "h3" }
    }]
  }
}
```

## File Structure

```
ont.app/
├── lib.xeto           # Library pragma
├── workspace.xeto     # Workspace spec
├── dashboard.xeto     # Dashboard spec
├── widget.xeto        # Widget specs
├── widget-types.xeto  # Widget type choices
├── widget-config.xeto # Widget configs
├── shell-config.xeto  # Shell config
├── workspace-item.xeto # Pages
├── data-source.xeto   # Data sources
├── theme-config.xeto  # Theme config
└── instances.xeto     # Default instances
```

## Generated TypeScript

```typescript
// generated/types/ont-app.ts

interface Workspace extends OntEntity {
  workspace: true;
  dis: string;  // Required (overridden from global)
  shellConfig?: ShellConfig;
  defaultAgent?: string;
  theme?: ThemeConfig;
}

interface Dashboard extends OntEntity {
  dashboard: true;
  dis: string;  // Required
  workspaceRef: string;
  layout?: DashboardLayout;
  route?: string;
}

interface Widget extends OntEntity {
  widget: true;
  dashboardRef: string;
  widgetType: WidgetTypeMarker;
  position: GridPosition;
  config?: WidgetConfig;
}

// Choice generates union of marker types
type WidgetTypeMarker = 
  | { chartWidget: true }
  | { tableWidget: true }
  | { cardWidget: true }
  | { statWidget: true }
  | { blockWidget: true };
```

## Axon Operations

### Object Creation Pattern

**CRITICAL:** Always use `instantiate()` first to prefill spec defaults, then merge overrides.

```axon
// ✅ CORRECT - instantiate ensures all defaults are applied
instantiate(@ont.app::Workspace).merge({
  dis: "My Workspace"
}) |> commit

// ❌ WRONG - raw dict misses spec defaults
{ spec: @ont.app::Workspace, dis: "My Workspace" } |> commit
```

### Create Workspace

```axon
instantiate(@ont.app::Workspace).merge({
  dis: "My Workspace",
  createdAt: now()
}) |> commit
```

### Create Dashboard

```axon
instantiate(@ont.app::Dashboard).merge({
  dis: "Overview",
  workspaceRef: @workspace-1,
  layout: { columns: 12, rowHeight: 80, gap: 4 },
  createdAt: now()
}) |> commit
```

### Query with Choice Filtering

```axon
// Find all chart widgets
readAll(widget and chartWidget)

// Find all table widgets in a dashboard
readAll(widget and tableWidget and dashboardRef==@dashboard-1)

// Find all axon data sources
readAll(dataSource and axonSource)
```

### Bidirectional Navigation

```axon
// From workspace to dashboards
readById(@workspace-1).queryAll(@ont.app::Workspace.dashboards)

// From dashboard to workspace (inverse)
readById(@dashboard-1).queryAll(@ont.app::Dashboard.workspace)
```

## Dependencies

- `ont.os` (0.1.x) - Base entities with globals

## Build Order

After `ont.os`:

```bash
bin/xeto compile src/xeto/ont.app
```

---

## Best Practices

### DO ✓

1. **Use Choice for any type/status/mode enum** - Enables `readAll(x and marker)` queries
2. **Define bidirectional queries** - Both `via:` and `inverse:` for navigation
3. **Override globals to make required** - `dis: Str` (no `?`) when needed
4. **Use value types from ont.os** - Don't redefine `GridPosition`
5. **Add marker tags** - Every entity type needs a marker for filtering

### DON'T ✗

1. **Never use Enum for filterable types** - Use Choice instead
2. **Never repeat global slots** - They're inherited from `OntEntity`
3. **Never define GridPosition again** - It's in `ont.os`
4. **Never omit inverse queries** - Always define both directions

---

## Anti-Pattern Examples

### ❌ WRONG: Using Enum

```xeto
// BAD - can't filter by marker
WidgetType: Enum { chart, table, card, stat, block }

Widget: OntEntity {
  widgetType: WidgetType  // widgetType: "chart" - no marker filtering
}
```

### ✅ CORRECT: Using Choice

```xeto
// GOOD - each subtype adds a marker
WidgetType: Choice
ChartWidget: WidgetType { chartWidget }

Widget: OntEntity {
  widgetType: WidgetType  // chartWidget marker - readAll(widget and chartWidget)
}
```

### ❌ WRONG: Missing inverse query

```xeto
// BAD - can only navigate one direction
Workspace: OntEntity {
  dashboards: Query<of:Dashboard, via:"workspaceRef">
}
Dashboard: OntEntity {
  workspaceRef: Ref<of:Workspace>
  // No way to navigate back to workspace via query!
}
```

### ✅ CORRECT: Bidirectional queries

```xeto
// GOOD - navigate both directions
Workspace: OntEntity {
  dashboards: Query<of:Dashboard, inverse:"ont.app::Dashboard.workspace">
}
Dashboard: OntEntity {
  workspaceRef: Ref<of:Workspace>
  workspace: Query<of:Workspace, via:"workspaceRef">
}
```

