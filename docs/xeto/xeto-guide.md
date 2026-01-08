# Xeto Comprehensive Guide

> LLM: Reference this guide when implementing ANY Xeto specs. Covers all sys types, patterns, and common mistakes.

---

## Table of Contents

1. [Core Types](#core-types)
2. [Specs (Type Definitions)](#specs-type-definitions)
3. [Slots vs Meta](#slots-vs-meta)
4. [Globals](#globals)
5. [Choice vs Enum](#choice-vs-enum)
6. [Queries](#queries)
7. [Mixins](#mixins)
8. [Instances](#instances)
9. [Constraints](#constraints)
10. [Comps (Components)](#comps-components)
11. [Common Mistakes](#common-mistakes)
12. [Quick Reference](#quick-reference)

---

## Core Types

### Type Hierarchy

```
sys::Obj                    # Root of all types
├── sys::Scalar             # Atomic values (strings)
│   ├── sys::Marker         # Boolean tag (✓)
│   ├── sys::Str            # String
│   ├── sys::Bool           # true/false
│   ├── sys::Number         # Numeric with optional unit
│   ├── sys::Int            # Integer
│   ├── sys::Float          # Floating point
│   ├── sys::Duration       # Time duration
│   ├── sys::Date           # Date only
│   ├── sys::Time           # Time only
│   ├── sys::DateTime       # Date + time + timezone
│   ├── sys::Uri            # URI string
│   ├── sys::Ref            # Reference to another entity
│   ├── sys::Version        # Semantic version
│   └── sys::Enum           # Enumerated string values
├── sys::Seq                # Ordered collection
│   ├── sys::Dict           # Key-value pairs (JSON object)
│   └── sys::List           # Ordered list
├── sys::Choice             # Exclusive marker selection
├── sys::Query              # Named data set definition
├── sys::Func               # Function signature
├── sys::Interface          # Abstract interface
└── sys::Entity             # Dict with id + spec
```

### When to Use Each Type

| Type | Use Case | Example |
|------|----------|---------|
| `Marker` | Boolean flags, tags | `archived`, `active`, `dashboard` |
| `Str` | Text values | `dis: Str`, `description: Str?` |
| `Int` | Whole numbers | `sortOrder: Int`, `count: Int` |
| `Number` | Numbers with units | `temperature: Number <quantity:"temperature">` |
| `Bool` | Explicit true/false | `enabled: Bool "true"` |
| `DateTime` | Timestamps | `createdAt: DateTime?` |
| `Ref` | Foreign key | `workspaceRef: Ref<of:Workspace>` |
| `List` | Ordered collection | `tags: List<of:Str>` |
| `Dict` | Nested object | `config: Dict` |
| `Entity` | Persistable record | `Workspace: Entity { ... }` |
| `Choice` | Exclusive selection | `MessageRole: Choice` |
| `Enum` | Closed string set | `Status: Enum { active, inactive }` |
| `Query` | Relationship | `dashboards: Query<of:Dashboard, via:"workspaceRef">` |

### Marker vs Bool

```xeto
// ❌ WRONG - Bool for presence/absence
MyEntity: Entity {
  isArchived: Bool?     // Wastes space, unclear semantics
  isActive: Bool "true" // Default true is confusing
}

// ✅ CORRECT - Marker for presence/absence
MyEntity: Entity {
  archived: Marker?     // Present = archived, absent = not
  active: Marker?       // Present = active, absent = not
}
```

**Rule:** Use `Marker` for binary presence/absence. Use `Bool` only when you need explicit true/false/null semantics.

### Ref Typing

```xeto
// ❌ WRONG - Untyped ref
MyEntity: Entity {
  parentRef: Ref          // What type? No validation
}

// ✅ CORRECT - Typed ref with of
MyEntity: Entity {
  parentRef: Ref<of:MyEntity>    // Single reference
  multiRef: MultiRef<of:Tag>     // Multiple references
}
```

### List Typing

```xeto
// ❌ WRONG - Untyped list
MyEntity: Entity {
  items: List             // What's in it? No validation
}

// ✅ CORRECT - Typed list with of
MyEntity: Entity {
  items: List<of:Str>                 // List of strings
  refs: List<of:Ref<of:Item>>         // List of refs to Item
}
```

---

## Specs (Type Definitions)

### Syntax

```xeto
SpecName: BaseType <meta1, meta2:"value"> {
  slotA: Type <slotMeta1>
  slotB: Type?              // Optional (maybe type)
  slotC: Type "default"     // With default value
}
```

### Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Spec names | UpperCamelCase | `Workspace`, `DashboardWidget` |
| Slot names | lowerCamelCase | `workspaceRef`, `createdAt` |
| Marker tags | lowerCamelCase | `archived`, `dashboard` |
| Lib names | lowercase.dotted | `ont.app`, `ont.ai` |

### Scalars vs Dicts

```xeto
// Scalar - atomic value encoded as string
SocialSecurityNumber: Scalar <pattern:"\\d{3}-\\d{2}-\\d{4}">

// Dict - compound type with slots
Person: Dict {
  name: Str
  age: Int?
}

// Entity - Dict with id (persistable)
Workspace: Entity {
  dis: Str
  dashboards: Query<of:Dashboard>
}
```

---

## Slots vs Meta

### When to Use Slots

Slots define **data fields** that instances will have:

```xeto
Workspace: Entity {
  dis: Str              // ✅ Data field - instances have this
  description: Str?     // ✅ Data field
  createdAt: DateTime?  // ✅ Data field
}
```

### When to Use Meta

Meta defines **type metadata** that describes the spec itself:

```xeto
Workspace: Entity <
  abstract,                    // ✅ Can't instantiate directly
  sealed,                      // ✅ Can't subtype
  icon:"layout-dashboard",     // ✅ UI hint for spec
  doc:"Container for dashboards"  // ✅ Documentation
> {
  dis: Str
}
```

### Common Meta Tags

| Meta | Purpose | Example |
|------|---------|---------|
| `abstract` | Cannot instantiate | `BaseEntity: Dict <abstract>` |
| `sealed` | Cannot subtype | `Status: Enum <sealed>` |
| `doc` | Documentation | `<doc:"Description here">` |
| `icon` | UI display icon | `<icon:"user">` |
| `noInherit` | Don't inherit to subtypes | `<noInherit>` |

### Slot Meta

Slots can have their own meta:

```xeto
MyEntity: Entity {
  // Slot meta for validation and hints
  age: Number <minVal:0, maxVal:150, doc:"Age in years">
  
  // Fixed value
  kind: Str <fixed> "sensor"
  
  // Global slot (see Globals section)
  *commonTag: Marker
}
```

---

## Globals

### What Are Globals?

Globals enforce **consistent slot definitions** across all subtypes. Define once, enforce everywhere.

### Syntax

```xeto
// Using * prefix (preferred)
MyBase: Entity {
  *commonSlot: Type
}

// Equivalent: using <global> meta
MyBase: Entity {
  commonSlot: Type <global>
}
```

### Use Case: Consistent Terminology

```xeto
// ✅ CORRECT - Define globals once in base type
OntEntity: Entity <abstract> {
  ont                          // Marker for all ont entities
  *dis: Str?                   // All subtypes can have display name
  *description: Str?           // All subtypes can have description
  *createdAt: DateTime?        // Consistent timestamp
  *updatedAt: DateTime?        // Consistent timestamp
  *sortOrder: Int?             // All can be ordered
  *archived: Marker?           // Soft delete marker
  *icon: Str?                  // Lucide icon name
  *color: Str?                 // Theme color
}

// Subtypes inherit globals - DON'T repeat them
Workspace: OntEntity {
  workspace                    // Type marker
  dis: Str                     // Override: make required (was optional)
  shellConfig: ShellConfig?    // New slot specific to Workspace
  // createdAt, updatedAt etc inherited automatically
}
```

### When to Use Globals

| Scenario | Use Global? | Reason |
|----------|-------------|--------|
| Slot appears in 2+ subtypes | ✅ Yes | Ensure consistent typing |
| Slot is subtype-specific | ❌ No | Regular slot |
| Audit timestamps | ✅ Yes | `*createdAt`, `*updatedAt` |
| Display name | ✅ Yes | `*dis` |
| Sort ordering | ✅ Yes | `*sortOrder` |
| Soft delete | ✅ Yes | `*archived` |

### Global Covariance

Subtypes can **narrow** but not **widen** global types:

```xeto
Base: Entity {
  *value: Number?         // Optional number
}

// ✅ OK - narrowing (making required)
Sub1: Base {
  value: Number           // Now required
}

// ✅ OK - narrowing (more specific type)
Sub2: Base {
  value: Int              // Int is subtype of Number
}

// ❌ ERROR - widening
Sub3: Base {
  value: Str              // Str is not subtype of Number
}
```

---

## Choice vs Enum

### Key Difference

| Feature | Enum | Choice |
|---------|------|--------|
| Extensible | ❌ No (sealed) | ✅ Yes |
| Query by marker | ❌ No | ✅ Yes |
| Instance value | String | Marker tag(s) |
| Use case | Closed string set | Filterable types |

### When to Use Enum

Use `Enum` for **closed string values** that won't change:

```xeto
// ✅ Good Enum use - fixed HTTP methods
HttpMethod: Enum {
  get
  post
  put
  delete
  patch
}

// Usage in instance
@my-source: DataSource { method: HttpMethod "post" }
```

### When to Use Choice

Use `Choice` when you need **marker-based filtering**:

```xeto
// ❌ WRONG - Can't query by role
MessageRole: Enum { user, assistant, system, tool }
// Instance: { role: "user" }
// Query: readAll(message) - can't filter by role!

// ✅ CORRECT - Enables marker-based queries
MessageRole: Choice
UserRole: MessageRole { userRole }
AssistantRole: MessageRole { assistantRole }
SystemRole: MessageRole { systemRole }
ToolRole: MessageRole { toolRole }

// Instance: { userRole }
// Query: readAll(message and userRole) ✅
```

### Choice Pattern in Detail

```xeto
// 1. Define the choice root
WidgetType: Choice

// 2. Define subtypes with marker slots
ChartWidget: WidgetType { chartWidget }
TableWidget: WidgetType { tableWidget }
TextWidget: WidgetType { textWidget }

// 3. Reference in entity
Widget: OntEntity {
  widget
  widgetType: WidgetType        // Required: exactly one
  chartType: ChartType?         // Optional: zero or one
}

// 4. Instances get the marker
@my-widget: Widget { chartWidget, dis:"Sales Chart" }

// 5. Query by marker
// Axon: readAll(widget and chartWidget)
```

### MultiChoice

For non-exclusive selections:

```xeto
Feature: Choice

DarkMode: Feature { darkMode }
Analytics: Feature { analytics }
Notifications: Feature { notifications }

App: Entity {
  features: Feature <multiChoice>  // Can have multiple
}

// Instance can have multiple
@my-app: App { darkMode, analytics }
```

---

## Queries

### What Are Queries?

Queries define **relationships** between entities that can be navigated.

### Query via (Forward)

Navigate **from child to parent**:

```xeto
Dashboard: OntEntity {
  workspaceRef: Ref<of:Workspace>
  
  // Navigate to parent workspace
  workspace: Query<of:Workspace, via:"workspaceRef">
}
```

### Query inverse (Reverse)

Navigate **from parent to children**:

```xeto
Workspace: OntEntity {
  // Find all dashboards that reference this workspace
  dashboards: Query<of:Dashboard, inverse:"ont.app::Dashboard.workspace">
}
```

### Query via with + (Transitive)

Follow chain of references:

```xeto
Equip: Entity {
  equipRef: Ref?<of:Equip>
  
  // Follow equipRef chain upward
  parentEquips: Query<of:Equip, via:"equipRef+">
}
```

### Bidirectional Pattern (ALWAYS USE)

```xeto
// Parent
Workspace: OntEntity {
  dashboards: Query<of:Dashboard, inverse:"ont.app::Dashboard.workspace">
}

// Child
Dashboard: OntEntity {
  workspaceRef: Ref<of:Workspace>
  workspace: Query<of:Workspace, via:"workspaceRef">
}
```

### Query Summary

| Type | Direction | Use | Example |
|------|-----------|-----|---------|
| `via:` | Child → Parent | Navigate to parent | `workspace: Query<via:"workspaceRef">` |
| `inverse:` | Parent → Children | Find children | `dashboards: Query<inverse:"...">` |
| `via:"ref+"` | Transitive | Follow chain | `parents: Query<via:"parentRef+">` |

---

## Mixins

### What Are Mixins?

Mixins **extend existing specs** with new meta or slots via late binding.

### Syntax

```xeto
// Add meta to existing spec
+ExistingSpec <newMeta:"value">

// Add slot meta
+ExistingSpec {
  existingSlot: <newSlotMeta>
}

// Add new slot
+ExistingSpec {
  newSlot: Type
}
```

### Use Case: Extending sys::Spec

Add new meta tags available on all specs:

```xeto
// In your lib
+Spec {
  myCustomMeta: Str?
}

// Now usable
MyEntity: Entity <myCustomMeta:"value"> {
  ...
}
```

### Use Case: Adding Slots to External Types

```xeto
// Add slot to type from another lib
+ph::Site {
  customField: Str?
}
```

### Mixin Rules

- ❌ Cannot add globals in mixins
- ❌ Cannot remove slots
- ✅ Can add meta to spec
- ✅ Can add meta to existing slots
- ✅ Can add new slots

---

## Instances

### Syntax

```xeto
@instance-id: SpecType {
  slotA: "value"
  slotB: 123
  marker
}
```

### Instance IDs

```xeto
// Lib instances - qname format
@my-workspace: Workspace { dis:"My Workspace" }
// Full ID: ont.app::my-workspace

// Rules:
// - Must start with lowercase
// - Cannot contain ::
// - Unique within lib
```

### Default Values

```xeto
// Define spec with defaults
Widget: OntEntity {
  sortOrder: Int "0"
  enabled: Bool "true"
}

// Instance inherits defaults
@my-widget: Widget {
  dis: "My Widget"
  // sortOrder defaults to 0
  // enabled defaults to true
}
```

### Nested Instances

```xeto
// Nested with slot names only
@toolbar: Toolbar {
  save: Button { text:"Save" }
  exit: Button { text:"Exit" }
}

// Nested with IDs (first-class instances)
@toolbar: Toolbar {
  save @save-btn: Button { text:"Save" }
  exit @exit-btn: Button { text:"Exit" }
}
```

---

## Constraints

### Number Constraints

```xeto
MyEntity: Entity {
  percent: Number <minVal:0, maxVal:100, unit:"%">
  temp: Number <quantity:"temperature">
  power: Number <unit:"kW">
}
```

### String Constraints

```xeto
MyEntity: Entity {
  name: Str <nonEmpty>
  phone: Str <minVal:7, maxVal:15>
  email: Str <pattern:"[^@]+@[^@]+\\.[^@]+">
}
```

### List Constraints

```xeto
MyEntity: Entity {
  tags: List <nonEmpty>
  items: List <minSize:1, maxSize:10>
}
```

### Fixed Values

```xeto
MyEntity: Entity {
  kind: Str <fixed> "sensor"  // All instances must have "sensor"
}
```

### Custom Scalar with Pattern

```xeto
// Define reusable constrained type
SlugStr: Scalar <pattern:"[a-z0-9-]+">

MyEntity: Entity {
  slug: SlugStr  // Validates against pattern
}
```

---

## Comps & Flat Architecture

> **CRITICAL PRINCIPLE:** All entities are FLAT records linked via Refs. Never embed children as nested JSON.

### The sys.comp Pattern

`sys.comp::Comp` demonstrates the canonical pattern for composable structures:

```xeto
// sys.comp/types.xeto
Comp: Dict {
  parentRef: Ref?<of:Comp>  // Links to parent (flat!)
  compName: Str?            // Name within parent
  links: Links?             // Dataflow connections via refs
}

Link: Dict {
  fromRef: Ref              // Reference to source (flat!)
  fromSlot: Str             // Slot name
}
```

**Key insight:** Components form trees via `parentRef` relationships, NOT nested JSON.

### Flat vs Nested: The Critical Difference

```xeto
// ❌ WRONG - Deeply nested JSON blob
Dashboard: Entity {
  widgets: List<of:Dict> {  // Embedded children!
    { type:"chart", x:0, y:0, config:{...} }
    { type:"table", x:1, y:0, config:{...} }
  }
}

// ✅ CORRECT - Flat entities with refs
Dashboard: Entity {
  dashboard
  dis: Str
  widgets: Query<of:Widget, via:"dashboardRef">  // Query, not embedded!
}

Widget: Entity {
  widget
  dis: Str
  dashboardRef: Ref<of:Dashboard>  // Links back to parent
  widgetType: WidgetType
  position: GridPosition
  config: WidgetConfig?
}
```

### Why Flat Architecture?

| Nested JSON | Flat + Refs |
|-------------|-------------|
| ❌ Can't query individual widgets | ✅ `readAll(widget and chartWidget)` |
| ❌ Can't share/reuse widgets | ✅ Widget can be referenced elsewhere |
| ❌ Update requires full parent update | ✅ Update widget independently |
| ❌ No individual permissions | ✅ Fine-grained access control |
| ❌ Harder to validate deeply | ✅ Each entity validates independently |
| ❌ Bloated parent records | ✅ Lean, normalized data |

### Applying to ont.app

**All UI/data entities follow flat pattern:**

```xeto
// Workspace contains Apps via Query (not List)
Workspace: OntEntity {
  workspace
  apps: Query<of:App, via:"workspaceRef">
  dashboards: Query<of:Dashboard, via:"workspaceRef">
}

// App links back to Workspace
App: OntEntity {
  app
  workspaceRef: Ref<of:Workspace>
  workspace: Query<of:Workspace, via:"workspaceRef">
}

// Dashboard links back to Workspace
Dashboard: OntEntity {
  dashboard
  workspaceRef: Ref<of:Workspace>
  workspace: Query<of:Workspace, via:"workspaceRef">
  widgets: Query<of:Widget, via:"dashboardRef">
}

// Widget links back to Dashboard
Widget: OntEntity {
  widget
  dashboardRef: Ref<of:Dashboard>
  dashboard: Query<of:Dashboard, via:"dashboardRef">
}
```

### When Dict is OK

Small, non-reusable configuration objects that don't need independent queries:

```xeto
// ✅ OK - Config is small, belongs only to this entity
Widget: Entity {
  position: GridPosition  // Value type, not separate entity
  style: StyleConfig?     // Config blob, not reused
}

GridPosition: Dict { x: Int, y: Int, w: Int, h: Int }
StyleConfig: Dict { background: Str?, border: Str? }

// ❌ WRONG - Would use Dict for something that should be queryable
Dashboard: Entity {
  layout: {
    widgets: List<of:Dict>  // NO! Widgets need to be entities
  }
}
```

### Rule of Thumb

> If you might ever want to `readAll(x)` for something, it must be a flat Entity with refs.

| Thing | Make Entity? | Why |
|-------|-------------|-----|
| Widget | ✅ Yes | Query by type, update independently |
| Dashboard | ✅ Yes | Query, share, permission |
| App | ✅ Yes | Query installed apps |
| GridPosition | ❌ No | Value type, never queried alone |
| ThemeConfig | ❌ No | Small config, never shared |
| WidgetConfig | Maybe | If configs are reusable templates, yes |

### Comp for Dataflow

Use `sys.comp::Comp` specifically for visual programming / function blocks:

```xeto
// Dataflow component with links
AddBlock: Comp {
  in1: Number
  in2: Number
  out: Number
}

// Links connect component slots
Calculator: Comp {
  links: {
    result: Link { fromRef: @adder, fromSlot: "out" }
  }
}
```

### Migration: Nested → Flat

When you see nested structures, refactor:

```xeto
// Before (nested)
@my-dashboard: Dashboard {
  widgets: [
    { type:"chart", dis:"Revenue" }
    { type:"table", dis:"Orders" }
  ]
}

// After (flat)
@my-dashboard: Dashboard { dis:"Sales Dashboard" }

@widget-1: Widget {
  dashboardRef: @my-dashboard
  dis: "Revenue"
  chartWidget
}

@widget-2: Widget {
  dashboardRef: @my-dashboard
  dis: "Orders"
  tableWidget
}
```

---

## Common Mistakes

### 1. Repeating Global Slots

```xeto
// ❌ WRONG - Duplicating globals
OntEntity: Entity {
  *dis: Str?
  *createdAt: DateTime?
}

Workspace: OntEntity {
  dis: Str              // OK: override to make required
  createdAt: DateTime?  // ❌ WRONG: already inherited!
  updatedAt: DateTime?  // ❌ WRONG: already inherited!
}

// ✅ CORRECT
Workspace: OntEntity {
  dis: Str              // Override: make required
  // createdAt, updatedAt inherited automatically
}
```

### 2. Using Enum Instead of Choice

```xeto
// ❌ WRONG - Can't query by status
Status: Enum { pending, active, completed }

// ✅ CORRECT - Enables readAll(task and pending)
Status: Choice
Pending: Status { pending }
Active: Status { active }
Completed: Status { completed }
```

### 3. Missing Bidirectional Queries

```xeto
// ❌ WRONG - Only forward reference
Dashboard: Entity {
  workspaceRef: Ref<of:Workspace>
}

Workspace: Entity {
  // Can't find dashboards!
}

// ✅ CORRECT - Both directions
Dashboard: Entity {
  workspaceRef: Ref<of:Workspace>
  workspace: Query<of:Workspace, via:"workspaceRef">
}

Workspace: Entity {
  dashboards: Query<of:Dashboard, inverse:"ont.app::Dashboard.workspace">
}
```

### 4. Untyped Refs and Lists

```xeto
// ❌ WRONG
parent: Ref
items: List

// ✅ CORRECT
parent: Ref<of:ParentType>
items: List<of:ItemType>
```

### 5. Duplicating Value Types

```xeto
// ❌ WRONG - Defined in multiple places
// In ont.app/dashboard.xeto
GridPosition: Dict { x: Int, y: Int, w: Int, h: Int }

// In ont.app/widget.xeto (duplicate!)
GridPosition: Dict { x: Int, y: Int, w: Int, h: Int }

// ✅ CORRECT - Define once in ont.os
// In ont.os/specs.xeto
GridPosition: Dict { x: Int, y: Int, w: Int, h: Int }

// Import in other libs via dependency
```

### 6. Using Bool Instead of Marker

```xeto
// ❌ WRONG
isArchived: Bool?
isEnabled: Bool "true"

// ✅ CORRECT
archived: Marker?
enabled: Marker?
```

### 7. Meta on Instances

```xeto
// ❌ WRONG - Instances can't have meta
@my-instance: MyType <icon:"x"> { ... }

// ✅ CORRECT - Meta only on specs
MyType: Entity <icon:"x"> { ... }
```

### 8. Missing Type Marker

```xeto
// ❌ WRONG - No type marker
Workspace: OntEntity {
  dis: Str
}

// ✅ CORRECT - Type marker for queries
Workspace: OntEntity {
  workspace  // Marker enables readAll(workspace)
  dis: Str
}
```

---

## Quick Reference

### Type Selection Flowchart

```
Need to store data?
├── Atomic value? → Scalar
│   ├── Text? → Str
│   ├── Number? → Int / Number
│   ├── Date/Time? → Date / Time / DateTime
│   ├── True/false? → Bool (explicit) or Marker (presence)
│   └── Reference? → Ref<of:Type>
├── Collection? → List<of:Type>
├── Compound object?
│   ├── Persistable with ID? → Entity
│   └── Nested config? → Dict
└── Type classification?
    ├── Need marker queries? → Choice
    └── Closed string set? → Enum
```

### Slot Definition Cheatsheet

```xeto
// Required slot
name: Str

// Optional slot (maybe type)
description: Str?

// With default value
count: Int "0"

// With constraints
percent: Number <minVal:0, maxVal:100>

// Typed reference
parentRef: Ref<of:Parent>

// Typed list
items: List<of:Item>

// Query (forward)
parent: Query<of:Parent, via:"parentRef">

// Query (inverse)
children: Query<of:Child, inverse:"lib::Child.parent">

// Global slot
*commonSlot: Type

// Fixed value
kind: Str <fixed> "constant"
```

### Library Pragma Template

```xeto
pragma: Lib <
  doc: "Library description"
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

### Entity Template

```xeto
MyEntity: OntEntity {
  myEntity                              // Type marker
  dis: Str                              // Override global to required
  
  // Typed references
  parentRef: Ref<of:ParentEntity>
  
  // Queries
  parent: Query<of:ParentEntity, via:"parentRef">
  children: Query<of:ChildEntity, inverse:"lib::ChildEntity.parent">
  
  // Type classification (Choice pattern)
  entityType: MyEntityType
  
  // Entity-specific slots
  config: MyConfig?
}
```

