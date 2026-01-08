# Xeto Library: ont.os

> Core base specs for all Ontologent entities using globals pattern.

---

## Overview

`ont.os` is the foundation library that all other Ontologent libraries depend on. It defines the base entity type with **global slots** for consistent terminology across the entire ontology.

## Key Principle: Global Slots

**CRITICAL:** Use global slots (`*` prefix) for any slot that appears in multiple entity types. This ensures:
- Consistent terminology across all types
- Type safety (can't misuse a slot type anywhere)
- Single source of truth for slot definitions
- Subtypes automatically inherit without repetition

## Library Pragma

```xeto
// ont.os/lib.xeto
pragma: Lib <
  doc: "Ontologent core base specs with global slots"
  version: "0.1.0"
  depends: {
    { lib: "sys", versions: "5.0.x" }
  }
  org: {
    dis: "Ontologent"
    uri: "https://ontologent.com"
  }
>
```

**Note:** We depend only on `sys`, not `ph`. This keeps ont.* libraries domain-agnostic and not tied to building automation.

## Specs

### OntEntity (Base with Globals)

```xeto
// ont.os/specs.xeto

// Base entity for all Ontologent managed records.
// All ont.* specs MUST inherit from this.
// Global slots are inherited by ALL subtypes automatically.
OntEntity: Entity <abstract> {
  ont  // Marker tag for all Ontologent entities
  
  // =========================================================================
  // GLOBAL SLOTS - Define once, inherit everywhere
  // Use *prefix for globals. Subtypes get these automatically.
  // =========================================================================
  
  // Display
  *dis: Str?                   // Display name (optional at base, required in subtypes)
  *description: Str?           // Longer description text
  *icon: Str?                  // Lucide icon name for UI
  *color: Str?                 // Theme color for UI
  
  // Ordering
  *sortOrder: Int?             // Position in ordered lists
  
  // Audit timestamps
  *createdAt: DateTime?        // When entity was created
  *updatedAt: DateTime?        // When entity was last modified
  *createdBy: Ref?             // User who created entity
  *updatedBy: Ref?             // User who last modified entity
  
  // Soft delete
  *archived: Marker?           // Marked if entity is archived
  *archivedAt: DateTime?       // When entity was archived
  *archivedBy: Ref?            // User who archived entity
}
```

**Purpose:** Every entity in the Ontologent system inherits from `OntEntity`. The global slots are inherited automatically - you never need to repeat `createdAt`, `dis`, etc. in subtypes.

**Usage:**
```axon
// Find all Ontologent entities
readAll(ont)

// Find non-archived entities
readAll(ont and not archived)

// All ont entities can be sorted, displayed, audited without redefinition
```

### Value Types

```xeto
// Position in a 2D grid layout.
// Defined ONCE here - do NOT duplicate in other libs.
GridPosition: Dict {
  x: Int  // Column position (0-based)
  y: Int  // Row position (0-based)
  w: Int  // Width in grid units
  h: Int  // Height in grid units
}
```

## How Globals Work

### Subtypes Inherit Automatically

```xeto
// In ont.app - note how few slots we need to define!
Workspace: OntEntity {
  workspace  // Marker for filtering
  // dis, description, icon, createdAt, updatedAt, sortOrder, archived
  // ALL inherited from OntEntity globals - DO NOT repeat them!
  
  shellConfig: ShellConfig?                            // Workspace-specific
  dashboards: Query<of:Dashboard, via:"workspaceRef">  // Workspace-specific
}
```

### Covariant Override

Subtypes can narrow global slot types:

```xeto
// Global defines optional
OntEntity: Entity { *dis: Str? }

// Subtype makes it required
Workspace: OntEntity {
  workspace
  dis: Str  // Override: now required (no ?)
}
```

### Global Validation

Globals enforce consistency. This will NOT compile:

```xeto
// ERROR: Global 'dis' is Str?, cannot use Int
BadEntity: OntEntity {
  dis: Int  // Compile error!
}
```

## File Structure

```
ont.os/
├── lib.xeto      # Library pragma
└── specs.xeto    # OntEntity with globals, value types
```

## Generated TypeScript

```typescript
// generated/types/ont-os.ts

/**
 * Base interface for all Ontologent entities.
 * Global slots are inherited by all subtypes.
 */
interface OntEntity {
  id: string;
  ont: true;
  
  // Display (from globals)
  dis?: string;
  description?: string;
  icon?: string;
  color?: string;
  
  // Ordering (from globals)
  sortOrder?: number;
  
  // Audit (from globals)
  createdAt?: string;
  updatedAt?: string;
  createdBy?: string;
  updatedBy?: string;
  
  // Soft delete (from globals)
  archived?: true;
  archivedAt?: string;
  archivedBy?: string;
}

interface GridPosition {
  x: number;
  y: number;
  w: number;
  h: number;
}
```

## Dependencies

- `sys` (5.0.x) - System library only

## Dependents

- `ont.app` - Application entities
- `ont.ai` - AI entities
- `ont.block` - Block specs

## Build Order

`ont.os` must be compiled first:

```bash
cd skyspark
bin/xeto compile src/xeto/ont.os
```

---

## Best Practices

### DO ✓

1. **Define common slots as globals** - Any slot used in 2+ types belongs in `OntEntity` as a global
2. **Use `*` prefix for globals** - `*dis`, `*createdAt`, etc.
3. **Inherit from OntEntity** for all database records
4. **Use `ont` marker** to query all managed entities
5. **Define value types once** - `GridPosition` lives here, not in `ont.app`
6. **Override globals to narrow** - Make `dis` required in subtypes that need it

### DON'T ✗

1. **Never repeat global slots** - If you're writing `createdAt: DateTime?` in a subtype, STOP
2. **Never duplicate value types** - `GridPosition` is defined once in `ont.os`
3. **Never use inheritance for mixins** - Globals replace the mixin pattern
4. **Never depend on `ph`** - Keep ont.* domain-agnostic

---

## Anti-Pattern Examples

### ❌ WRONG: Repeating slots

```xeto
// BAD - repeats global slots
Workspace: OntEntity {
  workspace
  dis: Str                  // NO! Inherited from global
  description: Str?         // NO! Inherited from global
  createdAt: DateTime?      // NO! Inherited from global
  updatedAt: DateTime?      // NO! Inherited from global
  shellConfig: ShellConfig?
}
```

### ✅ CORRECT: Let globals work

```xeto
// GOOD - only define workspace-specific slots
Workspace: OntEntity {
  workspace
  dis: Str                              // OK: Override to make required
  shellConfig: ShellConfig?             // Workspace-specific
  dashboards: Query<of:Dashboard, via:"workspaceRef">
}
```

