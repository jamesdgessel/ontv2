# M5: Data Layer

> Connect frontend to SkySpark via React Query.

---

## Goal

Build the data fetching layer using React Query, replacing SQLite/Drizzle with SkySpark API calls.

## Deliverables

### Files to Create

- [ ] `app/lib/data/client.ts` - API client wrapper
- [ ] `app/lib/data/hooks/useWorkspaces.ts` - Workspace hooks
- [ ] `app/lib/data/hooks/useAgents.ts` - Agent hooks
- [ ] `app/lib/data/hooks/useConversations.ts` - Conversation hooks
- [ ] `app/lib/data/hooks/index.ts` - Barrel export
- [ ] `app/lib/data/index.ts` - Main exports

### Files to Modify

- [ ] `app/providers.tsx` - Add QueryClientProvider

## Implementation Details

### Step 1: API Client

```typescript
// app/lib/data/client.ts

import type { Workspace, Agent, Conversation, Message } from "@/generated/types";

const BASE_URL = "/api/v2";

async function fetchJson<T>(url: string, options?: RequestInit): Promise<T> {
  const response = await fetch(`${BASE_URL}${url}`, {
    headers: {
      "Content-Type": "application/json",
      ...options?.headers,
    },
    ...options,
  });
  
  if (!response.ok) {
    const error = await response.json();
    throw new Error(error.error?.message || "Request failed");
  }
  
  const { data } = await response.json();
  return data;
}

export const api = {
  // Workspaces
  workspaces: {
    list: () => fetchJson<Workspace[]>("/workspaces"),
    get: (id: string) => fetchJson<Workspace>(`/workspaces/${id}`),
    create: (data: Partial<Workspace>) => 
      fetchJson<Workspace>("/workspaces", { method: "POST", body: JSON.stringify(data) }),
    update: (id: string, data: Partial<Workspace>) =>
      fetchJson<Workspace>(`/workspaces/${id}`, { method: "PATCH", body: JSON.stringify(data) }),
    delete: (id: string) =>
      fetch(`${BASE_URL}/workspaces/${id}`, { method: "DELETE" }),
    dashboards: (id: string) =>
      fetchJson<Dashboard[]>(`/workspaces/${id}/dashboards`),
  },
  
  // Agents
  agents: {
    list: () => fetchJson<Agent[]>("/agents"),
    get: (id: string) => fetchJson<Agent>(`/agents/${id}`),
    create: (data: Partial<Agent>) =>
      fetchJson<Agent>("/agents", { method: "POST", body: JSON.stringify(data) }),
    update: (id: string, data: Partial<Agent>) =>
      fetchJson<Agent>(`/agents/${id}`, { method: "PATCH", body: JSON.stringify(data) }),
    delete: (id: string) =>
      fetch(`${BASE_URL}/agents/${id}`, { method: "DELETE" }),
  },
  
  // Conversations
  conversations: {
    list: (workspaceId?: string) => {
      const params = workspaceId ? `?workspaceId=${workspaceId}` : "";
      return fetchJson<Conversation[]>(`/conversations${params}`);
    },
    get: (id: string) => fetchJson<Conversation>(`/conversations/${id}`),
    create: (data: Partial<Conversation>) =>
      fetchJson<Conversation>("/conversations", { method: "POST", body: JSON.stringify(data) }),
    messages: (id: string) =>
      fetchJson<Message[]>(`/conversations/${id}/messages`),
    addMessage: (id: string, data: { role: string; content: string }) =>
      fetchJson<Message>(`/conversations/${id}/messages`, { method: "POST", body: JSON.stringify(data) }),
  },
};
```

### Step 2: Query Provider

```typescript
// app/providers.tsx

"use client";

import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { useState } from "react";

export function Providers({ children }: { children: React.ReactNode }) {
  const [queryClient] = useState(() => new QueryClient({
    defaultOptions: {
      queries: {
        staleTime: 60 * 1000, // 1 minute
        refetchOnWindowFocus: false,
      },
    },
  }));
  
  return (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
}
```

### Step 3: Workspace Hooks

```typescript
// app/lib/data/hooks/useWorkspaces.ts

import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";
import { api } from "../client";
import type { Workspace } from "@/generated/types";

export function useWorkspaces() {
  return useQuery({
    queryKey: ["workspaces"],
    queryFn: api.workspaces.list,
  });
}

export function useWorkspace(id: string) {
  return useQuery({
    queryKey: ["workspace", id],
    queryFn: () => api.workspaces.get(id),
    enabled: !!id,
  });
}

export function useCreateWorkspace() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: api.workspaces.create,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["workspaces"] });
    },
  });
}

export function useUpdateWorkspace() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: ({ id, data }: { id: string; data: Partial<Workspace> }) =>
      api.workspaces.update(id, data),
    onSuccess: (_, { id }) => {
      queryClient.invalidateQueries({ queryKey: ["workspaces"] });
      queryClient.invalidateQueries({ queryKey: ["workspace", id] });
    },
  });
}

export function useDeleteWorkspace() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: api.workspaces.delete,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["workspaces"] });
    },
  });
}

export function useWorkspaceDashboards(workspaceId: string) {
  return useQuery({
    queryKey: ["workspace", workspaceId, "dashboards"],
    queryFn: () => api.workspaces.dashboards(workspaceId),
    enabled: !!workspaceId,
  });
}
```

### Step 4: Conversation Hooks

```typescript
// app/lib/data/hooks/useConversations.ts

import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";
import { api } from "../client";

export function useConversations(workspaceId?: string) {
  return useQuery({
    queryKey: ["conversations", workspaceId],
    queryFn: () => api.conversations.list(workspaceId),
  });
}

export function useConversation(id: string) {
  return useQuery({
    queryKey: ["conversation", id],
    queryFn: () => api.conversations.get(id),
    enabled: !!id,
  });
}

export function useConversationMessages(conversationId: string) {
  return useQuery({
    queryKey: ["conversation", conversationId, "messages"],
    queryFn: () => api.conversations.messages(conversationId),
    enabled: !!conversationId,
  });
}

export function useCreateConversation() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: api.conversations.create,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["conversations"] });
    },
  });
}

export function useAddMessage() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: ({ conversationId, data }: { conversationId: string; data: { role: string; content: string } }) =>
      api.conversations.addMessage(conversationId, data),
    onSuccess: (_, { conversationId }) => {
      queryClient.invalidateQueries({ queryKey: ["conversation", conversationId, "messages"] });
    },
  });
}
```

### Step 5: Usage in Components

```typescript
// Example usage in a component

import { useWorkspaces, useCreateWorkspace } from "@/app/lib/data/hooks";

function WorkspaceList() {
  const { data: workspaces, isLoading, error } = useWorkspaces();
  const createWorkspace = useCreateWorkspace();
  
  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  
  return (
    <div>
      {workspaces?.map(workspace => (
        <div key={workspace.id}>{workspace.dis}</div>
      ))}
      <button onClick={() => createWorkspace.mutate({ dis: "New Workspace" })}>
        Create
      </button>
    </div>
  );
}
```

## Acceptance Criteria

- [ ] AC-1: QueryClientProvider wraps app
- [ ] AC-2: useWorkspaces fetches from API
- [ ] AC-3: Mutations invalidate queries
- [ ] AC-4: Loading/error states handled
- [ ] AC-5: Types are correct throughout
- [ ] AC-6: Caching works correctly

## Test Cases

### Unit Tests

1. ✓ API client methods work
2. ✓ Error handling extracts messages

### Integration Tests

1. ✓ List workspaces
2. ✓ Create workspace updates list
3. ✓ Delete workspace removes from list
4. ✓ Conversation messages load
5. ✓ Add message updates list

## Test Page

`/test/m5` - Data layer testing:
- Workspace CRUD
- Conversation CRUD
- Loading/error states

## Dependencies

- **Requires:** M2 (API Layer)
- **Enables:** M6 (AI Chat), M7 (Shell)

## Duration

Estimated: 1 session

---

## Notes

- React Query handles caching
- Optimistic updates optional for now
- Consider prefetching for navigation

