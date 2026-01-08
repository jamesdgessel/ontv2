# Feature: Workflow System

## Overview
The Workflow System provides LangGraph-based orchestration for complex multi-step AI workflows. Workflows are defined as JSON/Xeto configurations with nodes (agents, tools, routers, human input) and edges (direct, conditional), compiled to executable state graphs at runtime.

## 1. Purpose
- **Complex automation**: Multi-step processes with branching logic
- **Human-in-the-loop**: Pause for user verification or input
- **Agent orchestration**: Coordinate multiple AI agents
- **Persistent state**: Checkpoint and resume workflows
- **Visual debugging**: Track execution through node graph

## 2. Core Concepts

### 2.1 Workflow Structure

```
Workflow
├── Nodes (processing units)
│   ├── Agent nodes (invoke AI)
│   ├── Tool nodes (execute tools)
│   ├── Router nodes (conditional branching)
│   ├── Human nodes (wait for input)
│   ├── Handoff nodes (transfer to another agent)
│   └── Subgraph nodes (nested workflows)
│
├── Edges (connections)
│   ├── Direct edges (always follow)
│   └── Conditional edges (based on state)
│
└── State (data flowing through)
    ├── Schema (field definitions)
    └── Reducers (how to update)
```

### 2.2 Node Types

| Type | Description | Use Case |
|------|-------------|----------|
| `agent` | Invokes an AI agent | Generate content, analyze data |
| `tool` | Executes a registered tool | API calls, computations |
| `router` | Conditional branching | Decision points |
| `human` | Pauses for user input | Approvals, corrections |
| `handoff` | Transfers to another agent | Escalation, specialization |
| `subgraph` | Nested workflow | Reusable sub-processes |

## 3. Xeto Specs

### 3.1 Workflow Definition

```xeto
// ont.workflow::WorkflowConfig
WorkflowConfig: OntEntity {
  workflowConfig
  dis:          Str
  description:  Str?
  workspaceRef: Ref?<of:Workspace>
  
  // Graph structure
  nodes:        List<of:WorkflowNode>
  edges:        List<of:WorkflowEdge>
  entryPoint:   Str                             // Starting node ID
  finishPoints: List<of:Str>                    // Terminal node IDs
  
  // State
  stateSchema:  StateSchema
  initialState: Dict?
  
  // Metadata
  version:   Int? "1"
  tags:      List?<of:Str>
  createdAt: DateTime?
  updatedAt: DateTime?
}
```

### 3.2 Node Definitions

```xeto
// ont.workflow::WorkflowNode
WorkflowNode: Dict {
  id:          Str
  type:        NodeType
  name:        Str?
  description: Str?
  config:      NodeConfig
}

NodeType: Enum {
  agent
  tool
  router
  human
  handoff
  subgraph
}
```

### 3.3 Node Configs

```xeto
// Agent node - invokes AI agent
AgentNodeConfig: Dict {
  agentRef:             Ref<of:Agent>
  systemPromptOverride: Str?
  inputMapping:         Dict?<of:Str>           // state.field → agent input
  outputKey:            Str? "lastResponse"
  tools:                List?<of:Str>           // Additional tool IDs
}

// Tool node - executes registered tool
ToolNodeConfig: Dict {
  toolId:       Str
  inputMapping: Dict<of:Str>                    // state.field → tool param
  outputKey:    Str
}

// Router node - conditional branching
RouterNodeConfig: Dict {
  conditions: List<of:RouterCondition>
  default:    Str                               // Fallback node ID
}

RouterCondition: Dict {
  when:   Str                                   // JS expression on state
  target: Str                                   // Target node ID
}

// Human node - pause for user input
HumanNodeConfig: Dict {
  prompt:      Str                              // Template shown to user
  inputSchema: Dict?<of:InputFieldType>         // Expected fields
  choices:     List?<of:Str>                    // For choice inputs
  outputKey:   Str
  timeout:     Duration?                        // Optional timeout
}

InputFieldType: Enum { string, number, boolean, choice }

// Handoff node - transfer to another agent
HandoffNodeConfig: Dict {
  targetAgentRef:  Ref<of:Agent>
  preserveContext: Bool? "true"
  handoffMessage:  Str?
  outputKey:       Str?
}

// Subgraph node - nested workflow
SubgraphNodeConfig: Dict {
  workflowRef:   Ref<of:WorkflowConfig>
  inputMapping:  Dict?<of:Str>                  // Parent → child state
  outputMapping: Dict?<of:Str>                  // Child → parent state
}
```

### 3.4 Edges

```xeto
// ont.workflow::WorkflowEdge
WorkflowEdge: Dict <choice> {
  direct:      DirectEdge
  conditional: ConditionalEdge
}

DirectEdge: Dict {
  from: Str
  to:   Str
}

ConditionalEdge: Dict {
  from:       Str
  conditions: List<of:RouterCondition>
  default:    Str?
}
```

### 3.5 State Schema

```xeto
// ont.workflow::StateSchema
StateSchema: Dict<of:StateField>

StateField: Dict {
  type:        StateFieldType
  default:     Any?
  description: Str?
  reducer:     Reducer? "replace"               // How to update
}

StateFieldType: Enum {
  string
  number
  boolean
  array
  object
  messages                                      // Chat message array
}

Reducer: Enum {
  replace                                       // Overwrite value
  append                                        // Add to array
  merge                                         // Merge objects
}
```

## 4. Execution

### 4.1 Workflow Run

```xeto
// ont.workflow::WorkflowRun
WorkflowRun: OntEntity {
  workflowRun
  workflowRef:     Ref<of:WorkflowConfig>
  workflowVersion: Int?
  
  // Status
  status:        RunStatus
  currentNodeId: Str?
  
  // I/O
  input:  Dict
  output: Dict?
  
  // History
  steps:        List<of:WorkflowStep>
  checkpointId: Str?
  
  // Metadata
  error:       Str?
  startedAt:   DateTime
  completedAt: DateTime?
}

RunStatus: Enum {
  pending
  running
  waiting_human                                 // Paused at human node
  completed
  failed
  cancelled
}
```

### 4.2 Workflow Step

```xeto
WorkflowStep: Dict {
  nodeId:      Str
  nodeName:    Str?
  nodeType:    NodeType
  input:       Dict
  output:      Dict?
  startedAt:   DateTime
  completedAt: DateTime?
  error:       Str?
}
```

### 4.3 Human Input Request

When a workflow pauses at a human node:

```xeto
HumanInputRequest: Dict {
  runId:       Str
  nodeId:      Str
  prompt:      Str
  inputSchema: Dict?<of:InputFieldType>
  choices:     List?<of:Str>
  state:       Dict                             // Current state for context
  createdAt:   DateTime
  expiresAt:   DateTime?
}
```

## 5. Example Workflows

### 5.1 Object Creation Workflow

```xeto
@create-object-workflow: WorkflowConfig {
  dis: "Create Object with Verification"
  
  stateSchema: {
    userRequest: { type: "string" }
    extractedData: { type: "object" }
    userApproved: { type: "boolean" }
    createdObject: { type: "object" }
    messages: { type: "messages", reducer: "append" }
  }
  
  nodes: [
    {
      id: "extract"
      type: "agent"
      name: "Extract Data"
      config: {
        agentRef: @data-extractor-agent
        inputMapping: { request: "userRequest" }
        outputKey: "extractedData"
      }
    },
    {
      id: "verify"
      type: "human"
      name: "User Verification"
      config: {
        prompt: "Please verify the extracted data:\n{{ extractedData | json }}"
        inputSchema: { approved: "boolean", corrections: "string" }
        outputKey: "userApproved"
      }
    },
    {
      id: "route"
      type: "router"
      name: "Check Approval"
      config: {
        conditions: [
          { when: "state.userApproved === true", target: "create" },
          { when: "state.userApproved === false", target: "extract" }
        ],
        default: "create"
      }
    },
    {
      id: "create"
      type: "tool"
      name: "Create Object"
      config: {
        toolId: "createObject"
        inputMapping: { data: "extractedData" }
        outputKey: "createdObject"
      }
    }
  ]
  
  edges: [
    { from: "extract", to: "verify" },
    { from: "verify", to: "route" }
    // Router handles remaining edges via conditions
  ]
  
  entryPoint: "extract"
  finishPoints: ["create"]
}
```

### 5.2 Multi-Agent Review

```xeto
@code-review-workflow: WorkflowConfig {
  dis: "Code Review Panel"
  
  nodes: [
    {
      id: "code-review"
      type: "agent"
      config: { agentRef: @code-reviewer }
    },
    {
      id: "security-review"
      type: "agent"
      config: { agentRef: @security-expert }
    },
    {
      id: "synthesize"
      type: "agent"
      name: "Synthesize Feedback"
      config: {
        agentRef: @synthesizer
        inputMapping: {
          codeReview: "codeReviewResult",
          securityReview: "securityReviewResult"
        }
      }
    }
  ]
  
  // Parallel execution: both reviews run simultaneously
  edges: [
    { from: "START", to: "code-review" },
    { from: "START", to: "security-review" },
    { from: "code-review", to: "synthesize" },
    { from: "security-review", to: "synthesize" }
  ]
  
  entryPoint: "START"
  finishPoints: ["synthesize"]
}
```

## 6. API

### Workflow Management
```
GET    /api/v2/workflows                        # List workflows
GET    /api/v2/workflows/:id                    # Get workflow definition
POST   /api/v2/workflows                        # Create workflow
PUT    /api/v2/workflows/:id                    # Update workflow
DELETE /api/v2/workflows/:id                    # Delete workflow
```

### Execution
```
POST   /api/v2/workflows/:id/runs               # Start new run
GET    /api/v2/workflows/:id/runs               # List runs
GET    /api/v2/workflows/runs/:runId            # Get run status
POST   /api/v2/workflows/runs/:runId/resume     # Resume paused run
POST   /api/v2/workflows/runs/:runId/cancel     # Cancel run
POST   /api/v2/workflows/runs/:runId/submit     # Submit human input
```

### Checkpoints
```
GET    /api/v2/workflows/runs/:runId/checkpoints  # List checkpoints
POST   /api/v2/workflows/runs/:runId/restore      # Restore from checkpoint
```

## 7. UI Components

### WorkflowBuilder
Visual editor for creating/editing workflows (drag-drop nodes, connect edges).

### WorkflowRunner
Execute workflows with real-time status, human input prompts.

### WorkflowHistory
View past runs, replay steps, restore from checkpoints.

## 8. Integration Points

| System | Integration |
|--------|-------------|
| Agents | Agent nodes invoke registered agents |
| Tools | Tool nodes execute registered tools |
| Chat | Workflows triggered from chat commands |
| Objects | Workflows can create/modify objects |
| Workspaces | Workflows scoped to workspaces |

## 9. Acceptance Criteria

- [ ] WorkflowConfig Xeto spec defined
- [ ] All node types implemented (agent, tool, router, human, handoff, subgraph)
- [ ] Direct and conditional edges work
- [ ] State flows through nodes correctly
- [ ] Human nodes pause execution and await input
- [ ] Checkpoints enable resume after failure
- [ ] API supports full workflow lifecycle
- [ ] Parallel execution works (multiple edges from same node)
- [ ] Subgraph nodes execute nested workflows
- [ ] Error handling propagates correctly

