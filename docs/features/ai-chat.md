# Feature: AI Chat System

## Overview
The AI Chat System provides a Cursor IDE-like conversational interface for interacting with AI agents, managing projects, and collaborating within workspaces. It features hierarchical organization, multi-agent collaboration, commands, rules, mentions, comments/reactions, and a flexible agent system—all underpinned by Xeto specifications and SkySpark persistence.

---

## 1. Hierarchy & Organization

```
User
├── Workspaces (e.g., "Work", "Personal", "Side Project")
│   ├── Workspace Agent (auto-bound, configurable)
│   ├── Projects (like ChatGPT projects)
│   │   ├── Project Agent (optional override)
│   │   ├── Topics (sub-groupings)
│   │   │   └── Sessions (chats)
│   │   └── Sessions (ungrouped)
│   ├── Dashboards
│   │   ├── Dashboard Agent (optional override)
│   │   └── Sessions (contextual)
│   └── Rules (scoped to workspace)
├── Agents (user's custom agents)
├── Commands (custom slash commands)
└── Settings
```

### Agent Inheritance

When chatting, agent config resolves in order (most specific wins):

```
Session Agent → Topic Agent → Project Agent → Dashboard Agent → Workspace Agent → Default Agent
```

Each level can:
- Override system prompt
- Add/remove tools
- Add rules
- Change model/provider

---

## 2. Core Entities (Xeto Specs)

### 2.1 ChatSession

```xeto
// ont.ai::ChatSession
ChatSession: OntEntity {
  chatSession                                    // Marker
  title:             Str?                        // Optional title
  workspaceRef:      Ref<of:Workspace>           // Parent workspace
  projectRef:        Ref?<of:Project>            // Optional project
  topicRef:          Ref?<of:Topic>              // Optional topic
  dashboardRef:      Ref?<of:Dashboard>          // Optional dashboard context
  
  // AI Config
  providerRef:       Ref<of:AIProvider>
  modelRef:          Ref<of:AIModel>
  agentRef:          Ref?<of:Agent>              // Override agent
  systemPrompt:      Str?                        // Override prompt
  
  // Multi-agent settings
  participantMode:   ParticipantMode "single"   // single, group, panel
  contextSharing:    ContextSharing "full"      // full, relevant, none
  turnTaking:        TurnTaking "free"          // free, sequential, moderated
  
  // Audit
  createdAt:         DateTime?
  updatedAt:         DateTime?
  
  // Queries
  messages:          Query<of:ChatMessage, via:"sessionRef">
  participants:      Query<of:SessionParticipant, via:"sessionRef">
  references:        Query<of:ChatReference, via:"sessionRef">
}

ParticipantMode: Enum {
  single    // Traditional 1:1 with default agent
  group     // Multiple participants, @mention to engage specific agent
  panel     // All active agents respond to every message
}

ContextSharing: Enum {
  full      // All participants see all messages
  relevant  // Only see messages addressed to them
  none      // Isolated context per participant
}

TurnTaking: Enum {
  free       // Anyone can respond anytime
  sequential // One at a time in order
  moderated  // Human approves each response
}
```

### 2.2 ChatMessage

```xeto
// ont.ai::ChatMessage
ChatMessage: OntEntity {
  chatMessage                                    // Marker
  sessionRef:        Ref<of:ChatSession>         // Parent session
  
  // Content
  role:              MessageRole
  content:           Str
  
  // Participant tracking
  participantType:   ParticipantType?            // user, agent
  participantId:     Str?                        // User or agent ID
  
  // Reply threading
  replyToParticipantId: Str?
  replyToMessageRef: Ref?<of:ChatMessage>
  
  // Mentions
  mentionedParticipantIds: List?<of:Str>
  
  // Tool calls
  toolCalls:         List?<of:ToolCall>
  toolCallId:        Str?                        // For tool results
  
  // Metadata
  tokens:            Int?
  createdAt:         DateTime?
  
  // Queries
  comments:          Query<of:Comment, via:"messageRef">
  reactions:         Query<of:Reaction, via:"targetRef">
}

MessageRole: Enum {
  user       // Human user input
  assistant  // AI assistant response
  system     // System prompt
  tool       // Tool result
}

ParticipantType: Enum {
  user
  agent
}
```

### 2.3 Project & Topic

```xeto
// ont.ai::Project
Project: OntEntity {
  project
  dis:           Str
  description:   Str?
  workspaceRef:  Ref<of:Workspace>
  parentRef:     Ref?<of:Project>                // For nesting
  agentRef:      Ref?<of:Agent>                  // Custom agent
  icon:          Str?
  color:         Str?
  order:         Int? "0"
  isArchived:    Bool? "false"
  createdAt:     DateTime?
  updatedAt:     DateTime?
  
  topics:        Query<of:Topic, via:"projectRef">
  sessions:      Query<of:ChatSession, via:"projectRef">
}

// ont.ai::Topic
Topic: OntEntity {
  topic
  dis:          Str
  description:  Str?
  projectRef:   Ref<of:Project>
  order:        Int? "0"
  createdAt:    DateTime?
  updatedAt:    DateTime?
  
  sessions:     Query<of:ChatSession, via:"topicRef">
}
```

### 2.4 SessionParticipant

```xeto
// ont.ai::SessionParticipant
SessionParticipant: OntEntity {
  sessionParticipant
  sessionRef:       Ref<of:ChatSession>
  participantType:  ParticipantType
  participantId:    Str                          // userId or agentId
  role:             ParticipantRole
  isDefaultAgent:   Bool? "false"
  joinedAt:         DateTime
  lastActiveAt:     DateTime?
  leftAt:           DateTime?
}

ParticipantRole: Enum {
  owner      // User who started the chat
  active     // Currently engaged in conversation
  observer   // Can see messages but doesn't auto-respond
  mentioned  // Was @mentioned into the conversation
}
```

---

## 3. Comments & Reactions

### 3.1 Comments

```xeto
// ont.ai::Comment
Comment: OntEntity {
  comment
  messageRef:        Ref<of:ChatMessage>
  sessionRef:        Ref<of:ChatSession>         // Denormalized
  authorType:        ParticipantType
  authorId:          Str
  content:           Str
  parentCommentRef:  Ref?<of:Comment>            // Threading
  isResolved:        Bool? "false"
  isPinned:          Bool? "false"
  createdAt:         DateTime?
  updatedAt:         DateTime?
}
```

### 3.2 Reactions

```xeto
// ont.ai::Reaction
Reaction: OntEntity {
  reaction
  targetType:  ReactionTarget
  targetRef:   Ref                               // Message, Comment, or Session
  authorType:  ParticipantType
  authorId:    Str
  emoji:       Str                               // e.g., "👍", "🔥"
  createdAt:   DateTime?
}

ReactionTarget: Enum {
  message
  comment
  session
}
```

---

## 4. Mentions System

### 4.1 Mention Syntax

| Syntax | Type | Behavior |
|--------|------|----------|
| `@James` | User | Tag user, notify |
| `@Agent:CodeHelper` | Agent | Bring agent into conversation |
| `@Workspace:Work` | Workspace | Include workspace context |
| `@Dashboard:Budget` | Dashboard | Include dashboard context |
| `@Project:Wedding` | Project | Include project context |
| `@file:schema.ts` | File | Include file contents |
| `@url:https://...` | URL | Fetch and include URL content |

### 4.2 Mention Entity

```xeto
// ont.ai::Mention
Mention: OntEntity {
  mention
  messageRef:     Ref?<of:ChatMessage>
  sessionRef:     Ref<of:ChatSession>
  mentionType:    MentionType
  targetId:       Str
  targetName:     Str?
  positionStart:  Int?
  positionEnd:    Int?
  createdAt:      DateTime?
}

MentionType: Enum {
  user
  agent
  workspace
  project
  dashboard
  file
  url
}
```

---

## 5. Commands System

### 5.1 Slash Commands

| Command | Description |
|---------|-------------|
| `/model <id>` | Switch model for session |
| `/agent <name>` | Switch to agent |
| `/clear` | Clear session messages |
| `/rules` | Show active rules |
| `/add-rule <rule>` | Add session rule |
| `/context` | Show current context |
| `/new` | New session |
| `/project <name>` | Switch/create project |
| `/topic <name>` | Switch/create topic |
| `/export` | Export session |
| `/share` | Share session |
| `/participants` | Show session participants |
| `/invite <agent>` | Add agent to session |
| `/settings` | Open settings |
| `/help` | Show available commands |

### 5.2 Command Entity

```xeto
// ont.ai::Command
Command: OntEntity {
  command
  name:        Str                               // e.g., "model", "clear"
  description: Str?
  syntax:      Str?                              // "/model <id>"
  handler:     Str                               // Handler function name
  category:    CommandCategory
  aliases:     List?<of:Str>                     // ["m", "mod"]
  parameters:  Dict?                             // JSON schema
  scope:       CommandScope
  isBuiltin:   Bool? "true"
  createdAt:   DateTime?
}

CommandCategory: Enum {
  chat
  agent
  workspace
  system
}

CommandScope: Enum {
  global
  workspace
  session
}
```

---

## 6. Rules System

### 6.1 Rule Layering

Rules are layered and merged in order of specificity:

```
1. Global always rules
2. Workspace rules
3. Project rules
4. Topic rules
5. Session rules
6. Inline message rules (most specific)
```

### 6.2 Inline Rules

```
[rule: be concise]
[rule: respond in Spanish]
[rule: use TypeScript examples]
```

### 6.3 Rule Entity

```xeto
// ont.ai::Rule
Rule: OntEntity {
  rule
  dis:        Str
  content:    Str                                // The rule text
  type:       RuleType
  scope:      RuleScope
  scopeId:    Str?                               // Workspace/project/session ID
  priority:   Int? "0"
  isActive:   Bool? "true"
  conditions: RuleConditions?
  tags:       List?<of:Str>
  createdAt:  DateTime?
  updatedAt:  DateTime?
}

RuleType: Enum {
  system       // Core system behavior (internal)
  user         // User-defined instructions
  always       // Always applied
  conditional  // Applied based on triggers
}

RuleScope: Enum {
  global
  workspace
  project
  session
}

RuleConditions: Dict {
  triggers: List?<of:Str>                        // Keywords that activate
  models:   List?<of:Str>                        // Model patterns (e.g., "gpt-4*")
}
```

---

## 7. Multi-Agent Collaboration

### 7.1 Session Modes

| Mode | Description |
|------|-------------|
| `single` | Traditional 1:1 with default agent |
| `group` | Multiple participants, @mention to engage specific agent |
| `panel` | All active agents respond to every message |

### 7.2 Agent Roles

| Role | Description |
|------|-------------|
| `owner` | User who started the chat |
| `active` | Currently engaged in conversation |
| `observer` | Can see messages but doesn't auto-respond |
| `mentioned` | Was @mentioned into the conversation |

### 7.3 Collaboration Patterns

Pre-built multi-agent workflows:

| Pattern | Agents | Behavior |
|---------|--------|----------|
| Code Review | CodeHelper, SecurityExpert | Both review, synthesize findings |
| Devil's Advocate | Assistant, Critic | Critic challenges every response |
| Research Panel | Analyst, Writer, FactChecker | Sequential: research → write → verify |
| Brainstorm | Creative, Practical, Technical | All respond in parallel |

### 7.4 Collaboration Entity

```xeto
// ont.ai::AgentCollaboration
AgentCollaboration: OntEntity {
  agentCollaboration
  dis:         Str
  description: Str?
  agents:      List<of:CollaboratorConfig>
  workflow:    CollaborationWorkflow
  synthesize:  Bool? "false"                     // Combine responses
  createdAt:   DateTime?
}

CollaboratorConfig: Dict {
  agentRef:         Ref<of:Agent>
  role:             Str?
  triggerCondition: Str?                         // When to engage
}

CollaborationWorkflow: Enum {
  parallel    // All respond simultaneously
  sequential  // One at a time
  conditional // Based on routing logic
}
```

---

## 8. Context Building

### 8.1 Context Sources

When generating a response, context is built from:

1. **System prompt** (from resolved agent)
2. **Active rules** (merged from all scopes)
3. **Session history** (with memory strategy)
4. **References** (dashboards, files, URLs mentioned)
5. **Participant context** (for multi-agent)
6. **User message** (with parsed mentions)

### 8.2 Memory Strategies

```xeto
MemoryStrategy: Enum {
  sliding   // Keep last N messages (default)
  summary   // Summarize older messages
  semantic  // Retrieve relevant messages via embedding
  full      // Keep all messages (expensive)
}
```

### 8.3 Context Priority (Token-Limited)

1. System prompt (always included)
2. Active rules (always included)
3. Recent messages (sliding window)
4. Mentioned context (@references)
5. Session participants (if group/panel)
6. Knowledge base results (if RAG enabled)

---

## 9. Agent Configuration

### 9.1 Agent Entity

```xeto
// ont.ai::Agent
Agent: OntEntity {
  agent
  dis:               Str
  description:       Str?
  systemPrompt:      Str
  
  // Model preferences
  modelRef:          Ref?<of:AIModel>
  providerRef:       Ref?<of:AIProvider>
  temperature:       Number? <minVal:0, maxVal:1>
  maxTokens:         Int? <minVal:1, maxVal:4096>
  
  // Tools
  tools:             List?<of:Ref<of:Tool>>
  
  // Behavior
  memoryStrategy:    MemoryStrategy "sliding"
  responseStyle:     ResponseStyle "conversational"
  personality:       Str?
  
  // Capabilities
  canCreateFiles:    Bool? "false"
  canExecuteCode:    Bool? "false"
  canAccessNetwork:  Bool? "false"
  
  // Inheritance
  parentAgentRef:    Ref?<of:Agent>
  
  // Stats
  totalTokens:       Int? "0"
  totalSessions:     Int? "0"
  lastUsedAt:        DateTime?
  
  // Audit
  createdAt:         DateTime?
  updatedAt:         DateTime?
}

ResponseStyle: Enum {
  concise
  detailed
  conversational
  technical
}
```

### 9.2 Workspace Agent Binding

```xeto
// ont.ai::WorkspaceAgent
WorkspaceAgent: OntEntity {
  workspaceAgent
  workspaceRef:   Ref<of:Workspace>
  agentRef:       Ref<of:Agent>
  scopeType:      AgentScopeType
  scopeId:        Str?                           // Specific project/dashboard/topic ID
  priority:       Int? "0"
  createdAt:      DateTime?
}

AgentScopeType: Enum {
  workspace
  project
  dashboard
  topic
}
```

---

## 10. API Endpoints

### Sessions
```
GET    /api/v2/ai/sessions                       # List sessions
POST   /api/v2/ai/sessions                       # Create session
GET    /api/v2/ai/sessions/:id                   # Get session with messages
PUT    /api/v2/ai/sessions/:id                   # Update session
DELETE /api/v2/ai/sessions/:id                   # Delete session
```

### Messages
```
GET    /api/v2/ai/sessions/:id/messages          # List messages
POST   /api/v2/ai/sessions/:id/messages          # Send message (non-streaming)
```

### Streaming
```
POST   /api/v2/ai/chat                           # Streaming chat endpoint (SSE)
```

### Participants
```
GET    /api/v2/ai/sessions/:id/participants      # List participants
POST   /api/v2/ai/sessions/:id/participants      # Add participant
DELETE /api/v2/ai/sessions/:id/participants/:pid # Remove participant
```

### Comments
```
GET    /api/v2/ai/messages/:id/comments          # List comments
POST   /api/v2/ai/messages/:id/comments          # Add comment
PUT    /api/v2/ai/comments/:id                   # Update comment
DELETE /api/v2/ai/comments/:id                   # Delete comment
POST   /api/v2/ai/comments/:id/resolve           # Resolve comment
```

### Reactions
```
POST   /api/v2/ai/reactions                      # Add reaction
DELETE /api/v2/ai/reactions/:id                  # Remove reaction
GET    /api/v2/ai/reactions?targetId=x           # List reactions
```

### Commands
```
GET    /api/v2/ai/commands                       # List commands
POST   /api/v2/ai/commands/execute               # Execute command
POST   /api/v2/ai/commands/suggest               # Get command suggestions
```

### Rules
```
GET    /api/v2/ai/rules                          # List rules (with scope filter)
POST   /api/v2/ai/rules                          # Create rule
PUT    /api/v2/ai/rules/:id                      # Update rule
DELETE /api/v2/ai/rules/:id                      # Delete rule
GET    /api/v2/ai/rules/resolve                  # Resolve rules for context
```

### Projects & Topics
```
GET    /api/v2/ai/projects                       # List projects
POST   /api/v2/ai/projects                       # Create project
GET    /api/v2/ai/projects/:id                   # Get project
PUT    /api/v2/ai/projects/:id                   # Update project
DELETE /api/v2/ai/projects/:id                   # Delete project
GET    /api/v2/ai/projects/:id/topics            # List topics
POST   /api/v2/ai/projects/:id/topics            # Create topic
```

### Workspace Agents
```
GET    /api/v2/workspaces/:id/agents             # List bound agents
POST   /api/v2/workspaces/:id/agents             # Bind agent
DELETE /api/v2/workspace-agents/:id              # Unbind agent
```

### Collaborations
```
GET    /api/v2/ai/collaborations                 # List collaboration patterns
POST   /api/v2/ai/collaborations/quick           # Quick multi-agent session
POST   /api/v2/ai/collaborations/:id/execute     # Execute collaboration
```

---

## 11. UI Components

### Chat Components
- `ChatView` - Main chat interface
- `MessageList` - Message list with virtual scrolling
- `MessageInput` - Input with @mention, /command autocomplete
- `MessageBubble` - Message with participant avatar, reactions, comments
- `ChatParticipants` - Participant list/avatars
- `CommentThread` - Comment thread on a message
- `AgentSwitcher` - Quick agent switch dropdown

### Organization Components
- `ProjectList` - Project sidebar
- `TopicTabs` - Topic tabs within project
- `SessionList` - Session list with filters
- `WorkspaceNav` - Workspace switcher

### Command Components
- `CommandPalette` - Slash command autocomplete
- `MentionPopover` - @mention autocomplete
- `RuleEditor` - Rule creation/editing

---

## 12. Acceptance Criteria

### Core Chat
- [ ] Create and manage chat sessions
- [ ] Send messages with streaming responses
- [ ] Messages persist to SkySpark
- [ ] Tool calling works with structured I/O

### Organization
- [ ] Sessions organized by project/topic
- [ ] Agent inheritance resolves correctly
- [ ] Workspace-scoped agent binding works

### Multi-Agent
- [ ] Single, group, and panel modes work
- [ ] @mention brings agent into conversation
- [ ] Collaboration patterns execute correctly

### Interactions
- [ ] Comments on messages work (threading, resolve)
- [ ] Reactions (emoji) on messages/comments
- [ ] @mentions parsed and linked

### Commands & Rules
- [ ] Slash commands execute correctly
- [ ] Rules layered by scope priority
- [ ] Inline rules parsed from messages

### Performance
- [ ] First token < 500ms
- [ ] 50+ tokens/second streaming
- [ ] Graceful degradation on provider errors
