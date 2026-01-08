# Feature: Generative UI

> AI-generated block configurations from natural language prompts.

---

## Overview

Generative UI allows users to describe interfaces in natural language and receive valid block configurations that render immediately. The AI generates JSON that conforms to block schemas.

## Requirements

### Functional

- [ ] FR-1: Generate valid block configs from text descriptions
- [ ] FR-2: Stream generation for progressive rendering
- [ ] FR-3: Validate output against block schemas
- [ ] FR-4: Auto-retry with error hints on validation failure
- [ ] FR-5: Context-aware generation (available data, variables)
- [ ] FR-6: Support editing existing blocks via natural language

### Non-Functional

- Performance: First block renders < 2s
- Accuracy: 95%+ valid output rate
- Context: Support up to 50 existing blocks as context

## Generation Pipeline

```
User Prompt
    │
    ▼
┌─────────────────────┐
│  Context Building   │  ← Available blocks, data sources, variables
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│    LLM Generation   │  ← Streaming JSON output
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  JSON Parsing       │  ← Extract blocks from stream
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Schema Validation  │  ← Zod schema validation
└──────────┬──────────┘
           │
      ┌────┴────┐
      │ Valid?  │
      └────┬────┘
           │
    ┌──────┴──────┐
    ▼             ▼
┌────────┐   ┌────────────┐
│ Render │   │ Retry with │
│ Blocks │   │ error hint │
└────────┘   └────────────┘
```

## Data Structures

### Generation Request

```typescript
interface GenerateUIRequest {
  prompt: string;              // User's description
  context?: {
    existingBlocks?: Block[];  // Current blocks for editing
    variables?: VarDef[];      // Available variables
    dataSources?: string[];    // Available data source IDs
    constraints?: {
      maxBlocks?: number;
      allowedTypes?: string[];
      excludeTypes?: string[];
    };
  };
  stream?: boolean;            // Enable streaming
}
```

### Generation Response

```typescript
interface GenerateUIResponse {
  blocks: Block[];             // Generated blocks
  metadata: {
    tokensUsed: number;
    generationTime: number;
    validationAttempts: number;
  };
}
```

## API Endpoint

### POST /api/v2/ai/generate-ui

Generate blocks from prompt.

**Request:**
```json
{
  "prompt": "Create a user profile card with avatar, name, email, and a status badge",
  "context": {
    "variables": [
      { "key": "userName", "type": "string" },
      { "key": "userEmail", "type": "string" },
      { "key": "userStatus", "type": "string" }
    ]
  },
  "stream": true
}
```

**Response (streaming):**
```
data: {"type":"partial","json":"[{\"id\":\"profile"}
data: {"type":"partial","json":"-card\",\"type\":\"card\""}
data: {"type":"partial","json":",\"props\":{\"title\":"}
...
data: {"type":"complete","blocks":[...]}
```

**Response (non-streaming):**
```json
{
  "data": {
    "blocks": [
      {
        "id": "profile-card",
        "type": "card",
        "props": { "title": "{{ userName }}" },
        "children": [
          {
            "id": "avatar",
            "type": "avatar",
            "props": { "fallback": "{{ userName }}" }
          },
          {
            "id": "name",
            "type": "text",
            "props": { "content": "{{ userName }}", "variant": "h3" }
          },
          {
            "id": "email",
            "type": "text",
            "props": { "content": "{{ userEmail }}", "variant": "caption" }
          },
          {
            "id": "status-badge",
            "type": "badge",
            "props": { "text": "{{ userStatus }}" }
          }
        ]
      }
    ]
  }
}
```

## System Prompt

```typescript
const GENERATE_UI_SYSTEM_PROMPT = `
You are a UI generator that creates JSON block configurations.

## Available Block Types

### Primitives
- text: { content, variant?, weight?, color?, align? }
- button: { label?, icon?, variant?, action }
- icon: { name, size?, color? }
- image: { src, alt, width?, height? }
- link: { href, label?, external? }
- divider: { orientation?, label? }
- spacer: { size? }

### Layout
- container: { layout?, style?, children }
- grid: { columns?, gap?, children }
- card: { title?, description?, children }

### Forms
- input: { placeholder?, varKey?, type? }
- select: { options, placeholder?, varKey? }
- checkbox: { label?, varKey? }
- switch: { label?, varKey? }
- textarea: { placeholder?, varKey?, rows? }

### Composed
- stat-card: { label, value, icon?, change?, changeType? }
- alert: { title?, description, variant?, icon? }
- badge: { text, variant?, size? }
- avatar: { src?, fallback, size? }
- progress: { value, max?, variant? }
- list-item: { title, description?, avatar?, action? }

### Data
- bound-table: { sourceId, columns }
- filter: { sourceId, field, type, label? }

### Template
- repeat: { each, as, template }
- if: { condition, then, else? }

## Rules

1. Always generate valid JSON arrays
2. Use unique IDs for each block (kebab-case)
3. Use {{ varName }} for variable interpolation
4. Nest children inside container blocks
5. Match requested layout and styling
6. Use semantic color tokens (primary, secondary, destructive)

## Example Output

\`\`\`json
[
  {
    "id": "header-section",
    "type": "container",
    "layout": { "direction": "row", "justify": "between" },
    "children": [
      { "id": "title", "type": "text", "props": { "content": "Dashboard", "variant": "h1" } },
      { "id": "add-btn", "type": "button", "props": { "label": "Add New", "action": { "type": "open-modal", "modal": "add-item" } } }
    ]
  }
]
\`\`\`

Generate only the JSON array, no explanation.
`;
```

## Validation & Retry

```typescript
async function generateWithRetry(
  prompt: string,
  context: GenerationContext,
  maxAttempts = 3
): Promise<Block[]> {
  let lastError: string | null = null;
  
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    const enhancedPrompt = lastError
      ? `${prompt}\n\nPrevious attempt failed: ${lastError}\nPlease fix and try again.`
      : prompt;
    
    const result = await generateBlocks(enhancedPrompt, context);
    
    const validation = blockSchema.array().safeParse(result);
    
    if (validation.success) {
      return validation.data;
    }
    
    lastError = formatZodError(validation.error);
    console.warn(`Generation attempt ${attempt} failed:`, lastError);
  }
  
  throw new Error(`Failed to generate valid blocks after ${maxAttempts} attempts`);
}
```

## UI Components

### GenerativeUIPanel

- Text input for prompts
- Preview area with live rendering
- History of generated blocks
- Copy/Insert buttons

### GenerativeUIChat

- Integrated with chat panel
- Tool calls for generation
- Inline block preview
- Edit suggestions

### BlockEditor

- Edit existing blocks via natural language
- "Change the color to blue"
- "Add a button to this card"
- "Make this a 3-column grid"

## Test Cases

### Unit Tests

1. ✓ Parse partial JSON streams
2. ✓ Validate generated blocks
3. ✓ Retry logic on validation failure

### Integration Tests

1. ✓ Generate simple text block
2. ✓ Generate complex nested layout
3. ✓ Generate form with variable binding
4. ✓ Handle invalid prompts gracefully

### E2E Tests

1. ✓ Full generation flow
2. ✓ Streaming renders progressively
3. ✓ Generated blocks are interactive

## Edge Cases

- Very vague prompts ("make something")
- Requests for unsupported blocks
- Very complex nested structures
- Generation timeout
- Malformed JSON in stream

## Example Generations

### Simple Card

**Prompt:** "A card showing a user's name and email"

**Output:**
```json
[{
  "id": "user-card",
  "type": "card",
  "props": { "title": "User Info" },
  "children": [
    { "id": "name", "type": "text", "props": { "content": "{{ userName }}", "variant": "h3" }},
    { "id": "email", "type": "text", "props": { "content": "{{ userEmail }}", "variant": "caption" }}
  ]
}]
```

### Dashboard Stats

**Prompt:** "3 stat cards showing revenue, users, and orders in a row"

**Output:**
```json
[{
  "id": "stats-row",
  "type": "grid",
  "columns": 3,
  "gap": 4,
  "children": [
    { "id": "revenue", "type": "stat-card", "props": { "label": "Revenue", "value": "{{ revenue }}", "icon": "DollarSign" }},
    { "id": "users", "type": "stat-card", "props": { "label": "Users", "value": "{{ userCount }}", "icon": "Users" }},
    { "id": "orders", "type": "stat-card", "props": { "label": "Orders", "value": "{{ orderCount }}", "icon": "ShoppingCart" }}
  ]
}]
```

## Test Pages

- `/test/gen-ui` - Basic generation
- `/test/gen-ui/streaming` - Streaming preview
- `/test/gen-ui/edit` - Edit existing blocks

---

## Dependencies

- Requires: AI providers, Block system, Schema validation
- Enables: No-code UI building

## Migration from V1

No significant changes - generative UI logic remains similar, just uses new API endpoints.

