# M3: Type Generation

> Generate TypeScript types from Xeto specs.

---

## Goal

Build tooling to automatically generate TypeScript types from Xeto specs, ensuring type safety matches data layer.

## Deliverables

### Files to Create

- [ ] `scripts/xeto-to-ts.ts` - Generator script
- [ ] `scripts/xeto-parser.ts` - Xeto parsing utilities
- [ ] `generated/types/ont-os.ts` - Generated types
- [ ] `generated/types/ont-app.ts` - Generated types
- [ ] `generated/types/ont-ai.ts` - Generated types
- [ ] `generated/types/index.ts` - Barrel export

### Files to Modify

- [ ] `package.json` - Add generate:types script

## Implementation Details

### Step 1: Type Mapping

```typescript
// scripts/xeto-to-ts.ts

const XETO_TO_TS: Record<string, string> = {
  "Str": "string",
  "Int": "number",
  "Number": "number",
  "Bool": "boolean",
  "DateTime": "string",
  "Date": "string",
  "Time": "string",
  "Ref": "string",
  "Marker": "true",
  "Dict": "Record<string, unknown>",
  "List": "unknown[]",
  "Obj": "unknown",
};
```

### Step 2: Xeto Parser

```typescript
// scripts/xeto-parser.ts

interface XetoSpec {
  name: string;
  base: string;
  isAbstract: boolean;
  slots: XetoSlot[];
  meta: Record<string, unknown>;
}

interface XetoSlot {
  name: string;
  type: string;
  optional: boolean;
  default?: unknown;
  meta: Record<string, unknown>;
}

export function parseXetoFile(content: string): XetoSpec[] {
  // Parse .xeto file to AST
  // Handle:
  // - Comments
  // - Spec declarations
  // - Slot definitions
  // - Meta tags
  // - Refs with <of:Type>
  // - Lists with <of:Type>
  // - Enums
  // - Choices
}
```

### Step 3: TypeScript Generator

```typescript
// scripts/xeto-to-ts.ts

function generateInterface(spec: XetoSpec): string {
  const lines: string[] = [];
  
  // JSDoc
  lines.push(`/**`);
  lines.push(` * ${spec.name} - Generated from Xeto`);
  if (spec.isAbstract) {
    lines.push(` * @abstract`);
  }
  lines.push(` */`);
  
  // Interface declaration
  const extendsClause = spec.base !== "Dict" ? ` extends ${spec.base}` : "";
  lines.push(`export interface ${spec.name}${extendsClause} {`);
  
  // Slots
  for (const slot of spec.slots) {
    const optional = slot.optional ? "?" : "";
    const tsType = mapType(slot.type);
    lines.push(`  ${slot.name}${optional}: ${tsType};`);
  }
  
  lines.push(`}`);
  
  return lines.join("\n");
}

function mapType(xetoType: string): string {
  // Handle Ref<of:Type>
  if (xetoType.startsWith("Ref<of:")) {
    return "string"; // Refs are strings
  }
  
  // Handle List<of:Type>
  if (xetoType.startsWith("List<of:")) {
    const innerType = xetoType.match(/List<of:(\w+)>/)?.[1];
    return `${mapType(innerType || "unknown")}[]`;
  }
  
  // Handle Query (becomes array type)
  if (xetoType.startsWith("Query<of:")) {
    return "never"; // Queries not serialized
  }
  
  return XETO_TO_TS[xetoType] || xetoType;
}
```

### Step 4: Enum Generation

```typescript
function generateEnum(spec: XetoSpec): string {
  const values = spec.slots.map(s => `"${s.name}"`).join(" | ");
  return `export type ${spec.name} = ${values};`;
}
```

### Step 5: Generation Script

```typescript
// scripts/xeto-to-ts.ts

async function main() {
  const libs = ["ont.os", "ont.app", "ont.ai"];
  
  for (const lib of libs) {
    const files = await glob(`skyspark/src/xeto/${lib.replace(".", "/")}/*.xeto`);
    const specs: XetoSpec[] = [];
    
    for (const file of files) {
      if (file.includes("lib.xeto")) continue;
      const content = await fs.readFile(file, "utf-8");
      specs.push(...parseXetoFile(content));
    }
    
    const tsContent = generateLibrary(lib, specs);
    await fs.writeFile(`generated/types/${lib.replace(".", "-")}.ts`, tsContent);
  }
  
  // Generate barrel
  await fs.writeFile("generated/types/index.ts", `
export * from "./ont-os";
export * from "./ont-app";
export * from "./ont-ai";
  `);
}
```

### Step 6: npm Script

```json
{
  "scripts": {
    "generate:types": "tsx scripts/xeto-to-ts.ts"
  }
}
```

## Expected Output

```typescript
// generated/types/ont-app.ts

/**
 * Workspace - Generated from Xeto
 */
export interface Workspace {
  id: string;
  workspace: true;
  dis: string;
  description?: string;
  shellConfig?: ShellConfig;
  defaultAgent?: string;
  createdAt?: string;
  updatedAt?: string;
}

/**
 * Dashboard - Generated from Xeto
 */
export interface Dashboard {
  id: string;
  dashboard: true;
  dis: string;
  workspaceRef: string;
  layout?: DashboardLayout;
  route?: string;
  icon?: string;
  sortOrder?: number;
  createdAt?: string;
  updatedAt?: string;
}

/**
 * DashboardLayout - Generated from Xeto
 */
export interface DashboardLayout {
  columns: number;
  rowHeight: number;
  gap: number;
}

/**
 * WidgetType - Generated from Xeto
 * Choice type - use marker for selection
 */
export type WidgetTypeMarker =
  | { chartWidget: true }
  | { tableWidget: true }
  | { cardWidget: true }
  | { statWidget: true }
  | { blockWidget: true };
```

## Acceptance Criteria

- [ ] AC-1: Parser handles all Xeto syntax
- [ ] AC-2: Types generated for ont.os
- [ ] AC-3: Types generated for ont.app
- [ ] AC-4: Types generated for ont.ai
- [ ] AC-5: Enums generate as union types
- [ ] AC-6: Optional slots marked correctly
- [ ] AC-7: Refs map to string
- [ ] AC-8: Lists map to arrays
- [ ] AC-9: npm script works

## Test Cases

### Unit Tests

1. ✓ Parse simple spec
2. ✓ Parse spec with slots
3. ✓ Parse spec with meta
4. ✓ Parse enum
5. ✓ Parse choice
6. ✓ Generate interface
7. ✓ Generate enum type

### Integration Tests

1. ✓ Full ont.os generation
2. ✓ Full ont.app generation
3. ✓ Full ont.ai generation
4. ✓ Types compile without errors

## Test Page

`/test/m3` - Type validation:
- Display generated types
- Test type guards
- Validate API responses match types

## Dependencies

- **Requires:** M0 (Xeto specs)
- **Enables:** M4 (Block System Port)

## Duration

Estimated: 2 sessions

---

## Notes

- Start simple, handle complex cases incrementally
- Consider using existing Xeto parser if available
- Generated files should not be edited manually

