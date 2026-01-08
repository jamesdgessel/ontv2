# Xeto Templates

> Declarative data transformation functions using `sys.template`

## Overview

Xeto templates are **transformation functions** that take typed parameters and produce structured output (Dict, List, Grid). They're defined declaratively in Xeto and executed at runtime.

**Key insight**: Templates transform data, they don't generate UI. Use templates for entity creation, form submission handling, and data mapping.

## When to Use Templates

| Use Case | Template? | Why |
|----------|-----------|-----|
| Create entity from form data | ✅ | Transform inputs → typed record |
| Generate records with defaults | ✅ | Add timestamps, IDs, markers |
| Conditional field population | ✅ | If/Switch logic in data |
| Bulk record generation | ✅ | Foreach over collections |
| Form UI generation | ❌ | Use spec reflection instead |
| Validation | ❌ | Use `fits()` / `validate()` |

## Basic Syntax

```xeto
// Template definition
MyTemplate: Template {
  // Parameters (typed inputs)
  param1: Str
  param2: Number?  // optional
  
  // Return type defines output structure
  returns: Dict {
    field1: Bind <var:"param1">      // bind parameter
    field2: Bind <axon:"param2 + 1"> // bind with expression
    field3: "static value"           // literal
    marker                           // marker tag
  }
}
```

## Template Constructs

### Bind - Variable & Expression Binding

```xeto
// Direct parameter binding
name: Bind <var:"paramName">

// Nested path binding (for Dict params)
street: Bind <var:"address.street">
city: Bind <var:"address.city">

// Axon expression binding
upperName: Bind <axon:"name.upper">
total: Bind <axon:"qty * price">
timestamp: Bind <axon:"now()">
newId: Bind <axon:"genRef()">
```

### If/Else - Conditional Fields

```xeto
returns: Dict {
  // Include fields conditionally
  If <var:"isActive"> {
    status: "active"
    activeMarker
  }
  Else {
    status: "inactive"
    inactiveMarker
  }
  
  // Axon condition
  If <axon:"score > 100"> {
    highScore
    badge: "gold"
  }
}
```

### Switch/Case - Pattern Matching

```xeto
returns: Dict {
  // Match on string value
  Switch <var:"type"> {
    Case <match:"hvac"> {
      hvacEquip
      category: "HVAC"
    }
    Case <match:"elec"> {
      elecEquip
      category: "Electrical"
    }
    Else {
      category: "Other"
    }
  }
  
  // Axon case conditions (use `it` for switch value)
  Switch <var:"value"> {
    Case <axon:"it > 100"> { level: "high" }
    Case <axon:"it > 50">  { level: "medium" }
    Else                    { level: "low" }
  }
}
```

### Foreach - Collection Processing

```xeto
// Generate List from input list
returns: List {
  Foreach <var:"items"> {
    Bind <var:"it">  // `it` = current item
  }
}

// Generate Dict with transformed items
returns: Dict {
  Foreach <var:"points"> {
    Dict {
      dis: Bind <var:"it.name">
      value: Bind <axon:"it.val * 2">
    }
  }
}

// Generate Grid (list of dicts)
returns: Grid {
  Foreach <var:"records"> {
    Dict {
      id: Bind <var:"it.id">
      dis: Bind <var:"it.dis">
    }
  }
}

// Filter with axon before iterating
returns: List {
  Foreach <axon:"data.findAll(x => x.active)"> {
    Bind <var:"it.name">
  }
}
```

## Output Types

| Return Type | Output | Notes |
|-------------|--------|-------|
| `returns: Dict {...}` | Single Dict | Most common |
| `returns: MySpec {...}` | Dict with `spec:@MySpec` | Auto-adds spec tag |
| `returns: List {...}` | Obj[] | Array of values |
| `returns: Grid {...}` | Grid | Table (list of dicts) |

## Runtime Behavior

1. **Parameter mapping**: Template params → `args` map
2. **Process `returns`**: Walk the return spec tree
3. **Resolve bindings**: `var` lookups and `axon` evaluation
4. **Build output**: Construct Dict/List/Grid
5. **Add spec tag**: If typed return, adds `spec` ref

## Calling Templates

```axon
// From Axon
CreateWorkspace("My Project", "Description here")

// With named args (if supported)
CreateWorkspace(dis: "My Project", description: "...")

// From API (via eval)
POST /api/axon/eval
{ "expr": "CreateWorkspace(\"My Project\", null)" }
```

## Comparison with `instantiate()`

**CRITICAL:** Always use `instantiate()` when creating objects to prefill defaults. Templates build on this.

| Feature | `instantiate(spec)` | `instantiate().merge()` | Template |
|---------|---------------------|-------------------------|----------|
| Input | Spec only | Spec + data | Spec + typed params |
| Logic | None | None | If/Switch/Foreach |
| Expressions | None | None | Full Axon |
| Defaults | From spec slots | Spec + overrides | Custom logic |
| Use case | Scaffolding | **Form submissions** | Complex factories |

```axon
// ✅ PREFERRED for most use cases: instantiate + merge
instantiate(@MySpec).merge({field1: "custom", field2: 123})
// → {spec:@MySpec, field1:"custom", field2:123, ...defaults filled...}

// Templates: when you need auto-generated fields or logic
CreateMyEntity("custom", 123)
// → {spec:@MySpec, id:@genRef, field1:"custom", field2:123, created:now(), ...}
```

**Recommendation:** For form data, `instantiate().merge(formData)` is usually sufficient. Use templates when you need `genRef()`, `now()`, or conditional logic.

## Error Handling

Templates throw errors for:
- Missing required parameters
- Invalid `var` paths (e.g., `data.foo` when `data` has no `foo`)
- Axon evaluation errors
- Type mismatches

```axon
// This will error if `data` doesn't have `address` slot
addr: Bind <var:"data.address.street">
```

## Best Practices

1. **Use typed parameters** - Always specify param types
2. **Default optionals** - Handle `null` in expressions
3. **Add spec tag** - Use typed returns for automatic tagging
4. **Validate after** - Templates don't validate, use `fits()` post-creation
5. **Keep simple** - Complex logic belongs in Axon functions, not templates

## See Also

- [Template Examples](./xeto-template-examples.md) - Concrete examples
- [Template Architecture](./template-architecture.md) - Integration patterns
- [Form System](./form-system.md) - Spec-based form rendering & UI organization
- [Xeto Guide](../xeto-guide.md) - Xeto language basics

