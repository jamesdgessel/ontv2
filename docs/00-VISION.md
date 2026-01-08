# V2 Vision: Jammie Xeto-First Platform

> **Jammie V2** - A complete rebuild with Xeto-first architecture and SkySpark as the single source of truth.

---

## Problem Statement

V1 of Jammie suffers from:
1. **Dual data models** - Types defined in both TypeScript and Xeto
2. **SQLite/Drizzle overhead** - Duplicate persistence layer
3. **Inconsistent schemas** - Block types diverge from Xeto specs
4. **Complex sync** - TypeScript ↔ Xeto ↔ Database synchronization

## Solution: Xeto-First Architecture

V2 eliminates all duplication by making **Xeto the single source of truth**:

```
                    XETO SPECS (Source of Truth)
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
    SkySpark Folio    TypeScript Gen    Block System
    (Persistence)      (Types/Schema)    (Rendering)
```

## Core Principles

### 1. Xeto-First
- All data models defined in Xeto specs
- TypeScript types GENERATED from Xeto
- No duplicate type definitions
- SkySpark validates all data against specs

**Xeto Design Patterns (CRITICAL):**
- **Global slots** (`*dis`, `*createdAt`) - Define once in `OntEntity`, inherit everywhere
- **Choice pattern** - Use `Choice` not `Enum` for filterable types (enables `readAll(x and marker)`)
- **Bidirectional queries** - Always define both forward (`via:`) and inverse (`inverse:`) queries
- **Single definition** - Value types like `GridPosition` defined once in `ont.os`
- **No ph dependency** - Keep ont.* domain-agnostic, depend only on `sys`

### 2. SkySpark as Database
- Folio is the only persistence layer
- No SQLite, no Drizzle, no migrations
- Axon queries for all data operations
- Real-time subscriptions via SkySpark

### 3. Block System Preservation
- Keep the recursive JSON-to-UI pattern
- Block types derived from Xeto specs
- Registry pattern unchanged
- All existing blocks remain

### 4. AI Integration Native
- Agents defined in ont.ai Xeto specs
- Conversations stored in SkySpark
- Tools registered in Xeto
- Generative UI unchanged

## Target Users

| Segment | Use Case |
|---------|----------|
| Building automation | Equipment monitoring, HVAC control |
| Operations teams | Dashboards, data visualization |
| Developers | Rapid prototyping with Xeto types |
| Enterprises | White-labeled Haystack applications |

## Success Metrics

| Metric | Target |
|--------|--------|
| Type definition locations | 1 (Xeto only) |
| Database systems | 1 (SkySpark only) |
| Time to add new entity | < 10 minutes |
| AI generation success | > 95% |

## Non-Goals (V2)

- Native mobile applications
- Offline-first operation
- Self-hosted non-SkySpark deployment
- Block marketplace

---

## Key Differentiators from V1

| Aspect | V1 | V2 |
|--------|----|----|
| Type definitions | TypeScript + Xeto | Xeto only |
| Database | SQLite + SkySpark | SkySpark only |
| Persistence | Drizzle ORM | Axon/Folio |
| Type generation | Manual | Automated |
| Validation | Zod | Xeto specs |
| Object system | objectTypes table | Companion lib |

---

*This is the north star for V2 development. All decisions should align with these principles.*

