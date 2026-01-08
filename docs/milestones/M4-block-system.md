# M4: Block System Port

> Port the block system to use generated types.

---

## Goal

Migrate the existing block system to use TypeScript types generated from Xeto, ensuring consistency between UI and data layer.

## Deliverables

### Files to Create

- [ ] `app/lib/core/types.ts` - Re-export generated types + block types
- [ ] `app/lib/core/schema.ts` - Zod schemas (generated or manual)
- [ ] `app/lib/core/index.ts` - Barrel exports

### Files to Modify

- [ ] All block files in `app/blocks/` - Update imports
- [ ] `app/lib/registry/registry.ts` - Update types
- [ ] `app/lib/renderer/renderer.tsx` - Update types

## Implementation Details

### Step 1: Hybrid Types Approach

For V2, we keep block types in TypeScript but align with Xeto patterns:

```typescript
// app/lib/core/types.ts

// Re-export generated entity types
export * from "@/generated/types";

// Block types remain in TypeScript (complex generics)
// But follow Xeto naming conventions

export type BlockBase = {
  id: string;
  type: string;
  visible?: boolean;
  showWhen?: Condition;
  hideWhen?: Condition;
  vars?: VarDef[];
  provides?: VarDef[];
  children?: Block[];
  className?: string;
};

// Import block types from V1, update as needed
export type TextBlock = BlockBase & {
  type: "text";
  props: {
    content: string;
    variant?: "h1" | "h2" | "h3" | "h4" | "label" | "body" | "caption" | "code";
    weight?: "normal" | "medium" | "semibold" | "bold";
    color?: string;
    align?: "left" | "center" | "right";
  };
};

// ... other block types
```

### Step 2: Schema Alignment

```typescript
// app/lib/core/schema.ts

import { z } from "zod";

// Schemas should match generated types where applicable

export const workspaceSchema = z.object({
  id: z.string(),
  workspace: z.literal(true),
  dis: z.string(),
  description: z.string().optional(),
  shellConfig: z.record(z.unknown()).optional(),
  createdAt: z.string().optional(),
  updatedAt: z.string().optional(),
});

// Block schemas remain manual (complex recursive types)
export const blockBaseSchema = z.object({
  id: z.string(),
  type: z.string(),
  visible: z.boolean().optional(),
  className: z.string().optional(),
});

export const textBlockSchema = blockBaseSchema.extend({
  type: z.literal("text"),
  props: z.object({
    content: z.string(),
    variant: z.enum(["h1", "h2", "h3", "h4", "label", "body", "caption", "code"]).optional(),
    weight: z.enum(["normal", "medium", "semibold", "bold"]).optional(),
    color: z.string().optional(),
    align: z.enum(["left", "center", "right"]).optional(),
  }),
});
```

### Step 3: Update Block Imports

```typescript
// app/blocks/primitives/text.tsx

"use client";

import { useScope } from "@/app/lib/context/scope-context";
import { defineBlock } from "@/app/lib/registry";
import { textBlockSchema } from "@/app/lib/core";
import type { TextBlock } from "@/app/lib/core";  // Now from core
import { cn } from "@/lib/utils";

// ... rest unchanged
```

### Step 4: Entity Integration

Blocks can now reference generated entity types:

```typescript
// app/blocks/data/workspace-list.tsx

import type { Workspace } from "@/generated/types";

function WorkspaceListRenderer({ block }: { block: WorkspaceListBlock }) {
  const { data: workspaces } = useQuery<Workspace[]>({
    queryKey: ["workspaces"],
    queryFn: () => fetch("/api/v2/workspaces").then(r => r.json()).then(d => d.data),
  });
  
  // workspaces is typed as Workspace[]
}
```

### Step 5: Registry Update

```typescript
// app/lib/registry/registry.ts

import type { Block, BlockCategory } from "@/app/lib/core";

// Types from core (which re-exports generated)
export interface BlockDefinition<T extends Block> {
  type: string;
  category: BlockCategory;
  schema: z.ZodType<T>;
  renderer: React.FC<{ block: T; className?: string }>;
  metadata?: BlockMetadata;
}
```

## Acceptance Criteria

- [ ] AC-1: All blocks import types from core
- [ ] AC-2: Entity types come from generated
- [ ] AC-3: Block types remain functional
- [ ] AC-4: Schemas validate correctly
- [ ] AC-5: Registry works with new types
- [ ] AC-6: All existing block tests pass
- [ ] AC-7: Playground renders correctly

## Test Cases

### Unit Tests

1. ✓ Generated types import correctly
2. ✓ Block types extend BlockBase
3. ✓ Schemas validate valid configs
4. ✓ Schemas reject invalid configs

### Component Tests

1. ✓ All primitive blocks render
2. ✓ All layout blocks render
3. ✓ All form blocks render
4. ✓ All composed blocks render

### Integration Tests

1. ✓ Playground presets render
2. ✓ Variable interpolation works
3. ✓ Actions execute correctly

## Test Page

`/test/m4` - Block system validation:
- Render each block type
- Test with entity data
- Verify type safety

## Dependencies

- **Requires:** M3 (Type Generation)
- **Enables:** M5 (Data Fetching), M6 (AI Chat)

## Duration

Estimated: 1-2 sessions

---

## Notes

- Don't break existing blocks
- Incremental migration - one category at a time
- Test thoroughly at each step

