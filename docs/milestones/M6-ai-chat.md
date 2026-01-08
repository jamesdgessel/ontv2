# M6: AI Chat Integration

> Connect streaming chat to SkySpark-persisted conversations.

---

## Goal

Build the AI chat interface with streaming responses, tool calling, and persistence to SkySpark.

## Deliverables

### Files to Create

- [ ] `app/api/v2/ai/chat/route.ts` - Streaming chat endpoint
- [ ] `app/components/chat/chat-panel.tsx` - Main chat panel
- [ ] `app/components/chat/message-list.tsx` - Message display
- [ ] `app/components/chat/message-input.tsx` - Input component
- [ ] `app/components/chat/tool-call.tsx` - Tool call display
- [ ] `app/lib/ai/tools.ts` - Tool definitions
- [ ] `app/lib/ai/context.ts` - Context building

### Files to Modify

- [ ] `app/providers.tsx` - Add chat context if needed

## Implementation Details

### Step 1: Streaming Chat Route

```typescript
// app/api/v2/ai/chat/route.ts

import { streamText } from "ai";
import { anthropic } from "@ai-sdk/anthropic";
import { getSkySpark } from "@/lib/skyspark";
import { tools } from "@/app/lib/ai/tools";

export async function POST(req: NextRequest) {
  const { conversationId, message } = await req.json();
  
  // Load conversation from SkySpark
  const conversation = await getSkySpark().readById(conversationId);
  const messages = await getSkySpark().eval(`
    readAll(message and conversationRef==@${conversationId})
      .sort((a,b) => a->createdAt <=> b->createdAt)
  `);
  
  // Load agent
  const agent = await getSkySpark().readById(conversation.agentRef);
  
  // Save user message
  await getSkySpark().eval(`
    instantiate(Message).merge({
      conversationRef: @${conversationId},
      role: "user",
      content: "${message.replace(/"/g, '\\"')}",
      createdAt: now()
    }) |> commit
  `);
  
  // Build messages for AI
  const aiMessages = [
    ...messages.map(m => ({
      role: m.role,
      content: m.content,
    })),
    { role: "user", content: message },
  ];
  
  // Stream response
  const result = await streamText({
    model: anthropic(conversation.model || "claude-sonnet-4-20250514"),
    system: agent.systemPrompt,
    messages: aiMessages,
    tools,
    onFinish: async ({ text, toolCalls }) => {
      // Save assistant message
      await getSkySpark().eval(`
        instantiate(Message).merge({
          conversationRef: @${conversationId},
          role: "assistant",
          content: "${text.replace(/"/g, '\\"')}",
          createdAt: now()
        }) |> commit
      `);
      
      // Update conversation title if first message
      if (messages.length === 0) {
        const title = text.slice(0, 50) + (text.length > 50 ? "..." : "");
        await getSkySpark().update(conversationId, { dis: title });
      }
    },
  });
  
  return result.toDataStreamResponse();
}
```

### Step 2: Tool Definitions

```typescript
// app/lib/ai/tools.ts

import { tool } from "ai";
import { z } from "zod";
import { getSkySpark } from "@/lib/skyspark";

export const tools = {
  generate_ui: tool({
    description: "Generate JSON block configurations for UI",
    parameters: z.object({
      description: z.string().describe("Description of UI to generate"),
    }),
    execute: async ({ description }) => {
      // Use another LLM call to generate blocks
      // This is where generative UI logic goes
      return { blocks: [] };
    },
  }),
  
  read_data: tool({
    description: "Query data from SkySpark using Axon",
    parameters: z.object({
      query: z.string().describe("Axon query expression"),
    }),
    execute: async ({ query }) => {
      try {
        const result = await getSkySpark().eval(query);
        return { success: true, data: result };
      } catch (error) {
        return { success: false, error: error.message };
      }
    },
  }),
  
  execute_axon: tool({
    description: "Execute an Axon expression",
    parameters: z.object({
      expression: z.string().describe("Axon expression to execute"),
    }),
    execute: async ({ expression }) => {
      try {
        const result = await getSkySpark().eval(expression);
        return { success: true, result };
      } catch (error) {
        return { success: false, error: error.message };
      }
    },
  }),
};
```

### Step 3: Chat Panel Component

```typescript
// app/components/chat/chat-panel.tsx

"use client";

import { useState } from "react";
import { useChat } from "ai/react";
import { MessageList } from "./message-list";
import { MessageInput } from "./message-input";
import { useConversation, useConversationMessages } from "@/app/lib/data/hooks";

interface ChatPanelProps {
  conversationId: string;
}

export function ChatPanel({ conversationId }: ChatPanelProps) {
  const { data: conversation } = useConversation(conversationId);
  const { data: initialMessages } = useConversationMessages(conversationId);
  
  const { messages, input, handleInputChange, handleSubmit, isLoading } = useChat({
    api: "/api/v2/ai/chat",
    body: { conversationId },
    initialMessages: initialMessages?.map(m => ({
      id: m.id,
      role: m.role,
      content: m.content,
    })),
  });
  
  return (
    <div className="flex flex-col h-full">
      <div className="border-b p-4">
        <h2 className="font-semibold">{conversation?.dis || "New Conversation"}</h2>
      </div>
      
      <MessageList messages={messages} isLoading={isLoading} />
      
      <MessageInput
        value={input}
        onChange={handleInputChange}
        onSubmit={handleSubmit}
        isLoading={isLoading}
      />
    </div>
  );
}
```

### Step 4: Message Components

```typescript
// app/components/chat/message-list.tsx

import { type Message } from "ai";
import { cn } from "@/lib/utils";
import { ToolCall } from "./tool-call";

interface MessageListProps {
  messages: Message[];
  isLoading: boolean;
}

export function MessageList({ messages, isLoading }: MessageListProps) {
  return (
    <div className="flex-1 overflow-y-auto p-4 space-y-4">
      {messages.map((message) => (
        <div
          key={message.id}
          className={cn(
            "flex",
            message.role === "user" ? "justify-end" : "justify-start"
          )}
        >
          <div
            className={cn(
              "max-w-[80%] rounded-lg px-4 py-2",
              message.role === "user"
                ? "bg-primary text-primary-foreground"
                : "bg-muted"
            )}
          >
            <p className="whitespace-pre-wrap">{message.content}</p>
            
            {message.toolInvocations?.map((tool) => (
              <ToolCall key={tool.toolCallId} invocation={tool} />
            ))}
          </div>
        </div>
      ))}
      
      {isLoading && (
        <div className="flex justify-start">
          <div className="bg-muted rounded-lg px-4 py-2">
            <div className="animate-pulse">Thinking...</div>
          </div>
        </div>
      )}
    </div>
  );
}
```

```typescript
// app/components/chat/message-input.tsx

import { FormEvent } from "react";
import { Button } from "@/components/ui/button";
import { Textarea } from "@/components/ui/textarea";
import { Send } from "lucide-react";

interface MessageInputProps {
  value: string;
  onChange: (e: React.ChangeEvent<HTMLTextAreaElement>) => void;
  onSubmit: (e: FormEvent) => void;
  isLoading: boolean;
}

export function MessageInput({ value, onChange, onSubmit, isLoading }: MessageInputProps) {
  const handleKeyDown = (e: React.KeyboardEvent) => {
    if (e.key === "Enter" && !e.shiftKey) {
      e.preventDefault();
      onSubmit(e as unknown as FormEvent);
    }
  };
  
  return (
    <form onSubmit={onSubmit} className="border-t p-4">
      <div className="flex gap-2">
        <Textarea
          value={value}
          onChange={onChange}
          onKeyDown={handleKeyDown}
          placeholder="Type a message..."
          className="min-h-[60px] resize-none"
          disabled={isLoading}
        />
        <Button type="submit" disabled={isLoading || !value.trim()}>
          <Send className="h-4 w-4" />
        </Button>
      </div>
    </form>
  );
}
```

## Acceptance Criteria

- [ ] AC-1: Chat streams responses in real-time
- [ ] AC-2: Messages persist to SkySpark
- [ ] AC-3: Conversation history loads on open
- [ ] AC-4: Tool calls execute and display
- [ ] AC-5: Conversation title auto-generates
- [ ] AC-6: Multiple providers work (Anthropic, OpenAI)

## Test Cases

### Integration Tests

1. ✓ Send message, receive streaming response
2. ✓ Messages saved to SkySpark
3. ✓ Tool call executes
4. ✓ Conversation title updates

### E2E Tests

1. ✓ Full chat flow
2. ✓ Navigate away and back, history loads
3. ✓ Generate UI via chat

## Test Page

`/test/m6` - Chat testing:
- Streaming chat
- Tool calling
- History persistence

## Dependencies

- **Requires:** M2 (API), M5 (Data Layer), ont.ai specs
- **Enables:** M8 (Generative UI)

## Duration

Estimated: 2 sessions

---

## Notes

- Use Vercel AI SDK useChat
- Handle tool calls properly
- Consider token tracking

