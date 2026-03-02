# Form System Guidelines

> LLM: Reference for spec-based dynamic forms, slot rendering rules, and modular form organization.

---

## Core Principles

### 1. Always Use `instantiate()` for Object Creation

**CRITICAL:** When creating any object/entity/record, ALWAYS use `instantiate()` first. This prefills all slots with spec defaults, then merge overrides.

```axon
// ✅ CORRECT - instantiate first, then merge
instantiate(@ont.app::Workspace).merge({
  dis: "My Workspace",
  description: "Custom description"
}) |> commit

// ❌ WRONG - creating object from scratch misses defaults
{
  spec: @ont.app::Workspace,
  dis: "My Workspace"
} |> commit
```

**Why:** `instantiate()` ensures:
- All default values from spec are applied
- Required slots get their defaults
- Nested Dict specs are scaffolded correctly
- Consistent object structure across codebase

### 2. Spec-Driven Form Rendering

Every object/entity/record has a spec definition. Forms render dynamically based on that spec via reflection.

```
Object → Spec Definition → Slot Metadata → Form Fields
```

**Process:**
1. Get spec from object's `spec` tag or infer from type
2. Reflect on spec to get slot definitions
3. For each slot, determine renderer based on slot type
4. Render form fields with appropriate input components

```typescript
// LLM: Conceptual flow for form generation
const spec = await getSpec(object.spec);
const slots = await getSpecSlots(spec);

const formFields = slots
  .filter(s => isEditable(s))      // exclude id, mod, auto-generated
  .map(s => slotToFormField(s));   // map slot type → input component
```

### 3. Slot Type → Input Mapping

| Slot Type | Form Input | Notes |
|-----------|------------|-------|
| `Str` | TextInput | Basic text |
| `Str?` | TextInput (optional) | Can be empty |
| `Int` / `Number` | NumberInput | Numeric |
| `Bool` | Switch/Checkbox | Toggle |
| `Marker` | Checkbox | Present/absent |
| `DateTime` | DateTimePicker | Date + time |
| `Date` | DatePicker | Date only |
| `Ref<of:X>` | RefSelect/Combobox | Entity reference picker |
| `List<of:X>` | MultiSelect / TagInput | List of items |
| `Dict` | Nested form / Accordion | Nested fields |
| `Choice` | Select/Radio | Exclusive selection |
| `Enum` | Select | Closed string set |

### 4. Infer Type When Spec Incomplete

If spec doesn't comprehensively cover all slots (e.g., dynamic data), infer type from value:

```typescript
// LLM: Fallback inference when spec lacks slot definition
function inferSlotType(value: unknown): SlotType {
  if (value === null || value === undefined) return 'unknown';
  if (typeof value === 'string') return 'Str';
  if (typeof value === 'number') return Number.isInteger(value) ? 'Int' : 'Number';
  if (typeof value === 'boolean') return 'Bool';
  if (value === true && /* marker semantics */) return 'Marker';
  if (Array.isArray(value)) return 'List';
  if (typeof value === 'object') return 'Dict';
  return 'unknown';
}
```

---

## Immutable Slots

### `id` and `mod` Are NEVER Editable

**RULE:** `id` and `mod` slots are display-only. Never allow editing.

| Slot | Purpose | Editable |
|------|---------|----------|
| `id` | Unique identifier (Ref) | ❌ Display only |
| `mod` | Last modification timestamp | ❌ Display only (auto-set by Folio) |

```typescript
// LLM: Filter out immutable slots from form editing
const IMMUTABLE_SLOTS = ['id', 'mod'];

const editableSlots = slots.filter(s => !IMMUTABLE_SLOTS.includes(s.name));
```

**Display:** Show `id` and `mod` in a read-only info section, not in editable form fields.

```tsx
// Example: display-only section
<FormSection title="Record Info" readOnly>
  <DisplayField label="ID" value={entity.id} />
  <DisplayField label="Last Modified" value={formatDateTime(entity.mod)} />
</FormSection>
```

### Other Auto-Generated Slots

These are typically set automatically and may be read-only:

| Slot | Set By | Editable? |
|------|--------|-----------|
| `createdAt` | Template/API on create | Usually ❌ |
| `updatedAt` | System on commit | ❌ |
| `createdBy` | Template/API on create | Usually ❌ |
| `updatedBy` | System on commit | ❌ |

---

## Modular Form Organization

### Template Forms

Use **template forms** to organize complex entities into logical groups. Templates define structure, not data transformation.

### Organization Patterns

#### 1. Tabs (Horizontal Grouping)

Separate major sections into tabs for complex entities.

```
┌─────────────────────────────────────────────────────┐
│  [General]  [Configuration]  [Tags]  [Advanced]     │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Tab content renders here based on active tab       │
│                                                     │
└─────────────────────────────────────────────────────┘
```

**Use for:**
- Entity with 10+ slots
- Logically distinct sections (identity, config, metadata)
- Separating common vs advanced settings

#### 2. Sections (Vertical Grouping)

Group related fields vertically with headers/separators.

```
┌─────────────────────────────────────────────────────┐
│ ▼ Identity                                          │
│   ┌─────────────────────────────────────────────┐   │
│   │ Display Name  [__________________]          │   │
│   │ Description   [__________________]          │   │
│   │ Icon          [__________________]          │   │
│   └─────────────────────────────────────────────┘   │
│                                                     │
│ ▼ Configuration                                     │
│   ┌─────────────────────────────────────────────┐   │
│   │ Source Type   [▼ Select________]            │   │
│   │ Query         [__________________]          │   │
│   └─────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

**Use for:**
- Related fields that should stay visible together
- Progressive disclosure (collapsible sections)
- Clear visual hierarchy

#### 3. Inline Groups (Horizontal Field Grouping)

Multiple fields on the same line.

```
┌─────────────────────────────────────────────────────┐
│ Position                                            │
│   X [____]  Y [____]  W [____]  H [____]            │
│                                                     │
│ Date Range                                          │
│   Start [__________]  End [__________]              │
└─────────────────────────────────────────────────────┘
```

**Use for:**
- Related small inputs (coordinates, ranges)
- Compact layouts
- Visually coupled fields

#### 4. Nested Forms (Dict Slots)

Dict slots render as nested form groups.

```
┌─────────────────────────────────────────────────────┐
│ Widget                                              │
│   ┌─────────────────────────────────────────────┐   │
│   │ Config                                      │   │
│   │   ┌─────────────────────────────────────┐   │   │
│   │   │ Chart Type  [▼ Line_______]         │   │   │
│   │   │ X Axis      [______________]        │   │   │
│   │   │ Y Axis      [______________]        │   │   │
│   │   └─────────────────────────────────────┘   │   │
│   └─────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

---

## Form Template Definition

### Xeto Form Template Spec

Define form organization in Xeto for spec-driven form rendering:

```xeto
// LLM: Example form template structure
WorkspaceFormTemplate: FormTemplate {
  targetSpec: @ont.app::Workspace
  
  tabs: [
    FormTab {
      id: "general"
      label: "General"
      sections: [
        FormSection {
          id: "identity"
          label: "Identity"
          slots: ["dis", "description", "icon"]
        }
      ]
    },
    FormTab {
      id: "config"
      label: "Configuration"
      sections: [
        FormSection {
          id: "shell"
          label: "Shell Configuration"
          slots: ["shellConfig"]
        },
        FormSection {
          id: "theme"
          label: "Theme"
          slots: ["theme"]
        }
      ]
    },
    FormTab {
      id: "meta"
      label: "Metadata"
      readOnly: true
      sections: [
        FormSection {
          id: "audit"
          label: "Audit Info"
          slots: ["id", "createdAt", "updatedAt", "createdBy"]
        }
      ]
    }
  ]
}
```

### Inline Groups in Sections

```xeto
FormSection {
  id: "position"
  label: "Position"
  layout: "inline"  // or "stack" (default)
  slots: ["x", "y", "w", "h"]
}
```

---

## Rendering Flow

```
1. Load entity
   └── entity = readById(@id)

2. Get spec
   └── spec = entity.spec ?: inferSpec(entity)

3. Get form template (optional)
   └── template = getFormTemplate(spec) ?: generateDefaultTemplate(spec)

4. Reflect on slots
   └── slots = getSpecSlots(spec)

5. Build form structure
   └── For each tab/section in template:
       └── For each slot:
           ├── Skip if immutable (id, mod)
           ├── Get slot meta (type, required, default, constraints)
           ├── Map to input component
           └── Apply validation rules

6. Initialize form values
   └── values = instantiate(spec).merge(entity)  // ensures all defaults

7. Render form
   └── Display organized by template structure

8. On submit
   └── Validate → Transform → commit()
```

---

## Best Practices

### DO ✓

1. **Always use `instantiate()` before merging data** - Ensures defaults
2. **Reflect on spec for form generation** - Dynamic, type-safe forms
3. **Mark `id` and `mod` as display-only** - Never allow editing
4. **Use form templates for complex entities** - Better UX
5. **Infer types for unknown slots** - Graceful fallback
6. **Group related fields logically** - Sections, tabs, inline groups

### DON'T ✗

1. **Never create entities without `instantiate()`** - Misses defaults
2. **Never allow editing `id` or `mod`** - System-managed
3. **Never hardcode form structure** - Use spec reflection
4. **Never render 20+ fields in a flat list** - Use organization

---

## See Also

- [Xeto Templates](./xeto-templates.md) - Data transformation templates
- [Template Architecture](./template-architecture.md) - How templates integrate
- [Xeto Guide](../xeto-guide.md) - Spec definitions and types


