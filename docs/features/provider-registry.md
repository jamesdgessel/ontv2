# Feature: Provider & Tool Registry

## Overview
The Provider and Tool Registry system manages AI model providers (OpenAI, Anthropic, etc.) and executable tools that agents can invoke. Both are defined in Xeto and registered at runtime, enabling dynamic configuration and extensibility.

## 1. Purpose
- **Multi-provider support**: Use different AI providers interchangeably
- **Model selection**: Choose appropriate model per task/cost
- **Tool ecosystem**: Extensible set of capabilities for agents
- **Centralized management**: Single source of truth for AI configuration

---

# Part 1: AI Provider Registry

## 2. Core Concepts

### 2.1 Provider Definition

```xeto
// ont.ai::AIProvider
AIProvider: OntEntity {
  aiProvider
  dis:          Str                             // Display name (e.g., "OpenAI")
  providerId:   Str                             // Internal ID (e.g., "openai")
  baseUrl:      Str?                            // API base URL
  apiKeyEnvVar: Str                             // Env var for API key (e.g., "OPENAI_API_KEY")
  
  // Models
  models:       List<of:AIModel>
  defaultModel: Str                             // Default model ID
  
  // Capabilities
  capabilities: ProviderCapabilities
  
  // Status
  isAvailable: Bool? "false"                    // Computed from API key presence
  
  createdAt: DateTime?
  updatedAt: DateTime?
}
```

### 2.2 Model Definition

```xeto
// ont.ai::AIModel
AIModel: Dict {
  id:           Str                             // Model ID (e.g., "gpt-4o")
  dis:          Str                             // Display name
  contextWindow: Int                            // Max tokens
  maxOutput:    Int?                            // Max output tokens
  inputCost:    Number?                         // Cost per 1K input tokens
  outputCost:   Number?                         // Cost per 1K output tokens
  
  capabilities: ModelCapabilities
}

ModelCapabilities: Dict {
  streaming:      Bool? "true"
  functionCalling: Bool? "true"
  vision:         Bool? "false"
  jsonMode:       Bool? "false"
  reasoning:      Bool? "false"                 // o1-style reasoning
}
```

### 2.3 Provider Capabilities

```xeto
ProviderCapabilities: Dict {
  chat:        Bool? "true"
  completion:  Bool? "false"
  embedding:   Bool? "false"
  imageGen:    Bool? "false"
  speechToText: Bool? "false"
  textToSpeech: Bool? "false"
}
```

## 3. Built-in Providers

### OpenAI
```xeto
@openai-provider: AIProvider {
  dis: "OpenAI"
  providerId: "openai"
  apiKeyEnvVar: "OPENAI_API_KEY"
  defaultModel: "gpt-4o"
  
  models: [
    { id: "gpt-4o", dis: "GPT-4o", contextWindow: 128000 },
    { id: "gpt-4o-mini", dis: "GPT-4o Mini", contextWindow: 128000 },
    { id: "o1", dis: "o1", contextWindow: 200000, capabilities: { reasoning: true } },
    { id: "o1-mini", dis: "o1 Mini", contextWindow: 128000, capabilities: { reasoning: true } }
  ]
  
  capabilities: { chat: true, embedding: true, imageGen: true }
}
```

### Anthropic
```xeto
@anthropic-provider: AIProvider {
  dis: "Anthropic"
  providerId: "anthropic"
  apiKeyEnvVar: "ANTHROPIC_API_KEY"
  defaultModel: "claude-sonnet-4-20250514"
  
  models: [
    { id: "claude-sonnet-4-20250514", dis: "Claude Sonnet 4", contextWindow: 200000 },
    { id: "claude-opus-4-20250514", dis: "Claude Opus 4", contextWindow: 200000 }
  ]
  
  capabilities: { chat: true }
}
```

## 4. Provider Registry API

```typescript
interface ProviderRegistry {
  // Registration
  register(provider: AIProvider): void;
  
  // Access
  get(providerId: string): AIProvider | undefined;
  getModel(providerId: string, modelId?: string): LanguageModel;
  getAvailable(): AIProvider[];
  getAllConfigs(): AIProvider[];
  
  // Availability
  isAvailable(providerId: string): boolean;
}
```

---

# Part 2: Tool Registry

## 5. Tool Concepts

### 5.1 Tool Definition

```xeto
// ont.ai::Tool
Tool: OntEntity {
  tool
  dis:         Str                              // Display name
  toolId:      Str                              // Internal ID
  description: Str                              // For LLM understanding
  
  // Parameters (JSON Schema format)
  parameters: Dict                              // Zod/JSON Schema
  
  // Execution
  handler:    Str                               // Handler function name
  category:   ToolCategory
  
  // Permissions
  requiresApproval: Bool? "false"               // Human approval before execute
  permissions: List?<of:Permission>             // Required permissions
  
  createdAt: DateTime?
  updatedAt: DateTime?
}

ToolCategory: Enum {
  data          // Read/write data
  navigation    // UI navigation
  external      // External API calls
  generation    // Content generation
  system        // System operations
}

Permission: Enum {
  network
  filesystem
  database
  execute_code
}
```

### 5.2 Tool Parameters

Parameters use JSON Schema format for LLM compatibility:

```xeto
@create-object-tool: Tool {
  dis: "Create Object"
  toolId: "createObject"
  description: "Create a new object instance of a specified type"
  
  parameters: {
    type: "object"
    required: ["typeId", "data"]
    properties: {
      typeId: {
        type: "string"
        description: "The object type ID"
      }
      data: {
        type: "object"
        description: "The object data matching the type's slots"
      }
      workspaceId: {
        type: "string"
        description: "Optional workspace to create in"
      }
    }
  }
  
  handler: "createObjectHandler"
  category: "data"
}
```

## 6. Built-in Tools

### UI Tools
```xeto
@navigate-tool: Tool {
  toolId: "navigate"
  dis: "Navigate"
  description: "Navigate to a route in the application"
  parameters: { type: "object", properties: { route: { type: "string" } } }
  handler: "navigateHandler"
  category: "navigation"
}

@set-variable-tool: Tool {
  toolId: "setVariable"
  dis: "Set Variable"
  description: "Set a UI variable value"
  parameters: {
    type: "object"
    properties: {
      key: { type: "string" },
      value: { type: "any" }
    }
  }
  handler: "setVariableHandler"
  category: "data"
}
```

### Data Tools
```xeto
@query-tool: Tool {
  toolId: "queryData"
  dis: "Query Data"
  description: "Execute an Axon query against SkySpark"
  parameters: {
    type: "object"
    properties: {
      query: { type: "string", description: "Axon expression" },
      project: { type: "string" }
    }
  }
  handler: "queryDataHandler"
  category: "data"
  permissions: ["database"]
}

@create-object-tool: Tool {
  toolId: "createObject"
  dis: "Create Object"
  description: "Create a new object instance"
  // ... parameters as above
  handler: "createObjectHandler"
  category: "data"
}
```

### Generation Tools
```xeto
@generate-ui-tool: Tool {
  toolId: "generateUI"
  dis: "Generate UI"
  description: "Generate a block configuration from a natural language description"
  parameters: {
    type: "object"
    properties: {
      description: { type: "string" },
      context: { type: "string" }
    }
  }
  handler: "generateUIHandler"
  category: "generation"
}
```

## 7. Tool Registry API

```typescript
interface ToolRegistry {
  // Registration
  register(tool: Tool, handler: ToolHandler): void;
  
  // Access
  get(toolId: string): Tool | undefined;
  getAll(): Tool[];
  getByCategory(category: ToolCategory): Tool[];
  
  // Execution
  execute(toolId: string, params: unknown): Promise<ToolResult>;
}

type ToolHandler = (params: unknown, context: ToolContext) => Promise<ToolResult>;

type ToolContext = {
  workspaceId?: string;
  sessionId?: string;
  userId?: string;
  variables?: Record<string, unknown>;
};

type ToolResult = {
  success: boolean;
  result?: unknown;
  error?: string;
};
```

## 8. Agent Tool Assignment

Agents can have tools assigned:

```xeto
@code-helper-agent: Agent {
  dis: "Code Helper"
  tools: [@query-tool, @create-object-tool, @generate-ui-tool]
  // ... other agent config
}
```

Or inherit from workspace defaults:

```xeto
@ws-dev: Workspace {
  defaultTools: [@navigate-tool, @set-variable-tool, @query-tool]
}
```

## 9. API

### Providers
```
GET    /api/v2/ai/providers                     # List providers
GET    /api/v2/ai/providers/:id                 # Get provider details
GET    /api/v2/ai/providers/:id/models          # List provider models
```

### Tools
```
GET    /api/v2/ai/tools                         # List tools
GET    /api/v2/ai/tools/:id                     # Get tool definition
POST   /api/v2/ai/tools/:id/execute             # Execute tool
```

## 10. Tool Execution Flow

```
1. Agent decides to call tool
2. Tool registry validates parameters against schema
3. Check permissions (if requiresApproval, pause for human)
4. Execute handler with context
5. Return result to agent
6. Log tool call in session history
```

## 11. Acceptance Criteria

### Providers
- [ ] AIProvider Xeto spec defined
- [ ] OpenAI provider registered and working
- [ ] Anthropic provider registered and working
- [ ] Model selection per session/agent works
- [ ] Provider availability checked on startup
- [ ] API exposes provider/model info

### Tools
- [ ] Tool Xeto spec defined
- [ ] Tool registry with register/execute
- [ ] Built-in UI tools (navigate, setVariable)
- [ ] Built-in data tools (query, createObject)
- [ ] Tool parameters validated against schema
- [ ] Permission checking works
- [ ] Tool calls logged in session history
- [ ] Agents can invoke assigned tools

