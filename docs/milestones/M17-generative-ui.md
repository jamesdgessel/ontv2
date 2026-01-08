# M17: Generative UI

## Goal
Implement the Generative UI feature that enables AI to generate valid Xeto block configurations from natural language descriptions. This powers AI-assisted dashboard and page creation.

## Deliverables
- [ ] `ui/lib/ai/gen-ui/generator.ts` - Block generation logic
- [ ] `ui/lib/ai/gen-ui/prompts.ts` - System prompts for generation
- [ ] `ui/lib/ai/gen-ui/validator.ts` - Block validation
- [ ] `ui/lib/ai/gen-ui/fixer.ts` - Auto-correction for invalid blocks
- [ ] `ui/lib/ai/tools/generate-ui.ts` - Generate UI tool
- [ ] `ui/app/api/v2/ai/generate-ui/route.ts` - Generation endpoint
- [ ] `ui/features/gen-ui/components/preview.tsx` - Live preview
- [ ] `ui/features/gen-ui/components/editor.tsx` - JSON editor with preview
- [ ] `ui/app/(dev)/test/m17/page.tsx` - Test page

## Implementation Details

### Generation System Prompt

```typescript
const SYSTEM_PROMPT = `
You are a UI generation assistant for Jammie, a block-based UI system.
Generate valid JSON block configurations based on user descriptions.

## Block Types Available
${blockCatalogSummary}

## Rules
1. Always generate valid JSON matching the block schemas
2. Use semantic theme colors (bg-primary, text-foreground, etc.)
3. Include meaningful IDs for all blocks
4. Nest blocks appropriately in containers
5. Use {{ variable }} syntax for dynamic content

## Output Format
Return ONLY valid JSON, no markdown or explanation.
Return a single block or an array of blocks.

## Examples
${examples}
`;
```

### Generation Pipeline

```typescript
async function generateUI(description: string, context?: GenerationContext): Promise<Block[]> {
  // 1. Build prompt with context
  const prompt = buildPrompt(description, context);
  
  // 2. Generate with structured output
  const result = await generateObject({
    model: getModel("anthropic", "claude-sonnet-4-20250514"),
    schema: z.array(blockSchema),
    system: SYSTEM_PROMPT,
    prompt,
  });
  
  // 3. Validate generated blocks
  const validation = validateBlocks(result.object);
  
  // 4. Auto-fix if needed
  if (!validation.valid) {
    return await autoFix(result.object, validation.errors);
  }
  
  return result.object;
}
```

### Block Validation

```typescript
function validateBlocks(blocks: Block[]): ValidationResult {
  const errors: ValidationError[] = [];
  
  for (const block of blocks) {
    // Check type exists
    if (!blockRegistry.has(block.type)) {
      errors.push({ block: block.id, error: `Unknown block type: ${block.type}` });
      continue;
    }
    
    // Validate against Zod schema
    const schema = blockRegistry.getSchema(block.type);
    const result = schema.safeParse(block);
    if (!result.success) {
      errors.push({ block: block.id, error: result.error.message });
    }
    
    // Recursive validation for children
    if (block.children) {
      const childResult = validateBlocks(block.children);
      errors.push(...childResult.errors);
    }
  }
  
  return { valid: errors.length === 0, errors };
}
```

### Auto-Fix System

```typescript
async function autoFix(blocks: Block[], errors: ValidationError[]): Promise<Block[]> {
  const fixPrompt = `
The following blocks have validation errors:

Blocks:
${JSON.stringify(blocks, null, 2)}

Errors:
${errors.map(e => `- ${e.block}: ${e.error}`).join("\n")}

Fix the blocks to resolve these errors. Return valid JSON only.
`;

  const result = await generateObject({
    model: getModel("anthropic", "claude-sonnet-4-20250514"),
    schema: z.array(blockSchema),
    prompt: fixPrompt,
  });
  
  return result.object;
}
```

### Generate UI Tool

```typescript
const generateUITool = tool({
  name: "generate_ui",
  description: "Generate UI block configurations from a natural language description",
  parameters: z.object({
    description: z.string().describe("Description of the desired UI"),
    context: z.object({
      currentPage: z.string().optional(),
      availableData: z.array(z.string()).optional(),
      targetContainer: z.string().optional(),
    }).optional(),
  }),
  
  async execute({ description, context }) {
    const blocks = await generateUI(description, context);
    return {
      success: true,
      blocks,
      preview: renderBlocksToHtml(blocks), // For AI to see result
    };
  }
});
```

### Streaming Generation

```typescript
async function streamGenerateUI(description: string): AsyncIterable<GenerationEvent> {
  yield { type: "start", message: "Generating UI..." };
  
  // Generate
  const blocks = await generateUI(description);
  yield { type: "generated", blocks };
  
  // Validate
  const validation = validateBlocks(blocks);
  if (!validation.valid) {
    yield { type: "fixing", errors: validation.errors };
    const fixed = await autoFix(blocks, validation.errors);
    yield { type: "fixed", blocks: fixed };
    return;
  }
  
  yield { type: "complete", blocks };
}
```

## API Endpoints

```
POST /api/v2/ai/generate-ui
Body: { description: string, context?: object }
Response: { blocks: Block[], errors?: ValidationError[] }

POST /api/v2/ai/generate-ui/stream
Body: { description: string, context?: object }
Response: Server-Sent Events stream
```

## Acceptance Criteria
- [ ] Natural language → valid block JSON
- [ ] Streaming generation with progress
- [ ] Validation against block schemas
- [ ] Auto-correction for invalid blocks
- [ ] generate_ui tool available to agents
- [ ] Preview component renders generated blocks
- [ ] Editor shows JSON with live preview
- [ ] Context-aware generation (current page, data)
- [ ] Multiple block types generated correctly
- [ ] Nested containers handled properly

## Test Cases
1. "Create a dashboard with 4 stat cards"
2. "Build a form with name, email, and submit button"
3. "Make a navigation sidebar with 5 items"
4. "Create a table showing user data"
5. "Build a hero section with title and CTA"
6. Invalid generation → auto-fix
7. Tool calling from chat

