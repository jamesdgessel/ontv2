# Jammie V2 Documentation

> Xeto-first, SkySpark-powered workspace platform rebuilt from the ground up.

---

## Quick Links

### Vision & Architecture
- [00-VISION.md](./00-VISION.md) - Product vision and guiding principles
- [01-STACK.md](./01-STACK.md) - Technology stack decisions
- [02-ARCHITECTURE.md](./02-ARCHITECTURE.md) - System architecture
- [03-TESTING.md](./03-TESTING.md) - Testing strategy

### Roadmap
- [ROADMAP.md](./ROADMAP.md) - Phased implementation plan (20 milestones)

---

## Feature Specifications

| Feature | Description | Spec |
|---------|-------------|------|
| Block System | JSON-to-UI rendering engine | [block-system.md](./features/block-system.md) |
| Block Catalog | Complete reference of 43 blocks | [block-catalog.md](./features/block-catalog.md) |
| Workspaces | Multi-tenant workspace system | [workspaces.md](./features/workspaces.md) |
| AI Chat | Cursor-like chat with agents | [ai-chat.md](./features/ai-chat.md) |
| Generative UI | AI-generated block configs | [generative-ui.md](./features/generative-ui.md) |
| Object System | User-defined data types | [object-system.md](./features/object-system.md) |
| Data Sources | Unified data fetching | [data-sources.md](./features/data-sources.md) |
| Branding | White-label theming | [branding-system.md](./features/branding-system.md) |
| Workflows | Multi-step AI orchestration | [workflow-system.md](./features/workflow-system.md) |
| Connectors | External integrations | [connectors.md](./features/connectors.md) |
| Providers | AI model management | [provider-registry.md](./features/provider-registry.md) |

---

## Xeto Ontology

### 📖 [Xeto Comprehensive Guide](./xeto/xeto-guide.md) ← START HERE

Complete reference for all Xeto features: types, globals, Choice vs Enum, queries, mixins, constraints, and common mistakes.

| Library | Purpose | Spec |
|---------|---------|------|
| `ont.os` | Core entities with globals | [ont-os.md](./xeto/ont-os.md) |
| `ont.app` | Workspace, Dashboard, Widgets | [ont-app.md](./xeto/ont-app.md) |
| `ont.ai` | Agents, Chat, Tools | [ont-ai.md](./xeto/ont-ai.md) |

### Xeto Design Principles (MUST FOLLOW)

| Principle | Rule |
|-----------|------|
| **Global Slots** | Define common slots (`dis`, `createdAt`) once in `OntEntity` with `*` prefix |
| **Choice Pattern** | Use `Choice` not `Enum` for filterable types (enables `readAll(x and marker)`) |
| **Bidirectional Queries** | Always define both `via:` and `inverse:` queries |
| **Single Definition** | Value types like `GridPosition` defined once in `ont.os` |
| **No ph Dependency** | Keep ont.* domain-agnostic, depend only on `sys` |

See [xeto-guide.md](./xeto/xeto-guide.md) for complete details with examples.

---

## Milestones

### Phase 0: Foundation
| ID | Name | Description |
|----|------|-------------|
| M0 | [Xeto Foundation](./milestones/M0-xeto-foundation.md) | Core Xeto ontology |
| M1 | [SkySpark Client](./milestones/M1-skyspark-client.md) | TypeScript client |
| M2 | [API Layer](./milestones/M2-api-layer.md) | Next.js API routes |
| M3 | [Type Generation](./milestones/M3-type-generation.md) | Xeto → TypeScript |

### Phase 1: Core UI
| ID | Name | Description |
|----|------|-------------|
| M4 | [Block System](./milestones/M4-block-system.md) | Registry, renderer |
| M5 | [Data Layer](./milestones/M5-data-layer.md) | useDataSource hook |
| M6 | [AI Chat Core](./milestones/M6-ai-chat.md) | Sessions, streaming |
| M7 | [App Shell](./milestones/M7-shell.md) | 7-region layout |
| M8 | [Layout Blocks](./milestones/M8-layout-blocks.md) | Containers, nav |
| M9 | [Form Blocks](./milestones/M9-form-blocks.md) | Inputs, selects |
| M10 | [Composed Blocks](./milestones/M10-composed-blocks.md) | Cards, alerts |

### Phase 2: Data & Objects
| ID | Name | Description |
|----|------|-------------|
| M11 | [Object System](./milestones/M11-object-system.md) | Types, instances |
| M12 | [Data Sources](./milestones/M12-data-sources.md) | Adapters, bound blocks |
| M13 | [Branding](./milestones/M13-branding.md) | Theming system |

### Phase 3: AI Features
| ID | Name | Description |
|----|------|-------------|
| M14 | [AI Chat Core](./milestones/M14-ai-chat-core.md) | Providers, streaming |
| M15 | [AI Chat Advanced](./milestones/M15-ai-chat-advanced.md) | Mentions, commands |
| M16 | [Workflows](./milestones/M16-workflows.md) | LangGraph orchestration |
| M17 | [Generative UI](./milestones/M17-generative-ui.md) | AI block generation |

---

## Key Differences from V1

| Aspect | V1 | V2 |
|--------|----|----|
| Database | SQLite + SkySpark | **SkySpark only** |
| Data Model | TypeScript + Xeto | **Xeto only** (generates TS) |
| ORM | Drizzle | **Axon queries** |
| Validation | Manual Zod | **Xeto validation** |
| Type Safety | Separate schemas | **Single source of truth** |

---

## Getting Started

1. **Read the Vision**: Start with [00-VISION.md](./00-VISION.md)
2. **Understand the Stack**: Review [01-STACK.md](./01-STACK.md)
3. **Check the Roadmap**: See [ROADMAP.md](./ROADMAP.md) for the plan
4. **Pick a Milestone**: Each milestone is self-contained with deliverables

---

## Documentation Principles

1. **Specs are prompts** - Written for LLM consumption
2. **Xeto-first** - Data models defined in Xeto, not TypeScript
3. **Milestone-driven** - Each feature broken into testable chunks
4. **Acceptance criteria** - Clear checkboxes for completion
5. **Test pages** - Every milestone has `/test/m[N]` page

## Xeto Implementation Checklist

Before implementing ANY Xeto entity, verify:

- [ ] Common slots use globals (`*dis`, `*createdAt`) - NOT repeated in subtypes
- [ ] Type/status/mode enums use Choice pattern - NOT Enum
- [ ] Parent-child relationships have bidirectional queries
- [ ] Value types import from `ont.os` - NOT redefined
- [ ] No dependency on `ph` library

---

## File Structure

```
v2/docs/
├── README.md                    # This file
├── 00-VISION.md                 # Product vision
├── 01-STACK.md                  # Tech stack
├── 02-ARCHITECTURE.md           # System design
├── 03-TESTING.md                # Testing strategy
├── ROADMAP.md                   # Implementation plan
│
├── features/                    # Feature specifications
│   ├── ai-chat.md
│   ├── block-catalog.md
│   ├── block-system.md
│   ├── branding-system.md
│   ├── connectors.md
│   ├── data-sources.md
│   ├── generative-ui.md
│   ├── object-system.md
│   ├── provider-registry.md
│   ├── workflow-system.md
│   └── workspaces.md
│
├── xeto/                        # Xeto library specs
│   ├── xeto-guide.md            # ⭐ Comprehensive Xeto reference
│   ├── ont-os.md
│   ├── ont-app.md
│   └── ont-ai.md
│
└── milestones/                  # Implementation milestones
    ├── M0-xeto-foundation.md
    ├── M1-skyspark-client.md
    ├── M2-api-layer.md
    ├── M3-type-generation.md
    ├── M4-block-system.md
    ├── M5-data-layer.md
    ├── M6-ai-chat.md
    ├── M7-shell.md
    ├── M8-layout-blocks.md
    ├── M9-form-blocks.md
    ├── M10-composed-blocks.md
    ├── M11-object-system.md
    ├── M12-data-sources.md
    ├── M13-branding.md
    ├── M14-ai-chat-core.md
    ├── M15-ai-chat-advanced.md
    ├── M16-workflows.md
    └── M17-generative-ui.md
```
