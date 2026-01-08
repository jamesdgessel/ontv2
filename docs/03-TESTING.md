# V2 Testing Strategy

> Comprehensive testing approach for the Xeto-first rebuild.

---

## Testing Philosophy

1. **Test at every layer** - Xeto, API, Frontend
2. **Test pages for manual QA** - Visual verification
3. **Integration over unit** - Test real flows
4. **Incremental verification** - Test each milestone

## Testing Layers

```
┌─────────────────────────────────────────────────────────────┐
│                    MANUAL TEST PAGES                        │
│  /test/m0, /test/m1, ... - Visual verification              │
├─────────────────────────────────────────────────────────────┤
│                    E2E TESTS (Playwright)                   │
│  Full user flows - navigation, chat, generation             │
├─────────────────────────────────────────────────────────────┤
│                  INTEGRATION TESTS (Jest)                   │
│  API routes, data hooks, component integration              │
├─────────────────────────────────────────────────────────────┤
│                    UNIT TESTS (Jest/Vitest)                 │
│  Utilities, parsers, individual functions                   │
├─────────────────────────────────────────────────────────────┤
│                    XETO VALIDATION (Axon)                   │
│  Spec compilation, instantiation, queries                   │
└─────────────────────────────────────────────────────────────┘
```

## Layer 1: Xeto Validation

### Compilation Tests

```bash
# Test all libraries compile
bin/xeto compile src/xeto/ont.os
bin/xeto compile src/xeto/ont.app
bin/xeto compile src/xeto/ont.ai
```

### Axon Smoke Tests

```axon
// test-xeto.axon

// Test library loading
specLib("ont.os")
specLib("ont.app")
specLib("ont.ai")

// Test spec access
spec("ont.app::Workspace")
spec("ont.ai::Agent")

// Test instantiation
instantiate(Workspace).merge({dis: "Test"})
instantiate(Agent).merge({dis: "Test", systemPrompt: "You are helpful"})

// Test queries
testWs: instantiate(Workspace).merge({dis: "Test"}) |> commit
testDash: instantiate(Dashboard).merge({
  dis: "Test Dashboard",
  workspaceRef: testWs->id
}) |> commit
testWs.queryAll(@ont.app::Workspace.dashboards)

// Cleanup
commit(diff(testDash, null, {remove}))
commit(diff(testWs, null, {remove}))
```

### Run Xeto Tests

```bash
# Execute test script
bin/axon test-xeto.axon
```

## Layer 2: Unit Tests

### Test Structure

```
__tests__/
├── lib/
│   ├── skyspark/
│   │   ├── client.test.ts
│   │   └── utils.test.ts
│   └── api/
│       └── response.test.ts
├── scripts/
│   ├── xeto-parser.test.ts
│   └── xeto-to-ts.test.ts
└── components/
    └── blocks/
        └── primitives.test.tsx
```

### Example Unit Tests

```typescript
// __tests__/lib/skyspark/utils.test.ts

import { toAxonDict, parseHaystackRef } from "@/lib/skyspark/utils";

describe("toAxonDict", () => {
  it("converts simple object", () => {
    expect(toAxonDict({ name: "test" }))
      .toBe('{name: "test"}');
  });
  
  it("handles nested objects", () => {
    expect(toAxonDict({ config: { key: "value" } }))
      .toBe('{config: {key: "value"}}');
  });
  
  it("handles refs", () => {
    expect(toAxonDict({ ref: "@abc123" }))
      .toBe('{ref: @abc123}');
  });
});

describe("parseHaystackRef", () => {
  it("extracts ref value", () => {
    expect(parseHaystackRef({ _kind: "ref", val: "abc123" }))
      .toBe("abc123");
  });
});
```

```typescript
// __tests__/scripts/xeto-parser.test.ts

import { parseXetoFile, XetoSpec } from "@/scripts/xeto-parser";

describe("parseXetoFile", () => {
  it("parses simple spec", () => {
    const input = `MySpec: Dict { slot1: Str }`;
    const specs = parseXetoFile(input);
    
    expect(specs).toHaveLength(1);
    expect(specs[0].name).toBe("MySpec");
    expect(specs[0].base).toBe("Dict");
    expect(specs[0].slots).toHaveLength(1);
  });
  
  it("parses optional slots", () => {
    const input = `MySpec: Dict { slot1: Str? }`;
    const specs = parseXetoFile(input);
    
    expect(specs[0].slots[0].optional).toBe(true);
  });
  
  it("parses refs with type", () => {
    const input = `MySpec: Dict { ref: Ref<of:Other> }`;
    const specs = parseXetoFile(input);
    
    expect(specs[0].slots[0].type).toBe("Ref<of:Other>");
  });
});
```

## Layer 3: Integration Tests

### API Route Tests

```typescript
// __tests__/api/workspaces.test.ts

import { GET, POST, PATCH, DELETE } from "@/app/api/v2/workspaces/route";
import { NextRequest } from "next/server";

describe("/api/v2/workspaces", () => {
  let createdId: string;
  
  it("POST creates workspace", async () => {
    const req = new NextRequest("http://localhost:3000/api/v2/workspaces", {
      method: "POST",
      body: JSON.stringify({ dis: "Test Workspace" }),
    });
    
    const res = await POST(req);
    const { data } = await res.json();
    
    expect(res.status).toBe(201);
    expect(data.dis).toBe("Test Workspace");
    expect(data.workspace).toBe(true);
    
    createdId = data.id;
  });
  
  it("GET lists workspaces", async () => {
    const req = new NextRequest("http://localhost:3000/api/v2/workspaces");
    const res = await GET(req);
    const { data } = await res.json();
    
    expect(res.status).toBe(200);
    expect(Array.isArray(data)).toBe(true);
    expect(data.some(w => w.id === createdId)).toBe(true);
  });
  
  it("PATCH updates workspace", async () => {
    const req = new NextRequest(`http://localhost:3000/api/v2/workspaces/${createdId}`, {
      method: "PATCH",
      body: JSON.stringify({ dis: "Updated Name" }),
    });
    
    const res = await PATCH(req, { params: { id: createdId } });
    const { data } = await res.json();
    
    expect(res.status).toBe(200);
    expect(data.dis).toBe("Updated Name");
  });
  
  it("DELETE removes workspace", async () => {
    const req = new NextRequest(`http://localhost:3000/api/v2/workspaces/${createdId}`, {
      method: "DELETE",
    });
    
    const res = await DELETE(req, { params: { id: createdId } });
    expect(res.status).toBe(204);
  });
});
```

### Data Hook Tests

```typescript
// __tests__/lib/data/hooks.test.tsx

import { renderHook, waitFor } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { useWorkspaces, useCreateWorkspace } from "@/app/lib/data/hooks";

const wrapper = ({ children }) => {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });
  return <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>;
};

describe("useWorkspaces", () => {
  it("fetches workspaces", async () => {
    const { result } = renderHook(() => useWorkspaces(), { wrapper });
    
    await waitFor(() => expect(result.current.isSuccess).toBe(true));
    
    expect(Array.isArray(result.current.data)).toBe(true);
  });
});

describe("useCreateWorkspace", () => {
  it("creates and invalidates", async () => {
    const { result } = renderHook(() => useCreateWorkspace(), { wrapper });
    
    await result.current.mutateAsync({ dis: "Hook Test" });
    
    expect(result.current.isSuccess).toBe(true);
  });
});
```

## Layer 4: E2E Tests

### Playwright Configuration

```typescript
// playwright.config.ts

import { defineConfig } from "@playwright/test";

export default defineConfig({
  testDir: "./e2e",
  fullyParallel: true,
  webServer: {
    command: "npm run dev",
    url: "http://localhost:3000",
    reuseExistingServer: !process.env.CI,
  },
});
```

### E2E Test Examples

```typescript
// e2e/workspace.spec.ts

import { test, expect } from "@playwright/test";

test.describe("Workspace", () => {
  test("can create and navigate to workspace", async ({ page }) => {
    await page.goto("/");
    
    // Create workspace
    await page.click("text=Create Workspace");
    await page.fill('input[name="name"]', "E2E Test Workspace");
    await page.click("text=Create");
    
    // Verify navigation
    await expect(page).toHaveURL(/\/w\/[^/]+/);
    await expect(page.locator("h1")).toContainText("E2E Test Workspace");
  });
});
```

```typescript
// e2e/chat.spec.ts

import { test, expect } from "@playwright/test";

test.describe("Chat", () => {
  test("can send message and receive response", async ({ page }) => {
    await page.goto("/w/test-workspace");
    
    // Open chat
    await page.click("[data-testid=chat-toggle]");
    
    // Send message
    await page.fill("textarea", "Hello");
    await page.click("button[type=submit]");
    
    // Wait for response
    await expect(page.locator(".message-assistant")).toBeVisible({ timeout: 10000 });
  });
});
```

## Layer 5: Manual Test Pages

### Test Page Index

```
/test/
├── m0/    # Xeto Foundation
├── m1/    # SkySpark Client
├── m2/    # API Layer
├── m3/    # Type Generation
├── m4/    # Block System
├── m5/    # Data Layer
├── m6/    # AI Chat
├── m7/    # Shell
├── m8/    # Navigation
├── m9/    # Generative UI
└── page.tsx  # Index of all tests
```

### Test Page Template

```typescript
// app/test/m[N]/page.tsx

export default function MNTestPage() {
  return (
    <div className="p-8 space-y-8">
      <h1 className="text-2xl font-bold">M[N]: [Name]</h1>
      <p className="text-muted-foreground">
        [Brief description of what this milestone tests]
      </p>
      
      <section className="space-y-4">
        <h2 className="text-xl font-semibold">Test 1: [Name]</h2>
        <div className="border rounded p-4">
          {/* Test component */}
        </div>
      </section>
      
      <section className="space-y-4">
        <h2 className="text-xl font-semibold">Test 2: [Name]</h2>
        <div className="border rounded p-4">
          {/* Test component */}
        </div>
      </section>
    </div>
  );
}
```

### Example: M2 Test Page

```typescript
// app/test/m2/page.tsx

"use client";

import { useState } from "react";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";

export default function M2TestPage() {
  const [result, setResult] = useState<any>(null);
  const [error, setError] = useState<string | null>(null);
  
  async function testListWorkspaces() {
    try {
      const res = await fetch("/api/v2/workspaces");
      const data = await res.json();
      setResult(data);
      setError(null);
    } catch (e) {
      setError(e.message);
    }
  }
  
  async function testCreateWorkspace() {
    try {
      const res = await fetch("/api/v2/workspaces", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ dis: "Test Workspace " + Date.now() }),
      });
      const data = await res.json();
      setResult(data);
      setError(null);
    } catch (e) {
      setError(e.message);
    }
  }
  
  return (
    <div className="p-8 space-y-8">
      <h1 className="text-2xl font-bold">M2: API Layer</h1>
      
      <section className="space-y-4">
        <h2 className="text-xl font-semibold">Workspaces API</h2>
        <div className="flex gap-2">
          <Button onClick={testListWorkspaces}>List Workspaces</Button>
          <Button onClick={testCreateWorkspace}>Create Workspace</Button>
        </div>
      </section>
      
      {error && (
        <div className="p-4 bg-destructive/10 text-destructive rounded">
          Error: {error}
        </div>
      )}
      
      {result && (
        <pre className="p-4 bg-muted rounded overflow-auto">
          {JSON.stringify(result, null, 2)}
        </pre>
      )}
    </div>
  );
}
```

## Running Tests

### Commands

```bash
# Unit and integration tests
npm test

# Watch mode
npm test -- --watch

# Coverage
npm test -- --coverage

# E2E tests
npx playwright test

# E2E with UI
npx playwright test --ui

# Specific test file
npm test -- __tests__/api/workspaces.test.ts
```

### CI Configuration

```yaml
# .github/workflows/test.yml

name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      skyspark:
        image: skyspark:latest
        ports:
          - 8080:8080
    
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      
      - run: npm ci
      
      - name: Run unit tests
        run: npm test
      
      - name: Run E2E tests
        run: npx playwright test
```

## Test Checklist

### Per Milestone

- [ ] Xeto specs compile
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Test page works
- [ ] No regressions

### Before Release

- [ ] All milestones tested
- [ ] E2E tests pass
- [ ] Performance acceptable
- [ ] Error handling works
- [ ] Documentation current

---

## Quick Reference

### Test Commands

```bash
npm test                    # All tests
npm test -- --watch         # Watch mode
npm test -- --coverage      # Coverage report
npx playwright test         # E2E tests
npx playwright test --ui    # E2E with UI
```

### Test File Naming

```
*.test.ts      # Unit/Integration tests
*.spec.ts      # E2E tests
page.tsx       # Manual test pages (in /test/)
```

### Assertions

```typescript
// Jest
expect(value).toBe(expected)
expect(array).toContain(item)
expect(fn).toThrow()

// Playwright
await expect(locator).toBeVisible()
await expect(page).toHaveURL(/pattern/)
await expect(locator).toContainText("text")
```

