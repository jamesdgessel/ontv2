# M16: Workflow System

## Goal
Implement the LangGraph-based Workflow System for orchestrating complex multi-step AI workflows with agent nodes, tool nodes, conditional routing, and human-in-the-loop checkpoints.

## Deliverables
- [ ] `skyspark/src/xeto/ont.workflow/workflow.xeto` - WorkflowConfig, nodes, edges
- [ ] `skyspark/src/xeto/ont.workflow/run.xeto` - WorkflowRun, steps, checkpoints
- [ ] `ui/lib/workflows/types.ts` - TypeScript types
- [ ] `ui/lib/workflows/builder.ts` - Workflow definition builder
- [ ] `ui/lib/workflows/runtime.ts` - Workflow execution engine
- [ ] `ui/lib/workflows/nodes/agent.ts` - Agent node executor
- [ ] `ui/lib/workflows/nodes/tool.ts` - Tool node executor
- [ ] `ui/lib/workflows/nodes/router.ts` - Router node executor
- [ ] `ui/lib/workflows/nodes/human.ts` - Human input node
- [ ] `ui/lib/workflows/nodes/handoff.ts` - Handoff node
- [ ] `ui/lib/workflows/nodes/subgraph.ts` - Subgraph executor
- [ ] `ui/app/api/v2/workflows/route.ts` - Workflow CRUD
- [ ] `ui/app/api/v2/workflows/[id]/runs/route.ts` - Start/list runs
- [ ] `ui/app/api/v2/workflows/runs/[runId]/route.ts` - Run status
- [ ] `ui/app/api/v2/workflows/runs/[runId]/submit/route.ts` - Human input
- [ ] `ui/features/workflows/components/workflow-builder.tsx` - Visual editor
- [ ] `ui/features/workflows/components/workflow-runner.tsx` - Execution UI
- [ ] `ui/app/(dev)/test/m16/page.tsx` - Test page

## Implementation Details

### Workflow Runtime

```typescript
class WorkflowRuntime {
  async execute(workflowId: string, input: Record<string, unknown>): Promise<WorkflowRun> {
    const workflow = await loadWorkflow(workflowId);
    const run = await createRun(workflowId, input);
    
    let currentNodeId = workflow.entryPoint;
    let state = { ...workflow.initialState, ...input };
    
    while (!workflow.finishPoints.includes(currentNodeId)) {
      const node = workflow.nodes.find(n => n.id === currentNodeId);
      
      // Execute node
      const result = await this.executeNode(node, state, run.id);
      
      // Update state with result
      state = this.applyReducers(state, result, workflow.stateSchema);
      
      // Record step
      await recordStep(run.id, node, result);
      
      // Create checkpoint
      await createCheckpoint(run.id, currentNodeId, state);
      
      // Determine next node
      currentNodeId = this.getNextNode(node, state, workflow.edges);
      
      // Check for human input pause
      if (node.type === "human" && !result.humanInput) {
        await updateRun(run.id, { status: "waiting_human", currentNodeId });
        return await loadRun(run.id);
      }
    }
    
    await updateRun(run.id, { status: "completed", output: state });
    return await loadRun(run.id);
  }
  
  async executeNode(node: WorkflowNode, state: State, runId: string): Promise<NodeResult> {
    const executor = this.nodeExecutors[node.type];
    return await executor.execute(node, state, runId);
  }
  
  getNextNode(node: WorkflowNode, state: State, edges: WorkflowEdge[]): string {
    // Check conditional edges first
    for (const edge of edges.filter(e => e.from === node.id)) {
      if (isConditionalEdge(edge)) {
        for (const condition of edge.conditions) {
          if (evaluateCondition(condition.when, state)) {
            return condition.target;
          }
        }
        if (edge.default) return edge.default;
      } else {
        return edge.to;
      }
    }
    throw new Error(`No outgoing edge from node ${node.id}`);
  }
}
```

### Agent Node Executor

```typescript
const agentNodeExecutor: NodeExecutor = {
  type: "agent",
  
  async execute(node: AgentNode, state: State, runId: string): Promise<NodeResult> {
    const config = node.config as AgentNodeConfig;
    const agent = await loadAgent(config.agentRef);
    
    // Build input from mapping
    const input = mapInput(config.inputMapping, state);
    
    // Execute agent
    const result = await streamText({
      model: getModel(agent.providerRef, agent.modelRef),
      system: config.systemPromptOverride ?? agent.systemPrompt,
      messages: input.messages ?? [],
      tools: config.tools ? await loadTools(config.tools) : undefined,
    });
    
    return {
      [config.outputKey ?? "lastResponse"]: result.text,
    };
  }
};
```

### Human Input Handler

```typescript
async function submitHumanInput(runId: string, input: Record<string, unknown>) {
  const run = await loadRun(runId);
  if (run.status !== "waiting_human") {
    throw new Error("Run is not waiting for human input");
  }
  
  // Get current state from checkpoint
  const checkpoint = await loadCheckpoint(run.checkpointId);
  const state = { ...checkpoint.state, humanInput: input };
  
  // Resume execution
  const runtime = new WorkflowRuntime();
  await runtime.resume(run.id, state);
}
```

## Acceptance Criteria

### Core Runtime
- [ ] WorkflowConfig Xeto spec defined
- [ ] Workflow loads from SkySpark
- [ ] State flows through nodes
- [ ] Direct edges work
- [ ] Conditional edges work

### Node Types
- [ ] Agent node invokes agent
- [ ] Tool node executes tool
- [ ] Router node branches correctly
- [ ] Human node pauses execution
- [ ] Handoff node transfers context
- [ ] Subgraph node executes nested workflow

### Execution
- [ ] Runs persist to SkySpark
- [ ] Steps recorded with timing
- [ ] Checkpoints enable resume
- [ ] Human input submission works
- [ ] Error handling propagates

### API
- [ ] CRUD for workflows
- [ ] Start new run
- [ ] Get run status
- [ ] Submit human input
- [ ] Cancel run

## Test Cases
1. Simple sequential workflow (A → B → C)
2. Conditional branching (if X then A else B)
3. Parallel execution (A + B → C)
4. Human input checkpoint
5. Agent node with tool calling
6. Subgraph execution
7. Error handling and recovery

