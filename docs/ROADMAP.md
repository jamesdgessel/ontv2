# Jammie V2 Roadmap

## Overview
Phased implementation plan for rebuilding Jammie from the ground up with a Xeto-first architecture and SkySpark as the primary database.

---

## Phase 0: Foundation (M0-M3)
**Goal**: Establish core infrastructure—Xeto ontology, SkySpark connectivity, API patterns.

| Milestone | Description | Status | Sessions |
|-----------|-------------|--------|----------|
| M0 | Xeto Foundation & Core Ontology | 🟡 Planned | 2 |
| M1 | SkySpark Client Integration | 🟡 Planned | 2 |
| M2 | Core API Layer (Next.js ↔ SkySpark) | 🟡 Planned | 2 |
| M3 | Xeto → TypeScript/Zod Generation | 🟡 Planned | 2 |

**Deliverables**:
- `ont.os`, `ont.app`, `ont.ai` Xeto libraries compiled
- SkySpark TypeScript client working
- API routes for workspaces, dashboards
- Generated types from Xeto specs

---

## Phase 1: Core UI (M4-M10)
**Goal**: Implement the Block System and all UI components.

| Milestone | Description | Status | Sessions |
|-----------|-------------|--------|----------|
| M4 | Block System Core (Registry, Renderer) | 🟡 Planned | 2 |
| M5 | Primitive Blocks (Text, Icon, Button, etc.) | 🟡 Planned | 1 |
| M6 | App Shell (7-region layout) | 🟡 Planned | 1 |
| M7 | Template Blocks (Repeat, Conditional) | 🟡 Planned | 1 |
| M8 | Layout & Navigation Blocks | 🟡 Planned | 2 |
| M9 | Form Blocks | 🟡 Planned | 1 |
| M10 | Composed Blocks (Card, Alert, etc.) | 🟡 Planned | 2 |

**Deliverables**:
- Block registry with ~43 block types
- Recursive renderer with error boundaries
- App Shell with configurable regions
- Variable system and scope context
- Complete form input support

---

## Phase 2: Data & Objects (M11-M13)
**Goal**: Implement data layer and object system.

| Milestone | Description | Status | Sessions |
|-----------|-------------|--------|----------|
| M11 | Object System (Types, Instances, Forms) | 🟡 Planned | 3 |
| M12 | Data Sources & Bound Blocks | 🟡 Planned | 2 |
| M13 | Branding System | 🟡 Planned | 1 |

**Deliverables**:
- User-defined types as Xeto specs
- ObjectCard, ObjectForm, ObjectList blocks
- Data source registry with adapters
- BoundTable, Filter blocks
- Theme switching (light/dark)
- Workspace-specific branding

---

## Phase 3: AI Features (M14-M17)
**Goal**: Implement AI chat, agents, and generative UI.

| Milestone | Description | Status | Sessions |
|-----------|-------------|--------|----------|
| M14 | AI Chat Core (Sessions, Streaming) | 🟡 Planned | 3 |
| M15 | AI Chat Advanced (Mentions, Commands, Multi-Agent) | 🟡 Planned | 3 |
| M16 | Workflow System | 🟡 Planned | 3 |
| M17 | Generative UI | 🟡 Planned | 2 |

**Deliverables**:
- Chat sessions with streaming responses
- OpenAI + Anthropic provider support
- @mentions, /commands, inline rules
- Comments and reactions on messages
- Multi-agent collaboration modes
- LangGraph-based workflow orchestration
- AI-generated block configurations

---

## Phase 4: Polish & Integration (M18-M20)
**Goal**: Integration, testing, and production readiness.

| Milestone | Description | Status | Sessions |
|-----------|-------------|--------|----------|
| M18 | Connectors System | 🟡 Planned | 2 |
| M19 | Integration Testing | 🟡 Planned | 2 |
| M20 | Documentation & DevEx | 🟡 Planned | 2 |

**Deliverables**:
- REST, GraphQL, File connectors
- Comprehensive test coverage
- Playground with all blocks
- API documentation
- Developer onboarding guides

---

## Total Estimate

| Phase | Milestones | Sessions | Hours (est.) |
|-------|------------|----------|--------------|
| Phase 0 | M0-M3 | 8 | 16-24 |
| Phase 1 | M4-M10 | 10 | 20-30 |
| Phase 2 | M11-M13 | 6 | 12-18 |
| Phase 3 | M14-M17 | 11 | 22-33 |
| Phase 4 | M18-M20 | 6 | 12-18 |
| **Total** | **20** | **41** | **82-123** |

---

## Feature Coverage

### Block System
- [x] Spec: `v2/docs/features/block-system.md`
- [x] Catalog: `v2/docs/features/block-catalog.md`
- [ ] Implementation: M4-M10

### Workspace System
- [x] Spec: `v2/docs/features/workspaces.md`
- [ ] Implementation: M2

### AI Chat System
- [x] Spec: `v2/docs/features/ai-chat.md`
- [ ] Core: M14
- [ ] Advanced: M15

### Generative UI
- [x] Spec: `v2/docs/features/generative-ui.md`
- [ ] Implementation: M17

### Object System
- [x] Spec: `v2/docs/features/object-system.md`
- [ ] Implementation: M11

### Data Sources
- [x] Spec: `v2/docs/features/data-sources.md`
- [ ] Implementation: M12

### Branding System
- [x] Spec: `v2/docs/features/branding-system.md`
- [ ] Implementation: M13

### Workflow System
- [x] Spec: `v2/docs/features/workflow-system.md`
- [ ] Implementation: M16

### Connectors
- [x] Spec: `v2/docs/features/connectors.md`
- [ ] Implementation: M18

### Provider & Tool Registry
- [x] Spec: `v2/docs/features/provider-registry.md`
- [ ] Implementation: M14

---

## Xeto Libraries

| Library | Purpose | Spec | Status |
|---------|---------|------|--------|
| `ont.os` | Core entities with globals | `v2/docs/xeto/ont-os.md` | 🟡 Planned |
| `ont.app` | Workspace, Dashboard, Objects | `v2/docs/xeto/ont-app.md` | 🟡 Planned |
| `ont.ai` | Agents, Chat, Tools | `v2/docs/xeto/ont-ai.md` | 🟡 Planned |
| `ont.block` | Block definitions | TBD | 🟡 Planned |
| `ont.branding` | Branding config | TBD | 🟡 Planned |
| `ont.workflow` | Workflow config | TBD | 🟡 Planned |
| `ont.data` | Data sources | TBD | 🟡 Planned |
| `ont.connector` | Connectors | TBD | 🟡 Planned |

## Xeto Design Principles

> 📖 **Full Reference:** See [xeto-guide.md](./xeto/xeto-guide.md) for comprehensive Xeto documentation.

**All libraries MUST follow these patterns:**

| Principle | Rule | Example |
|-----------|------|---------|
| **Global Slots** | Common slots (`dis`, `createdAt`) defined once in `OntEntity` with `*` prefix | `*createdAt: DateTime?` |
| **Choice Pattern** | Use `Choice` not `Enum` for filterable types | `MessageRole: Choice` → `UserRole: MessageRole { userRole }` |
| **Bidirectional Queries** | Define both `via:` and `inverse:` for relationships | `Query<of:Dashboard, inverse:"...">` |
| **Single Definition** | Value types defined once in `ont.os` | `GridPosition` only in `ont.os` |
| **No ph Dependency** | Keep ont.* domain-agnostic | Depend only on `sys` and `ont.os` |

---

## Legend

| Symbol | Meaning |
|--------|---------|
| 🟢 | Complete |
| 🟡 | Planned |
| 🔴 | Blocked |
| ⏸️ | On Hold |

---

## Notes

1. **Sessions** = ~2 hours of focused development with AI assistance
2. **Dependencies** flow generally top-to-bottom (Phase N depends on Phase N-1)
3. **Parallel work** possible within phases on independent milestones
4. Estimates assume spec-driven development with comprehensive tests per milestone
