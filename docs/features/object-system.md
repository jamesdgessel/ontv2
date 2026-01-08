# Feature: Object System

## Overview
The Object System enables users to define custom data types (via AI or manually), create instances of those types, and visualize them throughout the application. In v2, **Object Types are Xeto specs** and **Object Instances are Xeto instances stored in SkySpark Folio**.

## 1. Purpose
- **User-defined data models**: Users create types for their domain (Players, Teams, Tasks, etc.)
- **AI-assisted creation**: AI can generate type definitions from natural language
- **Type-safe data**: All instances validated against their type's Xeto spec
- **Visualization**: Generic and type-specific rendering of object data

## 2. Core Concepts

### 2.1 Object Types = Xeto Specs

Instead of a separate ObjectType table, user-defined types become Xeto specs in the companion library:

```xeto
// User creates "Player" type in workspace "ws-baseball"
// Stored in companion lib at runtime

Player: OntEntity {
  player                                    // Marker tag
  workspaceRef: Ref<of:Workspace> "ws-baseball"  // Scoped to workspace
  
  // User-defined slots
  team:         Ref<of:Team>
  position:     Enum<of:["pitcher", "catcher", "outfielder", ...]>
  jerseyNumber: Int
  battingAvg:   Number?
}
```

### 2.2 Slot Types

| Xeto Type | Description | Example |
|-----------|-------------|---------|
| `Str` | Text string | `"Mike Trout"` |
| `Int` | Integer | `42` |
| `Number` | Decimal | `0.303` |
| `Bool` | Boolean | `true` |
| `Date` | Date only | `2024-01-15` |
| `DateTime` | Full timestamp | `2024-01-15T10:30:00Z` |
| `Enum` | Fixed choices | `"active"` from `["active", "inactive"]` |
| `Ref` | Reference to entity | `@team-angels` |
| `List` | Array of values | `["a", "b", "c"]` |

### 2.3 Slot Metadata

Slots can have metadata for UI generation:

```xeto
Player: OntEntity {
  jerseyNumber: Int <
    label: "Jersey #"
    min: 0
    max: 99
    input: "number"
  >
  
  position: Enum<of:PositionEnum> <
    label: "Position"
    input: "select"
    required
  >
  
  bio: Str? <
    label: "Biography"
    input: "textarea"
    maxLen: 500
  >
}
```

## 3. Inheritance

Single inheritance with slot merging:

```xeto
// Base person type
Person: OntEntity <abstract> {
  person
  dis:    Str <required>
  email:  Str?
  phone:  Str?
}

// Athlete extends Person
Athlete: Person <abstract> {
  athlete
  sport: Str
  teamRef: Ref?<of:Team>
}

// Player extends Athlete
Player: Athlete {
  player
  position: PositionEnum
  jerseyNumber: Int
}
```

Resolution: Child slots override parent slots with same key.

## 4. Reserved Slots

All object types implicitly have (from OntEntity):

| Slot | Type | Description |
|------|------|-------------|
| `id` | Ref | Unique identifier |
| `dis` | Str | Display name |
| `spec` | Str | Type reference |

Optional common slots:

| Slot | Type | Description |
|------|------|-------------|
| `icon` | Str | Lucide icon name |
| `description` | Str | Short description |
| `createdAt` | DateTime | Creation timestamp |
| `updatedAt` | DateTime | Last modified |

## 5. Xeto Specs

### 5.1 ObjectType Metadata

```xeto
// ont.app::ObjectTypeMeta
ObjectTypeMeta: Dict {
  icon:       Str?                              // Lucide icon name
  color:      Str?                              // Theme color
  isAbstract: Bool? "false"                     // Can't instantiate directly
  workspaceRef: Ref<of:Workspace>               // Scoped to workspace
  
  // UI hints
  listView:   Enum<of:["card", "table", "list"]>? "card"
  detailView: Enum<of:["auto", "custom"]>? "auto"
  
  // Permissions
  allowCreate: Bool? "true"
  allowEdit:   Bool? "true"
  allowDelete: Bool? "true"
}
```

### 5.2 ObjectInstance

Object instances are stored as Xeto instances in SkySpark:

```xeto
// Instance example
@player-trout: Player {
  dis: "Mike Trout"
  team: @team-angels
  position: "outfielder"
  jerseyNumber: 27
  battingAvg: 0.303
}
```

## 6. API

### Type Operations
```
GET    /api/v2/objects/types                    # List types (filter by workspace)
GET    /api/v2/objects/types/:id                # Get type with resolved slots
POST   /api/v2/objects/types                    # Create type (compiles to Xeto)
PUT    /api/v2/objects/types/:id                # Update type
DELETE /api/v2/objects/types/:id                # Delete type

GET    /api/v2/objects/types/:id/subtypes       # Get all subtypes
GET    /api/v2/objects/types/:id/instances      # Get instances of type
```

### Instance Operations
```
GET    /api/v2/objects/instances                # List instances (filter by type, workspace)
GET    /api/v2/objects/instances/:id            # Get instance
POST   /api/v2/objects/instances                # Create instance
PUT    /api/v2/objects/instances/:id            # Update instance
DELETE /api/v2/objects/instances/:id            # Delete instance

GET    /api/v2/objects/instances/:id/refs       # Get objects referencing this
```

## 7. UI Components

### 7.1 ObjectCard Block

Generic visualizer for any object instance:

```xeto
ObjectCardBlock: BlockBase {
  type: "object-card"
  props: {
    // Data source
    instanceId: Str?                            // Fetch from backend
    instance:   Dict?                           // Or inline data
    
    // Display
    variant:         Enum<of:["compact", "default", "full"]>? "default"
    showIcon:        Bool? "true"
    showDescription: Bool? "true"
    showType:        Bool? "false"
    
    // Action
    action: ActionConfig?
  }
}
```

### 7.2 ObjectForm Block

Dynamic form for creating/editing instances:

```xeto
ObjectFormBlock: BlockBase {
  type: "object-form"
  props: {
    // Type
    typeId:     Str?                            // Fetch type from backend
    slots:      List?<of:SlotDef>               // Or inline slots
    
    // Data
    instanceId:  Str?                           // Edit mode: load existing
    initialData: Dict?                          // Pre-fill values
    varPrefix:   Str? "form"                    // Variable prefix
    
    // Slot filtering
    includeSlots: List?<of:Str>                 // Whitelist
    excludeSlots: List?<of:Str>                 // Blacklist
    
    // Layout
    layout:       Enum<of:["vertical", "horizontal", "grid"]>? "vertical"
    columns:      Int?                          // For grid layout
    showLabels:   Bool? "true"
    showRequired: Bool? "true"
    
    // Actions
    onSubmit:    ActionConfig?
    submitLabel: Str? "Save"
    showCancel:  Bool? "false"
    onCancel:    ActionConfig?
  }
}
```

### 7.3 ObjectList Block

List of objects with filtering:

```xeto
ObjectListBlock: BlockBase {
  type: "object-list"
  props: {
    typeId:      Str                            // Type to list
    workspaceId: Str?                           // Filter by workspace
    limit:       Int?                           // Max items
    sortBy:      Str?                           // Sort field
    sortOrder:   Enum<of:["asc", "desc"]>? "asc"
    itemVariant: Enum<of:["compact", "default", "full"]>? "default"
    itemAction:  ActionConfig?                  // On item click
  }
}
```

## 8. AI Type Generation

AI can create types from natural language:

```
User: "I need to track baseball players with their team, position, jersey number, and batting average"

AI Tool Call: createObjectType({
  name: "Player",
  description: "A baseball player",
  workspaceId: "ws-baseball",
  slots: [
    { key: "team", type: "ref", refType: "Team", label: "Team", required: true },
    { key: "position", type: "enum", values: ["pitcher", "catcher", "first_base", ...], label: "Position" },
    { key: "jerseyNumber", type: "number", label: "Jersey #", min: 0, max: 99 },
    { key: "battingAvg", type: "number", label: "Batting Avg", min: 0, max: 1 }
  ],
  icon: "User",
  color: "green"
})
```

## 9. Integration Points

| System | Integration |
|--------|-------------|
| Workspaces | Types/instances scoped to workspace |
| Block System | ObjectCard, ObjectForm, ObjectList blocks |
| Data Sources | Object instances as data source |
| AI Chat | Can @mention objects, AI creates types |
| Shell | Rail items can be object types |
| Generative UI | AI generates object visualizations |

## 10. Axon Queries

```axon
// List all instances of a type in workspace
readAll(player and workspaceRef==@ws-baseball)

// Get instances with related data
readAll(player).map(p => p.merge({
  teamDis: readById(p->teamRef)->dis
}))

// Search by slot value
readAll(player and position=="outfielder" and battingAvg >= 0.300)
```

## 11. Acceptance Criteria

- [ ] Object types stored as Xeto specs in companion library
- [ ] Object instances stored as Xeto instances in Folio
- [ ] Inheritance resolution works (child overrides parent slots)
- [ ] Ref slots validate target exists
- [ ] Required slots enforced on create/update
- [ ] ObjectCard renders any instance with dis/icon
- [ ] ObjectForm generates inputs from slot metadata
- [ ] ObjectList fetches and displays instances
- [ ] AI can create types from natural language
- [ ] API supports full CRUD for types and instances

