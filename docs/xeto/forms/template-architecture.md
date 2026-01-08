# Template Architecture

> How data templates integrate with forms, validation, and entity management.
> 
> **Note:** This doc covers **data templates** (transform data). For **form templates** (UI organization), see [Form System](./form-system.md).

## System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         UI LAYER                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│  │ Spec Meta   │───▶│ Form Blocks │───▶│ User Input  │         │
│  │ (reflect)   │    │ (generate)  │    │ (vars)      │         │
│  └─────────────┘    └─────────────┘    └─────────────┘         │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                       TRANSFORM LAYER                            │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│  │ Form Data   │───▶│  Template   │───▶│ Typed Dict  │         │
│  │ (raw)       │    │ (transform) │    │ (entity)    │         │
│  └─────────────┘    └─────────────┘    └─────────────┘         │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      VALIDATION LAYER                            │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│  │ Entity      │───▶│ fits() /    │───▶│ Errors or   │         │
│  │             │    │ validate()  │    │ Success     │         │
│  └─────────────┘    └─────────────┘    └─────────────┘         │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      PERSISTENCE LAYER                           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│  │ Entity      │───▶│ commit()    │───▶│ Stored      │         │
│  │ (validated) │    │             │    │ Record      │         │
│  └─────────────┘    └─────────────┘    └─────────────┘         │
└─────────────────────────────────────────────────────────────────┘
```

## Layer Responsibilities

### 1. UI Layer: Form Generation

**Input**: Spec definition  
**Output**: Form UI (Block JSON)  
**Method**: Spec reflection, NOT templates

```typescript
// Reflect on spec to get slot info
const slots = await getSpecSlots("ont.app::Workspace");
// → [{name: "dis", type: "Str", required: true, ...}, ...]

// Generate form blocks from slots
const formBlocks = slots
  .filter(s => !s.meta.auto)  // exclude auto-generated
  .map(s => slotToInputBlock(s));
```

**Key point**: Templates don't generate forms. Use spec metadata.

### 2. Transform Layer: Data Creation

**Input**: Raw form data (Dict)  
**Output**: Typed entity (Dict with spec tag)  
**Method**: Templates

```xeto
// Template transforms raw input → structured entity
CreateWorkspace: Template {
  dis: Str
  description: Str?
  
  returns: Workspace {
    id: Bind <axon:"genRef()">        // auto-generate
    dis: Bind <var:"dis">              // from input
    description: Bind <var:"description">
    createdAt: Bind <axon:"now()">    // auto-generate
    status: "draft"                    // default
    workspace                          // marker
    ont                                // marker
  }
}
```

**Key point**: Templates add IDs, timestamps, markers, defaults.

### 3. Validation Layer: Data Verification

**Input**: Entity Dict  
**Output**: Validation report  
**Method**: `fits()` or `validate()`

```axon
// Check if entity matches spec structure
fits(entity, @ont.app::Workspace)
// → true/false

// Get detailed validation report
validate(entity, @ont.app::Workspace)
// → {ok:true} or {ok:false, errs:[...]}
```

**Key point**: Templates produce structurally valid output, but `validate()` catches edge cases.

### 4. Persistence Layer: Storage

**Input**: Validated entity  
**Output**: Stored record  
**Method**: `commit()`

```axon
commit(entity)
// → stored record with mod timestamp
```

---

## Data Flow Example

### Creating a Workspace

```
User fills form:
  dis: "My Project"
  description: "A cool project"

     │
     ▼

Template transforms:
  CreateWorkspace("My Project", "A cool project")

     │
     ▼

Entity produced:
  {
    id: @p:proj:r:2abc3def,
    dis: "My Project",
    description: "A cool project",
    createdAt: 2025-01-02T10:30:00-05:00 New_York,
    status: "draft",
    workspace,
    ont,
    spec: @ont.app::Workspace
  }

     │
     ▼

Validation:
  fits(entity, @ont.app::Workspace) → true

     │
     ▼

Commit:
  commit(entity) → stored
```

---

## Object Creation: Always Start with `instantiate()`

**CRITICAL:** When creating ANY object/entity, ALWAYS use `instantiate()` first to get defaults, then merge overrides.

```axon
// ✅ CORRECT - instantiate first, merge second
instantiate(@ont.app::Workspace).merge({
  dis: "My Workspace",
  description: "Custom desc"
}) |> commit

// ❌ WRONG - raw dict misses spec defaults
{ spec: @ont.app::Workspace, dis: "My Workspace" } |> commit
```

**Why `instantiate()` matters:**
- Prefills ALL slot defaults from spec definition
- Ensures nested Dict structures are scaffolded
- Maintains consistent object structure
- Prevents missing required fields with defaults

## Template vs Instantiate

| Scenario | Use `instantiate()` | Use Template |
|----------|---------------------|--------------|
| Create empty/default record | ✅ | |
| Create from user input | ✅ + merge | Or ✅ Template |
| Add auto-generated fields (id, timestamps) | | ✅ |
| Conditional field logic | | ✅ |
| Quick scaffolding | ✅ | |
| Form submission handling | ✅ + merge | Or ✅ Template |

```axon
// instantiate + merge: standard pattern for form data
instantiate(@ont.app::Workspace).merge(formData) |> commit
// → {spec:@ont.app::Workspace, dis:"...", all defaults filled, ...}

// template: when you need auto-generated fields and logic
CreateWorkspace("Custom Name", "Custom description")
// → {id:@xxx, dis:"Custom Name", description:"...", createdAt:now(), ...}
```

**Recommendation:** For most form submissions, `instantiate().merge(formData)` is sufficient. Use templates when you need:
- Auto-generated `id` via `genRef()`
- Auto-timestamps like `createdAt: now()`
- Conditional logic (If/Switch)
- Complex field transformations

---

## API Design

### Recommended Endpoints

```
POST /api/entity/create
  body: { template: "CreateWorkspace", params: {dis: "...", ...} }
  returns: { entity: {...}, errors?: [...] }

POST /api/entity/validate
  body: { entity: {...}, spec?: "ont.app::Workspace" }
  returns: { valid: true/false, errors?: [...] }

GET /api/xeto/spec/:qname/slots
  returns: [{ name, type, required, meta, ... }]

GET /api/xeto/spec/:qname/form/:formName
  returns: { sections: [...], slots: [...] }
```

### Flow Integration

```typescript
// ui/lib/entity/create.ts

async function createEntity(
  template: string,
  params: Record<string, unknown>
): Promise<EntityResult> {
  // 1. Call template
  const entity = await callTemplate(template, params);
  
  // 2. Validate (optional, templates produce valid output)
  const validation = await validateEntity(entity);
  if (!validation.valid) {
    return { success: false, errors: validation.errors };
  }
  
  // 3. Commit
  const stored = await commitEntity(entity);
  return { success: true, entity: stored };
}
```

---

## Template Organization

### Recommended Library Structure

```
ont.templates/
├── lib.xeto           # Library definition
├── core.xeto          # Generic templates
│   └── CreateEntity   # Base factory
├── app.xeto           # Application entities
│   ├── CreateWorkspace
│   ├── CreateDashboard
│   └── CreateWidget
├── ai.xeto            # AI entities
│   ├── CreateTool
│   ├── CreateToolCall
│   └── CreateMessage
└── data.xeto          # Data entities
    └── CreateDataSource  # Polymorphic
```

### Naming Conventions

| Pattern | Example | Use Case |
|---------|---------|----------|
| `Create{Entity}` | `CreateWorkspace` | New entity from params |
| `Process{Entity}Form` | `ProcessWorkspaceForm` | Form data → entity |
| `Update{Entity}` | `UpdateWorkspace` | Modify existing (merge) |
| `Clone{Entity}` | `CloneWorkspace` | Copy with new ID |

---

## Error Handling

### Template Errors

Templates throw on:
- Missing required params
- Invalid var paths
- Axon evaluation errors

```typescript
try {
  const entity = await callTemplate("CreateWorkspace", params);
} catch (err) {
  // Handle template error
  // e.g., "Cannot resolve var path: config.missing"
}
```

### Validation Errors

`validate()` returns structured errors:

```axon
validate(badEntity, @ont.app::Workspace)
// → {
//     ok: false,
//     errs: [
//       {slot:"dis", msg:"Missing required slot"},
//       {slot:"status", msg:"Invalid enum value: 'bad'"}
//     ]
//   }
```

### UI Error Display

```typescript
// Map validation errors to form fields
function mapErrors(report: ValidationReport): FormErrors {
  return report.errs.reduce((acc, err) => {
    acc[err.slot] = err.msg;
    return acc;
  }, {});
}

// Display in form
<Input 
  name="dis" 
  error={errors.dis}  // "Missing required slot"
/>
```

---

## Best Practices

### 1. One Template Per Entity Type

```xeto
// Good: dedicated templates
CreateWorkspace: Template { ... }
CreateDashboard: Template { ... }

// Bad: generic with switch
CreateAny: Template {
  type: Str
  Switch <var:"type"> { ... }  // Too complex
}
```

### 2. Templates Handle Structure, Not Validation

```xeto
// Template produces valid structure
CreateWorkspace: Template {
  dis: Str  // Required by template signature
  returns: Workspace { ... }  // Typed output
}

// Validation handles edge cases
validate(entity)  // Checks constraints, refs, etc.
```

### 3. Keep Templates Pure

```xeto
// Good: pure transformation
returns: Dict {
  dis: Bind <var:"dis">
  createdAt: Bind <axon:"now()">
}

// Bad: side effects
returns: Dict {
  _email: Bind <axon:"sendNotification(...)">  // Don't do this
}
```

### 4. Use Axon Functions for Complex Logic

```xeto
// Good: delegate to function
total: Bind <axon:"calculateOrderTotal(items)">

// Bad: inline complex logic
total: Bind <axon:"items.map(i => i.qty * i.price * (1 - (i.discount ?: 0))).sum * (1 + taxRate)">
```

---

## Data Templates vs Form Templates

| Aspect | Data Templates | Form Templates |
|--------|----------------|----------------|
| **Purpose** | Transform data | Organize UI |
| **Input** | Parameters (typed) | Spec + entity |
| **Output** | Dict/List/Grid | Form layout structure |
| **Defined in** | Xeto `Template` spec | Form template config |
| **Executed** | Server-side (Axon) | Client-side (React) |
| **Use case** | Entity factories | Form organization |

**Data Templates** (this doc): Transform inputs into typed entities with logic.

```xeto
CreateWorkspace: Template {
  dis: Str
  returns: Workspace { ... }
}
```

**Form Templates** (see [Form System](./form-system.md)): Define how to organize form fields into tabs, sections, groups.

```xeto
WorkspaceFormTemplate: FormTemplate {
  tabs: [ ... ]
  sections: [ ... ]
}
```

---

## See Also

- [Form System](./form-system.md) - Spec-based form rendering & UI organization
- [Xeto Templates](./xeto-templates.md) - Syntax reference
- [Template Examples](./xeto-template-examples.md) - Concrete examples

