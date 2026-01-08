# M1: SkySpark Client

> Build the TypeScript client for SkySpark communication.

---

## Goal

Create a robust TypeScript client that handles authentication, Axon execution, and CRUD operations against SkySpark.

## Deliverables

### Files to Create

- [ ] `lib/skyspark/client.ts` - Main client class
- [ ] `lib/skyspark/auth.ts` - Authentication handling
- [ ] `lib/skyspark/types.ts` - Client types
- [ ] `lib/skyspark/errors.ts` - Error types
- [ ] `lib/skyspark/utils.ts` - Utilities (Haystack encoding)
- [ ] `lib/skyspark/index.ts` - Barrel exports

### Files to Modify

- [ ] `.env.example` - Add SkySpark config

## Implementation Details

### Step 1: Type Definitions

```typescript
// lib/skyspark/types.ts

export interface SkySparkConfig {
  host: string;
  project: string;
  username: string;
  password: string;
}

export interface AxonResult<T = unknown> {
  data: T;
  meta?: {
    rows?: number;
    cols?: string[];
  };
}

export interface HaystackRef {
  _kind: "ref";
  val: string;
  dis?: string;
}

export interface HaystackDateTime {
  _kind: "dateTime";
  val: string;
  tz?: string;
}
```

### Step 2: Authentication

```typescript
// lib/skyspark/auth.ts

export class SkySparkAuth {
  private authToken: string | null = null;
  
  async authenticate(config: SkySparkConfig): Promise<string> {
    // SCRAM authentication
    // Return auth token
  }
  
  getHeaders(): Record<string, string> {
    return {
      Authorization: `Bearer ${this.authToken}`
    };
  }
}
```

### Step 3: Client Implementation

```typescript
// lib/skyspark/client.ts

export class SkySparkClient {
  private config: SkySparkConfig;
  private auth: SkySparkAuth;
  
  constructor(config: SkySparkConfig) {
    this.config = config;
    this.auth = new SkySparkAuth();
  }
  
  // Execute raw Axon
  async eval<T = unknown>(expr: string): Promise<T> {
    await this.ensureAuth();
    const response = await fetch(`${this.config.host}/api/${this.config.project}/eval`, {
      method: "POST",
      headers: {
        ...this.auth.getHeaders(),
        "Content-Type": "text/plain"
      },
      body: expr
    });
    return this.parseResponse(response);
  }
  
  // CRUD helpers
  async create(spec: string, data: Record<string, unknown>): Promise<unknown> {
    const axon = `instantiate(${spec}).merge(${this.toAxonDict(data)}) |> commit`;
    return this.eval(axon);
  }
  
  async read(filter: string): Promise<unknown[]> {
    return this.eval(`readAll(${filter})`);
  }
  
  async readById(id: string): Promise<unknown> {
    return this.eval(`readById(@${id})`);
  }
  
  async update(id: string, changes: Record<string, unknown>): Promise<unknown> {
    const axon = `readById(@${id}).diff(${this.toAxonDict(changes)}, {update}) |> commit`;
    return this.eval(axon);
  }
  
  async delete(id: string): Promise<void> {
    await this.eval(`commit(diff(readById(@${id}), null, {remove}))`);
  }
  
  // Query helper
  async query(entityId: string, querySlot: string): Promise<unknown[]> {
    return this.eval(`readById(@${entityId}).queryAll(${querySlot})`);
  }
  
  // Companion lib helpers
  async companionAdd(xeto: string): Promise<void> {
    await this.eval(`companionParse("${this.escape(xeto)}").companionAdd`);
  }
  
  async companionRead(name: string): Promise<unknown> {
    return this.eval(`companionRead("${name}")`);
  }
  
  // Private helpers
  private toAxonDict(obj: Record<string, unknown>): string {
    // Convert JS object to Axon dict literal
  }
  
  private escape(str: string): string {
    return str.replace(/"/g, '\\"').replace(/\n/g, '\\n');
  }
}
```

### Step 4: Singleton Export

```typescript
// lib/skyspark/index.ts

import { SkySparkClient } from "./client";

let instance: SkySparkClient | null = null;

export function getSkySpark(): SkySparkClient {
  if (!instance) {
    instance = new SkySparkClient({
      host: process.env.SKYSPARK_HOST!,
      project: process.env.SKYSPARK_PROJECT!,
      username: process.env.SKYSPARK_USER!,
      password: process.env.SKYSPARK_PASSWORD!,
    });
  }
  return instance;
}

export { SkySparkClient };
export * from "./types";
```

## Acceptance Criteria

- [ ] AC-1: Client authenticates with SkySpark
- [ ] AC-2: `eval()` executes Axon and returns results
- [ ] AC-3: CRUD helpers work correctly
- [ ] AC-4: Haystack types parsed correctly
- [ ] AC-5: Errors thrown with useful messages
- [ ] AC-6: Re-authenticates on token expiry

## Test Cases

### Unit Tests

1. ✓ toAxonDict converts objects correctly
2. ✓ parseResponse handles all Haystack types
3. ✓ Error extraction works

### Integration Tests

1. ✓ Authenticate with SkySpark
2. ✓ Execute simple Axon
3. ✓ Create entity via CRUD
4. ✓ Read entities with filter
5. ✓ Update entity
6. ✓ Delete entity
7. ✓ Query relationships

## Test Page

`/test/m1` - Interactive client testing:
- Axon REPL
- CRUD operations
- Connection status

## Dependencies

- **Requires:** M0 (Xeto specs compiled)
- **Enables:** M2 (API Routes)

## Duration

Estimated: 1-2 sessions

---

## Notes

- Use existing skyspark-client as reference
- Handle SCRAM auth properly
- Test with actual SkySpark instance

