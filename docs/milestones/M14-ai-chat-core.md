# M14: AI Chat - Core

## Goal
Implement core AI chat functionality: sessions, messages, streaming responses, and basic agent support. This milestone establishes the foundation for all AI features.

## Deliverables
- [ ] `skyspark/src/xeto/ont.ai/conversation.xeto` - ChatSession, ChatMessage specs
- [ ] `skyspark/src/xeto/ont.ai/agent.xeto` - Agent spec
- [ ] `ui/lib/ai/sessions.ts` - Session service
- [ ] `ui/lib/ai/messages.ts` - Message service
- [ ] `ui/lib/ai/agents.ts` - Agent service
- [ ] `ui/lib/ai/providers/index.ts` - Provider registry
- [ ] `ui/lib/ai/providers/openai.ts` - OpenAI provider
- [ ] `ui/lib/ai/providers/anthropic.ts` - Anthropic provider
- [ ] `ui/app/api/v2/ai/sessions/route.ts` - Session API
- [ ] `ui/app/api/v2/ai/sessions/[id]/messages/route.ts` - Messages API
- [ ] `ui/app/api/v2/ai/chat/route.ts` - Streaming chat endpoint
- [ ] `ui/app/api/v2/ai/agents/route.ts` - Agents API
- [ ] `ui/features/chat/components/chat-view.tsx` - Main chat UI
- [ ] `ui/features/chat/components/message-list.tsx` - Message display
- [ ] `ui/features/chat/components/message-input.tsx` - Input area
- [ ] `ui/features/chat/hooks/use-chat.ts` - Chat hook
- [ ] `ui/app/(dev)/test/m14/page.tsx` - Test page

## Implementation Details

### Streaming Chat Endpoint

```typescript
// app/api/v2/ai/chat/route.ts
export async function POST(req: NextRequest) {
  const { sessionId, message } = await req.json();
  
  // Load session and messages from SkySpark
  const session = await skyspark.readById(sessionId);
  const messages = await skyspark.eval(`
    readAll(chatMessage and sessionRef==@${sessionId})
      .sortBy("createdAt")
  `);
  
  // Load agent config
  const agent = session.agentRef 
    ? await skyspark.readById(session.agentRef)
    : getDefaultAgent();
  
  // Get model from provider registry
  const model = providerRegistry.getModel(session.provider, session.model);
  
  // Stream response
  const result = await streamText({
    model,
    system: agent.systemPrompt,
    messages: formatMessages(messages, message),
    temperature: agent.temperature ?? 0.7,
    maxTokens: agent.maxTokens,
  });
  
  // Save user message
  await skyspark.commit(`
    diff(null, {
      chatMessage,
      sessionRef: @${sessionId},
      role: "user",
      content: "${escapeString(message)}",
      createdAt: now()
    })
  `);
  
  // Return stream
  return result.toDataStreamResponse({
    onFinish: async ({ text }) => {
      // Save assistant message
      await skyspark.commit(`
        diff(null, {
          chatMessage,
          sessionRef: @${sessionId},
          role: "assistant",
          content: "${escapeString(text)}",
          createdAt: now()
        })
      `);
    }
  });
}
```

### useChat Hook

```typescript
function useChat(sessionId: string) {
  const [messages, setMessages] = useState<Message[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  
  // Load initial messages
  useEffect(() => {
    loadMessages(sessionId).then(setMessages);
  }, [sessionId]);
  
  const sendMessage = async (content: string) => {
    // Optimistic update
    const userMessage = { role: "user", content, id: tempId() };
    setMessages(m => [...m, userMessage]);
    setIsLoading(true);
    
    try {
      const response = await fetch("/api/v2/ai/chat", {
        method: "POST",
        body: JSON.stringify({ sessionId, message: content }),
      });
      
      // Handle streaming response
      const reader = response.body?.getReader();
      let assistantContent = "";
      
      while (true) {
        const { done, value } = await reader.read();
        if (done) break;
        
        const chunk = new TextDecoder().decode(value);
        assistantContent += parseChunk(chunk);
        
        setMessages(m => {
          const updated = [...m];
          const lastIdx = updated.length - 1;
          if (updated[lastIdx]?.role === "assistant") {
            updated[lastIdx] = { ...updated[lastIdx], content: assistantContent };
          } else {
            updated.push({ role: "assistant", content: assistantContent, id: tempId() });
          }
          return updated;
        });
      }
    } finally {
      setIsLoading(false);
    }
  };
  
  return { messages, sendMessage, isLoading };
}
```

### ChatView Component

```tsx
function ChatView({ sessionId }: { sessionId: string }) {
  const { messages, sendMessage, isLoading } = useChat(sessionId);
  
  return (
    <div className="flex flex-col h-full">
      <MessageList messages={messages} isLoading={isLoading} />
      <MessageInput onSend={sendMessage} disabled={isLoading} />
    </div>
  );
}
```

## Acceptance Criteria
- [ ] ChatSession Xeto spec defined
- [ ] ChatMessage Xeto spec defined
- [ ] Agent Xeto spec defined
- [ ] Sessions persist to SkySpark
- [ ] Messages persist to SkySpark
- [ ] OpenAI provider works
- [ ] Anthropic provider works
- [ ] Streaming responses work
- [ ] Chat UI displays messages
- [ ] Chat UI shows typing indicator
- [ ] Message input sends messages
- [ ] Agent system prompt used
- [ ] Agent temperature/maxTokens respected
- [ ] Error handling for provider failures

## Test Cases
1. Create new session
2. Send message and receive response
3. Streaming displays incrementally
4. Switch between providers
5. Custom agent with system prompt
6. Session history loads correctly
7. Provider error handled gracefully

