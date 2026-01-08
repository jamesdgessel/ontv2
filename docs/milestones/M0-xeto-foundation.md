# M0: Xeto Foundation

> Establish Xeto libraries as the single source of truth using globals and Choice patterns.

📖 **Required Reading:** [xeto-guide.md](../xeto/xeto-guide.md) - Complete Xeto reference

---

## Goal

Define and compile all core Xeto libraries (ont.os, ont.app, ont.ai) following Xeto best practices:
- **Globals** for consistent slot terminology
- **Choice** for all filterable enums
- **Bidirectional queries** for navigation

## Critical Patterns to Follow

### 1. Global Slots (MOST IMPORTANT)

Define common slots ONCE in `OntEntity` using `*` prefix:

```xeto
OntEntity: Entity <abstract> {
  ont
  *dis: Str?                   // Global - all subtypes get this
  *description: Str?           // Global
  *icon: Str?                  // Global
  *sortOrder: Int?             // Global
  *createdAt: DateTime?        // Global
  *updatedAt: DateTime?        // Global
  *archived: Marker?           // Global
}

// Subtypes inherit automatically - DO NOT repeat these slots!
Workspace: OntEntity {
  workspace
  dis: Str                     // OK: override to make required
  shellConfig: ShellConfig?    // Workspace-specific only
}
```

### 2. Choice Pattern (NOT Enum)

Use Choice for any type/status/mode that needs filtering:

```xeto
// ❌ WRONG - Enum
MessageRole: Enum { user, assistant, system, tool }

// ✅ CORRECT - Choice with markers
MessageRole: Choice
UserRole: MessageRole { userRole }
AssistantRole: MessageRole { assistantRole }
SystemRole: MessageRole { systemRole }
ToolRole: MessageRole { toolRole }
```

This enables: `readAll(message and userRole)`

### 3. Bidirectional Queries

Always define both directions:

```xeto
Workspace: OntEntity {
  dashboards: Query<of:Dashboard, inverse:"ont.app::Dashboard.workspace">
}

Dashboard: OntEntity {
  workspaceRef: Ref<of:Workspace>
  workspace: Query<of:Workspace, via:"workspaceRef">  // REQUIRED
}
```

### 4. Single Definition for Value Types

Define value types ONCE in ont.os:

```xeto
// ont.os/specs.xeto - ONLY place GridPosition is defined
GridPosition: Dict { x: Int, y: Int, w: Int, h: Int }
```

## Deliverables

### Files to Create

#### ont.os (Foundation with Globals)
- [ ] `skyspark/src/xeto/ont.os/lib.xeto` - Library pragma (depends: sys only)
- [ ] `skyspark/src/xeto/ont.os/specs.xeto` - OntEntity with globals, GridPosition

#### ont.app (Application Entities)
- [ ] `skyspark/src/xeto/ont.app/lib.xeto` - Library pragma
- [ ] `skyspark/src/xeto/ont.app/workspace.xeto` - Workspace with bidirectional queries
- [ ] `skyspark/src/xeto/ont.app/dashboard.xeto` - Dashboard with bidirectional queries
- [ ] `skyspark/src/xeto/ont.app/widget.xeto` - Widget specs
- [ ] `skyspark/src/xeto/ont.app/widget-types.xeto` - WidgetType as **Choice**
- [ ] `skyspark/src/xeto/ont.app/widget-config.xeto` - ChartType etc as **Choice**
- [ ] `skyspark/src/xeto/ont.app/shell-config.xeto` - LayoutDirection as **Choice**
- [ ] `skyspark/src/xeto/ont.app/data-source.xeto` - DataSourceType as **Choice**
- [ ] `skyspark/src/xeto/ont.app/instances.xeto` - Default instances

#### ont.ai (AI Entities)
- [ ] `skyspark/src/xeto/ont.ai/lib.xeto` - Library pragma
- [ ] `skyspark/src/xeto/ont.ai/agent.xeto` - MemoryStrategy, ResponseStyle as **Choice**
- [ ] `skyspark/src/xeto/ont.ai/conversation.xeto` - ParticipantMode as **Choice**
- [ ] `skyspark/src/xeto/ont.ai/message.xeto` - MessageRole as **Choice**
- [ ] `skyspark/src/xeto/ont.ai/tool.xeto` - ToolCategory as **Choice**
- [ ] `skyspark/src/xeto/ont.ai/tool-call.xeto` - ToolCallStatus as **Choice**
- [ ] `skyspark/src/xeto/ont.ai/organization.xeto` - Project, Topic
- [ ] `skyspark/src/xeto/ont.ai/instances.xeto` - Default agents

## Implementation Checklist

### ont.os Implementation

```xeto
// ont.os/lib.xeto
pragma: Lib <
  doc: "Ontologent core base specs with global slots"
  version: "0.1.0"
  depends: {
    { lib: "sys", versions: "5.0.x" }
  }
>

// ont.os/specs.xeto
OntEntity: Entity <abstract> {
  ont
  
  // GLOBALS - Define once, inherit everywhere
  *dis: Str?
  *description: Str?
  *icon: Str?
  *color: Str?
  *sortOrder: Int?
  *createdAt: DateTime?
  *updatedAt: DateTime?
  *createdBy: Ref?
  *updatedBy: Ref?
  *archived: Marker?
  *archivedAt: DateTime?
  *archivedBy: Ref?
}

// Value types - SINGLE DEFINITION
GridPosition: Dict {
  x: Int
  y: Int
  w: Int
  h: Int
}
```

### ont.app Implementation

```xeto
// Workspace - minimal, inherits globals
Workspace: OntEntity {
  workspace
  dis: Str                                               // Override: required
  shellConfig: ShellConfig?
  dashboards: Query<of:Dashboard, inverse:"ont.app::Dashboard.workspace">
}

// WidgetType as Choice
WidgetType: Choice
ChartWidget: WidgetType { chartWidget }
TableWidget: WidgetType { tableWidget }
CardWidget: WidgetType { cardWidget }
StatWidget: WidgetType { statWidget }
BlockWidget: WidgetType { blockWidget }
```

### ont.ai Implementation

```xeto
// MessageRole as Choice - CRITICAL for filtering
MessageRole: Choice
UserRole: MessageRole { userRole }
AssistantRole: MessageRole { assistantRole }
SystemRole: MessageRole { systemRole }
ToolRole: MessageRole { toolRole }

// ToolCallStatus as Choice
ToolCallStatus: Choice
PendingCall: ToolCallStatus { pendingCall }
RunningCall: ToolCallStatus { runningCall }
CompletedCall: ToolCallStatus { completedCall }
FailedCall: ToolCallStatus { failedCall }
```

## Acceptance Criteria

### Compilation
- [ ] AC-1: `ont.os` compiles without errors
- [ ] AC-2: `ont.app` compiles without errors
- [ ] AC-3: `ont.ai` compiles without errors

### Globals Work
- [ ] AC-4: `Workspace` has `createdAt` slot (inherited from global)
- [ ] AC-5: `Dashboard` has `sortOrder` slot (inherited from global)
- [ ] AC-6: `Message` has `createdAt` slot (inherited from global)

### Choice Filtering Works
- [ ] AC-7: `readAll(widget and chartWidget)` returns chart widgets
- [ ] AC-8: `readAll(message and userRole)` returns user messages
- [ ] AC-9: `readAll(toolCall and failedCall)` returns failed calls

### Bidirectional Queries Work
- [ ] AC-10: `workspace.queryAll(Workspace.dashboards)` returns dashboards
- [ ] AC-11: `dashboard.queryAll(Dashboard.workspace)` returns workspace

### No Duplication
- [ ] AC-12: `GridPosition` defined only in ont.os
- [ ] AC-13: No `createdAt` slot defined in any subtype

## Test Commands

```axon
// Test globals inheritance
spec("ont.app::Workspace").slot("createdAt")  // Should exist from global

// Test Choice filtering
testWs: instantiate(Workspace).merge({dis: "Test"}) |> commit
testDash: instantiate(Dashboard).merge({
  dis: "Test", 
  workspaceRef: testWs->id
}) |> commit
testWidget: instantiate(Widget).merge({
  dashboardRef: testDash->id,
  widgetType: ChartWidget {},
  position: {x:0, y:0, w:4, h:3}
}) |> commit

// This should work!
readAll(widget and chartWidget)

// Test message role filtering
testConv: instantiate(Conversation).merge({
  workspaceRef: testWs->id,
  agentRef: @default-agent,
  model: "test",
  provider: "test"
}) |> commit
testMsg: instantiate(Message).merge({
  conversationRef: testConv->id,
  role: UserRole {},
  content: "Hello"
}) |> commit

// This should work!
readAll(message and userRole)

// Test bidirectional queries
testWs.queryAll(@ont.app::Workspace.dashboards)
testDash.queryAll(@ont.app::Dashboard.workspace)
```

## Test Page

`/test/m0` - Verify:
- Library loading
- Global slot inheritance
- Choice filtering
- Bidirectional query execution
- No duplicate definitions

## Validation Checklist (Before Done)

Run through this checklist before marking M0 complete:

- [ ] No slot is defined in multiple places (except covariant overrides)
- [ ] Every Enum has been converted to Choice
- [ ] Every parent-child relationship has bidirectional queries
- [ ] GridPosition is only in ont.os
- [ ] No subtype repeats `createdAt`, `updatedAt`, `dis`, etc.
- [ ] `readAll(x and marker)` works for all Choice types

## Dependencies

- **Requires:** SkySpark running with Xeto support
- **Enables:** M1 (SkySpark Client)

## Duration

Estimated: 2-3 sessions (extra time for getting patterns right)

---

## Anti-Pattern Checklist

Before submitting, verify NONE of these appear:

### ❌ Repeated Slots
```xeto
// BAD - dis and createdAt should come from globals
Workspace: OntEntity {
  workspace
  dis: Str
  createdAt: DateTime?  // NO! Inherited from global
}
```

### ❌ Enum Instead of Choice
```xeto
// BAD - cannot filter by marker
MessageRole: Enum { user, assistant, system, tool }
```

### ❌ Missing Inverse Query
```xeto
// BAD - can only navigate one direction
Workspace: OntEntity {
  dashboards: Query<of:Dashboard, via:"workspaceRef">  // Missing inverse!
}
```

### ❌ Duplicate Value Type
```xeto
// BAD - GridPosition already in ont.os
// ont.app/widget.xeto
GridPosition: Dict { x: Int, y: Int, w: Int, h: Int }  // NO!
```

