# Xeto Library: ont.ai

> AI entities for agents, conversations, and tool calling.

---

## Overview

`ont.ai` defines entities for the AI chat system including agents, conversations, messages, and tools.

## Key Principles

1. **Inherit globals from OntEntity** - Never repeat `dis`, `createdAt`, etc.
2. **Use Choice for all role/status/mode enums** - Enables marker-based filtering
3. **Define bidirectional queries** - Both forward and inverse
4. **Consider Comp pattern for dataflow** - Messages have causal relationships

## Library Pragma

```xeto
// ont.ai/lib.xeto
pragma: Lib <
  doc: "Ontologent AI entities"
  version: "0.1.0"
  depends: {
    { lib: "sys", versions: "5.0.x" }
    { lib: "ont.os", versions: "0.1.x" }
    { lib: "ont.app", versions: "0.1.x" }
  }
  org: {
    dis: "Ontologent"
    uri: "https://ontologent.com"
  }
>
```

## Entity Hierarchy

```
OntEntity (ont.os) - provides globals: dis, description, icon, createdAt, etc.
├── Agent
│   └── conversations → Conversation[]
├── Conversation
│   ├── agentRef → Agent
│   ├── workspaceRef → Workspace
│   └── messages → Message[]
├── Message
│   ├── conversationRef → Conversation
│   └── toolCalls → ToolCall[]
├── Tool
│   └── agents ← Agent.tools (inverse)
├── ToolCall
│   ├── messageRef → Message
│   └── toolRef → Tool
├── Project
│   └── topics → Topic[]
└── Topic
    └── conversations → Conversation[]
```

## Specs

### Agent

```xeto
// ont.ai/agent.xeto

// AI agent configuration with specific capabilities.
Agent: OntEntity {
  agent                                                  // Marker
  dis: Str                                               // Override: required
  // description, icon, createdAt, updatedAt - inherited from globals
  
  systemPrompt:    Str                                   // System prompt (required)
  model:           Str?                                  // Preferred model
  provider:        Str?                                  // Preferred provider
  temperature:     Number? <minVal:0, maxVal:1>          // Temperature 0-1
  maxTokens:       Int?                                  // Max response tokens
  tools:           List?<of:Ref<of:Tool>>                // Available tools
  memoryStrategy:  MemoryStrategy?                       // Context handling
  responseStyle:   ResponseStyle?                        // Output format
  
  // Bidirectional queries
  conversations: Query<of:Conversation, inverse:"ont.ai::Conversation.agent">
}

// Memory strategy using Choice pattern
MemoryStrategy: Choice
NoMemory: MemoryStrategy { noMemory }           // readAll(agent and noMemory)
SlidingMemory: MemoryStrategy { slidingMemory } // Sliding window
SummaryMemory: MemoryStrategy { summaryMemory } // Summarize old messages

// Response style using Choice pattern
ResponseStyle: Choice
ConciseStyle: ResponseStyle { conciseStyle }
DetailedStyle: ResponseStyle { detailedStyle }
ConversationalStyle: ResponseStyle { conversationalStyle }
TechnicalStyle: ResponseStyle { technicalStyle }
```

### Conversation

```xeto
// ont.ai/conversation.xeto

// A chat conversation with an AI agent.
Conversation: OntEntity {
  conversation                                           // Marker
  // dis (title), createdAt, updatedAt - inherited from globals
  
  workspaceRef:    Ref<of:Workspace>                     // Parent workspace
  agentRef:        Ref<of:Agent>                         // Active agent
  projectRef:      Ref?<of:Project>                      // Optional project
  topicRef:        Ref?<of:Topic>                        // Optional topic
  model:           Str                                   // Model ID
  provider:        Str                                   // Provider ID
  systemPrompt:    Str?                                  // Override prompt
  participantMode: ParticipantMode?                      // Multi-agent mode
  
  // Bidirectional queries
  workspace: Query<of:Workspace, via:"workspaceRef">
  agent:     Query<of:Agent, via:"agentRef">
  project:   Query<of:Project, via:"projectRef">
  topic:     Query<of:Topic, via:"topicRef">
  messages:  Query<of:Message, inverse:"ont.ai::Message.conversation">
}

// Participant mode using Choice pattern
ParticipantMode: Choice
SingleMode: ParticipantMode { singleMode }   // Single agent
GroupMode: ParticipantMode { groupMode }     // Multiple agents via @mention
PanelMode: ParticipantMode { panelMode }     // All agents respond
```

### Message

```xeto
// ont.ai/message.xeto

// A single message in a conversation.
Message: OntEntity {
  message                                                // Marker
  // createdAt - inherited from globals
  
  conversationRef: Ref<of:Conversation>                  // Parent conversation
  role:            MessageRole                           // Message role (Choice)
  content:         Str                                   // Message content
  tokens:          Int?                                  // Token count
  toolCallId:      Str?                                  // For tool responses
  participantType: ParticipantType?                      // user or agent
  participantId:   Str?                                  // User/agent ID
  
  // Bidirectional queries
  conversation: Query<of:Conversation, via:"conversationRef">
  toolCalls:    Query<of:ToolCall, inverse:"ont.ai::ToolCall.message">
}

// CRITICAL: Use Choice for message roles - enables marker filtering
MessageRole: Choice
UserRole: MessageRole { userRole }           // readAll(message and userRole)
AssistantRole: MessageRole { assistantRole } // readAll(message and assistantRole)
SystemRole: MessageRole { systemRole }       // readAll(message and systemRole)
ToolRole: MessageRole { toolRole }           // readAll(message and toolRole)

// Participant type using Choice
ParticipantType: Choice
UserParticipant: ParticipantType { userParticipant }
AgentParticipant: ParticipantType { agentParticipant }
```

### Tool

```xeto
// ont.ai/tool.xeto

// A callable tool for AI agents.
Tool: OntEntity {
  tool                                                   // Marker
  dis: Str                                               // Override: required
  // description, createdAt, updatedAt - inherited from globals
  
  schema:      Dict                                      // JSON Schema for params
  handler:     Str                                       // Handler identifier
  category:    ToolCategory?                             // Tool category
  isBuiltin:   Bool?                                     // System tool
}

// Tool category using Choice
ToolCategory: Choice
DataTool: ToolCategory { dataTool }         // Data operations
UiTool: ToolCategory { uiTool }             // UI generation
CodeTool: ToolCategory { codeTool }         // Code execution
SearchTool: ToolCategory { searchTool }     // Search operations
SystemTool: ToolCategory { systemTool }     // System operations
```

### Tool Call

```xeto
// ont.ai/tool-call.xeto

// A tool invocation from a message.
ToolCall: OntEntity {
  toolCall                                               // Marker
  // createdAt - inherited from globals
  
  messageRef:  Ref<of:Message>                           // Parent message
  toolRef:     Ref<of:Tool>                              // Tool called
  callId:      Str                                       // Unique call ID
  arguments:   Dict                                      // Call arguments
  result:      Str?                                      // Call result
  status:      ToolCallStatus                            // Execution status
  startedAt:   DateTime?
  completedAt: DateTime?
  error:       Str?
  
  // Bidirectional queries
  message: Query<of:Message, via:"messageRef">
  tool:    Query<of:Tool, via:"toolRef">
}

// Tool call status using Choice
ToolCallStatus: Choice
PendingCall: ToolCallStatus { pendingCall }     // readAll(toolCall and pendingCall)
RunningCall: ToolCallStatus { runningCall }     // readAll(toolCall and runningCall)
CompletedCall: ToolCallStatus { completedCall } // readAll(toolCall and completedCall)
FailedCall: ToolCallStatus { failedCall }       // readAll(toolCall and failedCall)
```

### Project & Topic

```xeto
// ont.ai/organization.xeto

// Project for organizing conversations.
Project: OntEntity {
  project
  dis: Str                                               // Override: required
  // description, icon, color, sortOrder, archived, createdAt, updatedAt - inherited
  
  workspaceRef: Ref<of:Workspace>
  parentRef:    Ref?<of:Project>                         // Nesting
  
  // Bidirectional queries
  workspace: Query<of:Workspace, via:"workspaceRef">
  parent:    Query<of:Project, via:"parentRef">
  topics:    Query<of:Topic, inverse:"ont.ai::Topic.project">
  conversations: Query<of:Conversation, inverse:"ont.ai::Conversation.project">
}

// Topic within a project.
Topic: OntEntity {
  topic
  dis: Str                                               // Override: required
  // sortOrder, createdAt, updatedAt - inherited
  
  projectRef: Ref<of:Project>
  
  // Bidirectional queries
  project: Query<of:Project, via:"projectRef">
  conversations: Query<of:Conversation, inverse:"ont.ai::Conversation.topic">
}
```

## Instances

```xeto
// ont.ai/instances.xeto

// Default conversational agent
@default-agent: Agent {
  dis: "Assistant"
  description: "General-purpose AI assistant"
  systemPrompt: "You are a helpful AI assistant."
  temperature: 0.7
}

// Axon expert agent
@axon-agent: Agent {
  dis: "Axon Expert"
  description: "Specialist in Axon queries and SkySpark"
  systemPrompt: "You are an expert in Axon, the query language for SkySpark. Help users write and debug Axon expressions."
  temperature: 0.3
}

// UI generation agent
@ui-agent: Agent {
  dis: "UI Designer"
  description: "Generates UI block configurations"
  systemPrompt: "You generate JSON block configurations for UI. Output valid JSON arrays of blocks."
  tools: [@generate-ui-tool]
  temperature: 0.5
}

// Built-in tools
@generate-ui-tool: Tool {
  dis: "Generate UI"
  description: "Generate JSON block configurations from descriptions"
  handler: "generate_ui"
  category: UiTool {}  // Choice instance
  isBuiltin: true
  schema: {
    type: "object"
    properties: {
      description: { type: "string", description: "UI description" }
    }
    required: ["description"]
  }
}

@read-data-tool: Tool {
  dis: "Read Data"
  description: "Query data from SkySpark using Axon"
  handler: "read_data"
  category: DataTool {}  // Choice instance
  isBuiltin: true
  schema: {
    type: "object"
    properties: {
      query: { type: "string", description: "Axon query expression" }
    }
    required: ["query"]
  }
}
```

## File Structure

```
ont.ai/
├── lib.xeto          # Library pragma
├── agent.xeto        # Agent spec
├── conversation.xeto # Conversation spec
├── message.xeto      # Message spec
├── tool.xeto         # Tool spec
├── tool-call.xeto    # Tool call spec
├── organization.xeto # Project, Topic
└── instances.xeto    # Default agents, tools
```

## Generated TypeScript

```typescript
// generated/types/ont-ai.ts

interface Agent extends OntEntity {
  agent: true;
  dis: string;  // Required
  systemPrompt: string;
  model?: string;
  provider?: string;
  temperature?: number;
  maxTokens?: number;
  tools?: string[];
  memoryStrategy?: MemoryStrategyMarker;
  responseStyle?: ResponseStyleMarker;
}

// Choice generates union of marker types
type MessageRoleMarker = 
  | { userRole: true }
  | { assistantRole: true }
  | { systemRole: true }
  | { toolRole: true };

interface Message extends OntEntity {
  message: true;
  conversationRef: string;
  role: MessageRoleMarker;  // Choice type
  content: string;
  tokens?: number;
}

type ToolCallStatusMarker =
  | { pendingCall: true }
  | { runningCall: true }
  | { completedCall: true }
  | { failedCall: true };
```

## Axon Operations

### Create Conversation

```axon
instantiate(Conversation).merge({
  workspaceRef: @workspace-1,
  agentRef: @default-agent,
  model: "claude-sonnet-4-20250514",
  provider: "anthropic",
  createdAt: now(),
  updatedAt: now()
}) |> commit
```

### Add Message with Role Choice

```axon
instantiate(Message).merge({
  conversationRef: @conv-1,
  role: UserRole {},  // Choice instance
  content: "Hello, how are you?",
  createdAt: now()
}) |> commit
```

### Query by Role (Choice enables this!)

```axon
// Find all user messages - ONLY POSSIBLE with Choice pattern
readAll(message and userRole)

// Find all assistant messages
readAll(message and assistantRole)

// Find pending tool calls
readAll(toolCall and pendingCall)

// Find failed tool calls
readAll(toolCall and failedCall)
```

### Bidirectional Navigation

```axon
// From conversation to messages
readById(@conv-1).queryAll(@ont.ai::Conversation.messages)
  .sort((a,b) => a->createdAt <=> b->createdAt)

// From message to conversation
readById(@msg-1).queryAll(@ont.ai::Message.conversation)

// From tool call to message and tool
call: readById(@call-1)
call.queryAll(@ont.ai::ToolCall.message)
call.queryAll(@ont.ai::ToolCall.tool)
```

## Dependencies

- `ont.os` (0.1.x) - Base entities with globals
- `ont.app` (0.1.x) - Workspace ref

## Build Order

After `ont.app`:

```bash
bin/xeto compile src/xeto/ont.ai
```

---

## Best Practices

### DO ✓

1. **Use Choice for all role/status/mode** - `MessageRole`, `ToolCallStatus`, `ParticipantMode`, etc.
2. **Reference workspace** - All conversations scoped to workspace
3. **Track tokens** - For usage monitoring
4. **Store tool calls** - For debugging and audit
5. **Add participant info** - For multi-agent support
6. **Define bidirectional queries** - Navigate in both directions

### DON'T ✗

1. **Never use Enum for filterable types** - Use Choice instead
2. **Never repeat global slots** - They're inherited from `OntEntity`
3. **Never forget inverse queries** - Always define both directions
4. **Never store role as string** - Use Choice pattern

---

## Choice Pattern Deep Dive

### Why Choice over Enum?

| Aspect | Enum | Choice |
|--------|------|--------|
| Storage | String value: `"user"` | Marker tag: `userRole` |
| Filtering | `role=="user"` | `readAll(message and userRole)` |
| Type safety | String matching | Marker presence |
| Extensibility | Modify enum list | Add new Choice subtype |
| Performance | String comparison | Index lookup |

### Example: MessageRole

```xeto
// Enum approach (DON'T DO THIS)
MessageRole: Enum { user, assistant, system, tool }
Message: OntEntity { role: MessageRole }  // role: "user"

// Choice approach (DO THIS)
MessageRole: Choice
UserRole: MessageRole { userRole }
AssistantRole: MessageRole { assistantRole }
SystemRole: MessageRole { systemRole }
ToolRole: MessageRole { toolRole }

Message: OntEntity { role: MessageRole }  // userRole marker present
```

### Axon Query Comparison

```axon
// With Enum - string matching
readAll(message).findAll(m => m->role == "user")

// With Choice - marker filtering (FASTER, IDIOMATIC)
readAll(message and userRole)
```

