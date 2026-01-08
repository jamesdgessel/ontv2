# Xeto Template Examples

> Concrete examples for common use cases

## Entity Factory Templates

### Basic Entity Creation

```xeto
// Simple workspace creation
CreateWorkspace: Template {
  dis: Str
  description: Str?
  
  returns: Workspace {
    id: Bind <axon:"genRef()">
    dis: Bind <var:"dis">
    description: Bind <var:"description">
    createdAt: Bind <axon:"now()">
    status: "draft"
    workspace
    ont
  }
}
```

**Usage:**
```axon
CreateWorkspace("My Project", "A new workspace")
// → {
//     id: @p:proj:r:abc123,
//     dis: "My Project",
//     description: "A new workspace",
//     createdAt: 2025-01-02T10:30:00-05:00 New_York,
//     status: "draft",
//     workspace,
//     ont,
//     spec: @ont.app::Workspace
//   }
```

### Entity with User Context

```xeto
// Track who created/modified
CreateDashboard: Template {
  dis: Str
  workspaceRef: Ref
  userId: Ref?
  
  returns: Dashboard {
    id: Bind <axon:"genRef()">
    dis: Bind <var:"dis">
    workspaceRef: Bind <var:"workspaceRef">
    createdAt: Bind <axon:"now()">
    createdBy: Bind <var:"userId">
    dashboard
    ont
  }
}
```

### Nested Data Extraction

```xeto
// Extract from complex input dict
CreateWidgetFromConfig: Template {
  config: Dict  // {type, title, settings:{width, height}, dataSource:{...}}
  dashboardRef: Ref
  
  returns: Widget {
    id: Bind <axon:"genRef()">
    dis: Bind <var:"config.title">
    widgetType: Bind <var:"config.type">
    width: Bind <var:"config.settings.width">
    height: Bind <var:"config.settings.height">
    dashboardRef: Bind <var:"dashboardRef">
    widget
    ont
  }
}
```

---

## Conditional Templates

### If/Else for Optional Fields

```xeto
// Include fields based on conditions
CreatePoint: Template {
  dis: Str
  kind: Str
  unit: Str?
  equipRef: Ref
  
  returns: Point {
    id: Bind <axon:"genRef()">
    dis: Bind <var:"dis">
    kind: Bind <var:"kind">
    equipRef: Bind <var:"equipRef">
    
    // Only include unit if provided
    If <axon:"unit != null"> {
      unit: Bind <var:"unit">
    }
    
    // Add markers based on kind
    If <axon:"kind == \"Number\""> {
      cur
      his
      point
    }
    Else {
      point
    }
    
    ont
  }
}
```

### Switch for Polymorphic Creation

```xeto
// Create different structures based on type
CreateDataSource: Template {
  sourceType: Str  // "axon" | "filter" | "ref" | "static"
  config: Dict
  
  returns: DataSource {
    id: Bind <axon:"genRef()">
    createdAt: Bind <axon:"now()">
    
    Switch <var:"sourceType"> {
      Case <match:"axon"> {
        axonSource
        expr: Bind <var:"config.expr">
      }
      Case <match:"filter"> {
        filterSource
        filter: Bind <var:"config.filter">
        If <axon:"config.has(\"limit\")"> {
          limit: Bind <var:"config.limit">
        }
      }
      Case <match:"ref"> {
        refSource
        targetRef: Bind <var:"config.targetRef">
      }
      Case <match:"static"> {
        staticSource
        data: Bind <var:"config.data">
      }
    }
    
    ont
  }
}
```

**Usage:**
```axon
// Axon source
CreateDataSource("axon", {expr: "readAll(point)"})

// Filter source with limit
CreateDataSource("filter", {filter: "equip and hvac", limit: 100})

// Ref source
CreateDataSource("ref", {targetRef: @p:proj:r:xyz})
```

### Range-Based Switch

```xeto
// Categorize based on value ranges
CategorizeScore: Template {
  score: Number
  
  returns: Dict {
    score: Bind <var:"score">
    
    Switch <var:"score"> {
      Case <axon:"it >= 90"> {
        grade: "A"
        status: "excellent"
      }
      Case <axon:"it >= 80"> {
        grade: "B"
        status: "good"
      }
      Case <axon:"it >= 70"> {
        grade: "C"
        status: "average"
      }
      Else {
        grade: "F"
        status: "needs improvement"
      }
    }
  }
}
```

---

## Collection Templates

### Transform List to List

```xeto
// Extract field from list of dicts
ExtractNames: Template {
  items: List  // [{name:"A"}, {name:"B"}, ...]
  
  returns: List {
    Foreach <var:"items"> {
      Bind <var:"it.name">
    }
  }
}
// → ["A", "B", ...]
```

### Transform List to Dict

```xeto
// Create dict with indexed items
IndexItems: Template {
  items: List
  
  returns: Dict {
    Foreach <var:"items"> {
      Dict {
        value: Bind <var:"it">
        index: Bind <axon:"indexOf(items, it)">
      }
    }
  }
}
// → {_0: {value:"A", index:0}, _1: {value:"B", index:1}, ...}
```

### Generate Grid

```xeto
// Create grid from list
ToPointGrid: Template {
  points: List  // [{dis, kind, unit}, ...]
  equipRef: Ref
  
  returns: Grid {
    Foreach <var:"points"> {
      Dict {
        id: Bind <axon:"genRef()">
        dis: Bind <var:"it.dis">
        kind: Bind <var:"it.kind">
        unit: Bind <var:"it.unit">
        equipRef: Bind <var:"equipRef">
        point
      }
    }
  }
}
```

### Filter Before Iteration

```xeto
// Only process active items
ProcessActiveItems: Template {
  items: List  // [{name, active:true/false}, ...]
  
  returns: List {
    Foreach <axon:"items.findAll(x => x.active)"> {
      Dict {
        name: Bind <var:"it.name">
        processed: Bind <axon:"now()">
      }
    }
  }
}
```

---

## AI/Tool Templates

### Tool Definition

```xeto
CreateTool: Template {
  name: Str
  description: Str
  parameters: Dict  // JSON Schema style
  
  returns: Tool {
    id: Bind <axon:"genRef()">
    dis: Bind <var:"name">
    description: Bind <var:"description">
    parameters: Bind <var:"parameters">
    createdAt: Bind <axon:"now()">
    tool
    ont
  }
}
```

### Tool Call Record

```xeto
CreateToolCall: Template {
  toolRef: Ref
  arguments: Dict
  messageRef: Ref?
  
  returns: ToolCall {
    id: Bind <axon:"genRef()">
    toolRef: Bind <var:"toolRef">
    arguments: Bind <var:"arguments">
    status: "pending"
    createdAt: Bind <axon:"now()">
    
    If <axon:"messageRef != null"> {
      messageRef: Bind <var:"messageRef">
    }
    
    toolCall
    ont
  }
}
```

### AI Message

```xeto
CreateMessage: Template {
  role: Str  // "user" | "assistant" | "system"
  content: Str
  conversationRef: Ref
  
  returns: Message {
    id: Bind <axon:"genRef()">
    role: Bind <var:"role">
    content: Bind <var:"content">
    conversationRef: Bind <var:"conversationRef">
    createdAt: Bind <axon:"now()">
    
    Switch <var:"role"> {
      Case <match:"user"> {
        userMessage
      }
      Case <match:"assistant"> {
        assistantMessage
      }
      Case <match:"system"> {
        systemMessage
      }
    }
    
    message
    ont
  }
}
```

---

## Form Processing Templates

### Generic Form → Entity

```xeto
// Transform raw form data into typed entity
ProcessForm: Template {
  specRef: Ref      // Target spec (e.g., @ont.app::Workspace)
  formData: Dict    // Raw form values
  userId: Ref?
  
  returns: Dict {
    id: Bind <axon:"genRef()">
    spec: Bind <var:"specRef">
    createdAt: Bind <axon:"now()">
    
    If <axon:"userId != null"> {
      createdBy: Bind <var:"userId">
    }
    
    // Spread all form fields
    Foreach <axon:"formData.names.findAll(n => n != \"_meta\")"> {
      Bind <axon:"formData[it]">
    }
    
    ont
  }
}
```

### Form with Computed Fields

```xeto
// Add derived values
ProcessWorkspaceForm: Template {
  formData: Dict  // {dis, description?}
  userId: Ref
  
  returns: Workspace {
    id: Bind <axon:"genRef()">
    dis: Bind <var:"formData.dis">
    
    // Compute description if empty
    If <axon:"formData.has(\"description\") and formData.description != \"\""> {
      description: Bind <var:"formData.description">
    }
    Else {
      description: Bind <axon:"\"Workspace: \" + formData.dis">
    }
    
    createdAt: Bind <axon:"now()">
    createdBy: Bind <var:"userId">
    status: "draft"
    workspace
    ont
  }
}
```

---

## Advanced Patterns

### Parent-Child Creation

```xeto
// Create equip with its points
CreateEquipWithPoints: Template {
  equipDis: Str
  siteRef: Ref
  pointDefs: List  // [{dis, kind, unit}, ...]
  
  returns: Grid {
    // First row: the equipment
    Dict {
      id: Bind <axon:"genRef()">
      dis: Bind <var:"equipDis">
      siteRef: Bind <var:"siteRef">
      equip
      ont
    }
    
    // Subsequent rows: points (note: equipRef would need post-processing)
    Foreach <var:"pointDefs"> {
      Dict {
        id: Bind <axon:"genRef()">
        dis: Bind <var:"it.dis">
        kind: Bind <var:"it.kind">
        unit: Bind <var:"it.unit">
        // equipRef: would need first row's id - handle in caller
        point
        ont
      }
    }
  }
}
```

### Audit Trail

```xeto
// Standard audit mixin application
WithAudit: Template {
  entity: Dict
  userId: Ref
  isNew: Bool
  
  returns: Dict {
    // Copy existing entity fields
    Foreach <axon:"entity.names"> {
      Bind <axon:"entity[it]">
    }
    
    // Add/update audit fields
    updatedAt: Bind <axon:"now()">
    updatedBy: Bind <var:"userId">
    
    If <var:"isNew"> {
      createdAt: Bind <axon:"now()">
      createdBy: Bind <var:"userId">
    }
  }
}
```

---

## Anti-Patterns

### ❌ Don't: Complex Business Logic

```xeto
// BAD - too much logic in template
CreateOrder: Template {
  items: List
  returns: Dict {
    // Complex calculations belong in Axon functions
    total: Bind <axon:"items.map(i => i.qty * i.price * (1 - i.discount)).sum * 1.08">
    ...
  }
}

// GOOD - call Axon function
CreateOrder: Template {
  items: List
  returns: Dict {
    total: Bind <axon:"calcOrderTotal(items)">  // logic in function
    ...
  }
}
```

### ❌ Don't: Side Effects

```xeto
// BAD - templates shouldn't have side effects
CreateAndNotify: Template {
  data: Dict
  returns: Dict {
    // Don't do this - call notification separately
    _notify: Bind <axon:"sendEmail(data.owner, \"Created!\")">
    ...
  }
}
```

### ❌ Don't: UI Generation

```xeto
// BAD - templates produce data, not UI
GenerateForm: Template {
  spec: Ref
  returns: Dict {
    // This should be done via spec reflection, not templates
    fields: Bind <axon:"spec.slots.map(...)">
  }
}
```

---

## See Also

- [Xeto Templates](./xeto-templates.md) - Core concepts
- [Entity Form System](./entity-form-system.md) - Form generation

