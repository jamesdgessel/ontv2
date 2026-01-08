# M15: AI Chat - Advanced Features

## Goal
Implement advanced chat features: @mentions, /commands, inline rules, comments, reactions, multi-agent collaboration, and project/topic organization.

## Deliverables
- [ ] `skyspark/src/xeto/ont.ai/mention.xeto` - Mention spec
- [ ] `skyspark/src/xeto/ont.ai/command.xeto` - Command spec
- [ ] `skyspark/src/xeto/ont.ai/rule.xeto` - Rule spec
- [ ] `skyspark/src/xeto/ont.ai/comment.xeto` - Comment spec
- [ ] `skyspark/src/xeto/ont.ai/reaction.xeto` - Reaction spec
- [ ] `skyspark/src/xeto/ont.ai/project.xeto` - Project, Topic specs
- [ ] `skyspark/src/xeto/ont.ai/participant.xeto` - SessionParticipant spec
- [ ] `ui/lib/ai/mentions.ts` - Mention parsing/service
- [ ] `ui/lib/ai/commands.ts` - Command registry/execution
- [ ] `ui/lib/ai/rules.ts` - Rule resolution
- [ ] `ui/lib/ai/comments.ts` - Comment service
- [ ] `ui/lib/ai/reactions.ts` - Reaction service
- [ ] `ui/lib/ai/projects.ts` - Project/topic service
- [ ] `ui/lib/ai/participants.ts` - Multi-agent service
- [ ] `ui/features/chat/components/mention-popover.tsx` - @mention autocomplete
- [ ] `ui/features/chat/components/command-palette.tsx` - /command autocomplete
- [ ] `ui/features/chat/components/comment-thread.tsx` - Message comments
- [ ] `ui/features/chat/components/reaction-picker.tsx` - Emoji reactions
- [ ] `ui/features/chat/components/project-list.tsx` - Project sidebar
- [ ] `ui/features/chat/components/participant-list.tsx` - Multi-agent panel
- [ ] `ui/app/api/v2/ai/mentions/route.ts` - Mentions API
- [ ] `ui/app/api/v2/ai/commands/route.ts` - Commands API
- [ ] `ui/app/api/v2/ai/rules/route.ts` - Rules API
- [ ] `ui/app/api/v2/ai/comments/route.ts` - Comments API
- [ ] `ui/app/api/v2/ai/reactions/route.ts` - Reactions API
- [ ] `ui/app/api/v2/ai/projects/route.ts` - Projects API
- [ ] `ui/app/(dev)/test/m15/page.tsx` - Test page

## Implementation Details

### Mention Parsing

```typescript
function parseMentions(content: string): ParsedMention[] {
  const patterns = {
    user: /@(\w+)/g,
    agent: /@Agent:(\w+)/g,
    workspace: /@Workspace:(\w+)/g,
    project: /@Project:(\w+)/g,
    dashboard: /@Dashboard:(\w+)/g,
    file: /@file:([^\s]+)/g,
    url: /@url:([^\s]+)/g,
  };
  
  const mentions: ParsedMention[] = [];
  
  for (const [type, pattern] of Object.entries(patterns)) {
    let match;
    while ((match = pattern.exec(content)) !== null) {
      mentions.push({
        type,
        target: match[1],
        start: match.index,
        end: match.index + match[0].length,
      });
    }
  }
  
  return mentions;
}
```

### Command Execution

```typescript
const commands: Record<string, CommandHandler> = {
  model: async ({ args, session }) => {
    const modelId = args[0];
    await updateSession(session.id, { model: modelId });
    return { type: "success", message: `Switched to ${modelId}` };
  },
  
  clear: async ({ session }) => {
    await clearMessages(session.id);
    return { type: "success", message: "Cleared session" };
  },
  
  agent: async ({ args, session }) => {
    const agentName = args[0];
    const agent = await findAgentByName(agentName);
    await updateSession(session.id, { agentRef: agent.id });
    return { type: "success", message: `Switched to ${agentName}` };
  },
  
  // ... more commands
};
```

### Rule Resolution

```typescript
async function resolveRules(context: RuleContext): Promise<ResolvedRule[]> {
  // 1. Global always rules
  const global = await getGlobalRules();
  
  // 2. Workspace rules
  const workspace = context.workspaceId
    ? await getWorkspaceRules(context.workspaceId)
    : [];
  
  // 3. Project rules
  const project = context.projectId
    ? await getProjectRules(context.projectId)
    : [];
  
  // 4. Session rules
  const session = context.sessionId
    ? await getSessionRules(context.sessionId)
    : [];
  
  // 5. Merge by priority
  return mergeRules([...global, ...workspace, ...project, ...session]);
}
```

### Multi-Agent Session

```typescript
async function addAgentToSession(sessionId: string, agentId: string) {
  // Add participant record
  await skyspark.commit(`
    diff(null, {
      sessionParticipant,
      sessionRef: @${sessionId},
      participantType: "agent",
      participantId: "${agentId}",
      role: "mentioned",
      joinedAt: now()
    })
  `);
  
  // Update session mode if needed
  const session = await skyspark.readById(sessionId);
  if (session.participantMode === "single") {
    await updateSession(sessionId, { participantMode: "group" });
  }
}
```

## Acceptance Criteria

### Mentions
- [ ] @user mentions parse correctly
- [ ] @Agent:name brings agent into conversation
- [ ] @file:path includes file content in context
- [ ] @url:href fetches and includes URL content
- [ ] Mention autocomplete works in input

### Commands
- [ ] /model switches model
- [ ] /agent switches agent
- [ ] /clear clears session
- [ ] /rules shows active rules
- [ ] /help lists commands
- [ ] Command autocomplete works

### Rules
- [ ] Rules layer by scope priority
- [ ] Inline rules [rule: ...] parsed
- [ ] Conditional rules trigger correctly
- [ ] Rules included in system prompt

### Comments & Reactions
- [ ] Add comment to message
- [ ] Thread replies work
- [ ] Resolve/unresolve comments
- [ ] Add emoji reaction
- [ ] Remove reaction
- [ ] Reaction counts display

### Multi-Agent
- [ ] Add agent to session
- [ ] @mention activates agent
- [ ] Panel mode all agents respond
- [ ] Group mode targeted responses
- [ ] Participant list displays

### Organization
- [ ] Create project
- [ ] Create topic within project
- [ ] Sessions organized by project/topic
- [ ] Agent inheritance resolves

## Test Cases
1. @mention user notification
2. @Agent:CodeHelper joins conversation
3. /model gpt-4o switches model
4. Inline rule [rule: be concise]
5. Comment thread on message
6. Reaction add/remove
7. Panel mode multi-agent
8. Project/topic organization

