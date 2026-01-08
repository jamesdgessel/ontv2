# Feature: Block System

> Recursive block rendering engine with Xeto-derived types. Blocks can be inline configs OR flat entities.

---

## Overview

The block system renders Xeto-validated configurations as React components.

### Flat vs Inline Blocks

**Principle:** Follow flat architecture. Blocks that are reusable or need independent queries should be entities.

| Block Use Case | Storage | Why |
|----------------|---------|-----|
| Dashboard widget | **Entity** (`Widget`) | Query by type, update independently |
| Sidebar nav item template | **Entity** (`BlockTemplate`) | Reusable across apps |
| Inline layout children | **Inline Dict** | Small, one-off, never queried |
| Custom sidebar config | **Inline List** | Specific to one App |

```xeto
// ✅ Reusable template = Entity
@dashboard-card-template: BlockTemplate {
  dis: "Dashboard Card"
  config: { type:"card", children:[...] }
}

// ✅ Widget = Entity (queryable)
Widget: Entity {
  widget
  dashboardRef: Ref<of:Dashboard>
  blockTemplate: Ref?<of:BlockTemplate>  // Can reference shared template
  config: Dict?                           // Or inline config
}

// ✅ App sidebar = Inline (specific to this app)
App: Entity {
  sidebarConfig: List<of:Dict>  // OK: small, app-specific
}
```

## Requirements

### Functional

- [ ] FR-1: Render any valid block configuration to React
- [ ] FR-2: Support recursive nesting (blocks containing blocks)
- [ ] FR-3: Interpolate variables in string props (`{{ varName }}`)
- [ ] FR-4: Execute actions on user interactions
- [ ] FR-5: Conditionally show/hide blocks via conditions
- [ ] FR-6: Support 40+ block types across 7 categories
- [ ] FR-7: Block types match Xeto specifications

### Non-Functional

- Performance: Render 100 blocks < 100ms
- Accessibility: WCAG 2.1 AA compliance
- Extensibility: New blocks without system changes

## Block Categories

| Category | Blocks | Count |
|----------|--------|-------|
| Primitives | text, button, icon, image, link, divider, spacer, spinner, code, markdown | 10 |
| Layout | container, grid, box, stack | 4 |
| Navigation | nav-list, nav-item, tabs, tab, breadcrumb | 5 |
| Forms | input, select, checkbox, switch, textarea, radio-group | 6 |
| Composed | card, page, stat-card, alert, badge, avatar, progress, list-item, tooltip, skeleton | 10 |
| Data | bound-table, filter, object-card, object-form | 4 |
| Template | repeat, if (conditional) | 2 |

**Total: ~41 block types**

## Data Structures

### Block Base (from Xeto)

```xeto
// ont.block/base.xeto
BlockSpec: Dict <abstract> {
  id:        Str
  type:      Str
  visible:   Bool?
  showWhen:  Condition?
  hideWhen:  Condition?
  vars:      List?<of:VarDef>
  provides:  List?<of:VarDef>
  children:  List?<of:BlockSpec>
  className: Str?
}
```

Generated TypeScript:

```typescript
// generated/types/ont-block.ts
interface BlockBase {
  id: string;
  type: string;
  visible?: boolean;
  showWhen?: Condition;
  hideWhen?: Condition;
  vars?: VarDef[];
  provides?: VarDef[];
  children?: Block[];
  className?: string;
}
```

### Example Block Types

```xeto
// ont.block/primitives.xeto
TextBlock: BlockSpec {
  type: "text"
  props: TextProps
}

TextProps: Dict {
  content: Str
  variant: TextVariant?
  weight:  TextWeight?
  color:   Str?
  align:   TextAlign?
}

TextVariant: Enum {
  h1, h2, h3, h4, label, body, caption, code
}
```

```typescript
// Generated
interface TextBlock extends BlockBase {
  type: "text";
  props: {
    content: string;
    variant?: "h1" | "h2" | "h3" | "h4" | "label" | "body" | "caption" | "code";
    weight?: "normal" | "medium" | "semibold" | "bold";
    color?: string;
    align?: "left" | "center" | "right";
  };
}
```

## Registry Pattern

```typescript
// lib/registry/registry.ts

interface BlockDefinition<T extends Block> {
  type: string;
  category: BlockCategory;
  schema: ZodType<T>;       // Generated from Xeto
  renderer: React.FC<{ block: T; className?: string }>;
  metadata?: {
    displayName: string;
    description: string;
    icon: string;
    isContainer?: boolean;
  };
}

class BlockRegistry {
  register<T extends Block>(def: BlockDefinition<T>): void;
  get(type: string): BlockDefinition | undefined;
  render(block: Block, className?: string): React.ReactNode;
}
```

## Rendering Pipeline

```
JSON Config
    │
    ▼
┌─────────────┐
│  Validate   │  ← Zod schema (from Xeto)
│   Schema    │
└─────┬───────┘
      │
      ▼
┌─────────────┐
│  Resolve    │  ← ScopeContext
│  Variables  │
└─────┬───────┘
      │
      ▼
┌─────────────┐
│  Evaluate   │  ← showWhen/hideWhen
│ Conditions  │
└─────┬───────┘
      │
      ▼
┌─────────────┐
│  Registry   │  ← Look up renderer
│   Lookup    │
└─────┬───────┘
      │
      ▼
┌─────────────┐
│   Render    │  ← React component
│  Component  │
└─────────────┘
```

## Variable System

### Scopes

```
App Scope (global)
    │
    └─► Page Scope (page vars)
            │
            └─► Block Scope (block vars/provides)
                    │
                    └─► Child Scope (inherited)
```

### Variable Definition

```xeto
VarDef: Dict {
  key:        Str                 // Variable name
  from:       VarSource?          // "scope" to inherit
  value:      Obj?                // Fixed value
  default:    Obj?                // Fallback
  type:       VarType?            // For form inputs
  options:    List?<of:SelectOption>
  label:      Str?                // UI label
  hidden:     Bool?               // Hide from toolbar
  urlSync:    Bool?               // Sync to URL
}

VarType: Enum {
  string, number, boolean, date, ref, select, multiSelect
}
```

### Interpolation

```typescript
// Input
{ content: "Hello, {{ userName }}!" }

// With scope { userName: "James" }
// Output
{ content: "Hello, James!" }
```

## Action System

### Action Types

```xeto
ActionConfig: Choice {
  navigate:   NavigateAction
  external:   ExternalAction
  setVar:     SetVarAction
  toggle:     ToggleAction
  openModal:  OpenModalAction
  closeModal: CloseModalAction
  custom:     CustomAction
  sequence:   SequenceAction
}

NavigateAction: Dict {
  type:  "navigate"
  route: Str
}

SetVarAction: Dict {
  type:  "set-var"
  key:   Str
  value: Obj
}

SequenceAction: Dict {
  type:    "sequence"
  actions: List<of:ActionConfig>
}
```

### Execution

```typescript
// BlockContext provides executeAction
const { executeAction } = useBlockContext();

// In button click
<button onClick={() => executeAction(block.props.action)}>
```

## Condition System

### Condition Types

```xeto
Condition: Choice {
  var:        VarCondition
  permission: PermissionCondition
  and:        AndCondition
  or:         OrCondition
  not:        NotCondition
}

VarCondition: Dict {
  type:  "var"
  key:   Str
  op:    ConditionOp
  value: Obj?
}

ConditionOp: Enum {
  eq, neq, gt, lt, gte, lte, exists, empty
}
```

### Evaluation

```typescript
function evaluateCondition(condition: Condition, vars: VarState): boolean {
  switch (condition.type) {
    case "var":
      return evalVarCondition(condition, vars);
    case "and":
      return condition.conditions.every(c => evaluateCondition(c, vars));
    case "or":
      return condition.conditions.some(c => evaluateCondition(c, vars));
    case "not":
      return !evaluateCondition(condition.condition, vars);
  }
}
```

## UI Components

### BlockRenderer

```tsx
function BlockRenderer({ config }: { config: Block[] }) {
  return (
    <ScopeProvider>
      <BlockProvider>
        {config.map(block => (
          <BlockErrorBoundary key={block.id}>
            <RenderBlock block={block} />
          </BlockErrorBoundary>
        ))}
      </BlockProvider>
    </ScopeProvider>
  );
}
```

### RenderBlock

```tsx
function RenderBlock({ block, className }: Props) {
  const { vars } = useBlockContext();
  const scope = useScope();

  // Check visibility
  if (block.showWhen && !evaluateCondition(block.showWhen, vars)) {
    return null;
  }
  if (block.hideWhen && evaluateCondition(block.hideWhen, vars)) {
    return null;
  }

  // Render via registry
  return registry.render(block, className);
}
```

## Test Cases

### Unit Tests

1. ✓ BlockRegistry registers and retrieves blocks
2. ✓ Interpolation resolves variables in strings
3. ✓ Conditions evaluate correctly (all operators)
4. ✓ Actions dispatch to handlers
5. ✓ Schema validation rejects invalid configs

### Component Tests

1. ✓ Text block renders content with variants
2. ✓ Container renders children recursively
3. ✓ Form blocks bind to variables
4. ✓ Conditional blocks show/hide correctly
5. ✓ Repeat block iterates over arrays

### Integration Tests

1. ✓ Full page config renders correctly
2. ✓ Variables propagate through nested scopes
3. ✓ Actions navigate between pages
4. ✓ Error boundary catches and displays errors

## Edge Cases

- Empty children array renders nothing
- Unknown block type shows placeholder
- Circular variable references prevented
- Deep nesting (>10 levels) handled
- Very long strings truncated appropriately

## Test Pages

- `/test/blocks/primitives` - All primitive blocks
- `/test/blocks/layout` - Layout blocks
- `/test/blocks/forms` - Form blocks with binding
- `/test/blocks/composed` - Composed blocks
- `/test/blocks/template` - Repeat and conditional

---

## Dependencies

- Requires: Xeto specs for block types
- Enables: All UI rendering

## Migration from V1

1. Export V1 TypeScript types
2. Map to Xeto specs
3. Generate new types
4. Verify all blocks render
5. Update tests

