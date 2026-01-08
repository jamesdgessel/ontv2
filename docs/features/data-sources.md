# Feature: Data Source System

## Overview
The Data Source System provides a unified interface for fetching, caching, and transforming data from various sources including SkySpark (Axon queries), REST APIs, and static mock data. All data sources are defined declaratively and can be used by UI blocks for data binding.

## 1. Purpose
- **Unified data access**: Single pattern for all data fetching
- **Declarative binding**: Blocks reference data sources by ID
- **Caching & refresh**: Built-in caching with configurable staleness
- **Type safety**: Zod validation of response data
- **Transforms**: Shape data after fetch

## 2. Core Concepts

### 2.1 Data Source Types

| Type | Description | Use Case |
|------|-------------|----------|
| `skyspark` | Axon query against SkySpark Folio | Primary data source |
| `rest` | External REST API call | Third-party integrations |
| `mock` | Static JSON data | Development/testing |
| `sse` | Server-Sent Events stream | Real-time data |
| `websocket` | WebSocket connection | Bidirectional real-time |

### 2.2 Data Source Definition

```xeto
// ont.data::DataSourceDef
DataSourceDef: Dict {
  id:              Str                          // Unique identifier
  type:            DataSourceType               // skyspark, rest, mock, etc.
  config:          DataSourceConfig             // Type-specific config
  schema:          Str?                         // Zod schema name for validation
  transform:       Str?                         // Transform function name
  auth:            Str?                         // Auth provider ID
  refreshInterval: Duration?                    // Polling interval (0 = no polling)
  staleTime:       Duration?                    // How long data is considered fresh
}

DataSourceType: Enum {
  skyspark
  rest
  mock
  sse
  websocket
}
```

### 2.3 Type-Specific Configs

#### SkySpark Config
```xeto
SkySparkConfig: Dict {
  query: Str          // Axon expression (supports {{ var }} interpolation)
  project: Str?       // Project name (default: current)
}
```

Example:
```xeto
@players-source: DataSourceDef {
  id: "players"
  type: "skyspark"
  config: {
    query: "readAll(player and workspaceRef==@{{ workspaceId }})"
  }
  refreshInterval: 30s
}
```

#### REST Config
```xeto
RestConfig: Dict {
  url:     Str                                  // URL (supports {{ var }})
  method:  HttpMethod? "GET"
  headers: Dict?<of:Str>
  params:  Dict?
  body:    Dict?
}

HttpMethod: Enum { GET, POST, PUT, DELETE, PATCH }
```

Example:
```xeto
@weather-source: DataSourceDef {
  id: "weather"
  type: "rest"
  config: {
    url: "https://api.weather.com/v1/current?city={{ city }}"
    method: "GET"
    headers: { "Authorization": "Bearer {{ apiKey }}" }
  }
  auth: "weather-api"
  staleTime: 5min
}
```

#### Mock Config
```xeto
MockConfig: Dict {
  data: Any          // Inline JSON data
  // OR
  file: Str          // Path to JSON file
  delay: Duration?   // Simulated latency
}
```

## 3. Adapter System

### 3.1 Adapter Interface

```typescript
type DataAdapter = {
  type: DataSourceType;
  fetch: (
    config: DataSourceConfig,
    variables?: Record<string, unknown>
  ) => Promise<unknown>;
  mutate?: (
    config: DataSourceConfig,
    data: unknown,
    variables?: Record<string, unknown>
  ) => Promise<unknown>;
};
```

### 3.2 Built-in Adapters

| Adapter | Features |
|---------|----------|
| `SkySparkAdapter` | Axon eval, automatic Ref resolution |
| `RestAdapter` | HTTP methods, headers, auth injection |
| `MockAdapter` | Static data, simulated delay |
| `SSEAdapter` | Event stream subscription |
| `WebSocketAdapter` | Bidirectional messaging |

## 4. Data Context

### 4.1 useDataSource Hook

```typescript
function useDataSource<T>(
  sourceId: string,
  variables?: Record<string, unknown>
): DataState<T>;

type DataState<T> = {
  data: T | null;
  isLoading: boolean;
  isError: boolean;
  error: Error | null;
  refetch: () => void;
  lastUpdated: Date | null;
};
```

### 4.2 DataProvider Component

```tsx
<DataProvider sources={["players", "teams"]} variables={{ workspaceId }}>
  <Dashboard />
</DataProvider>
```

## 5. Data Binding in Blocks

### 5.1 BoundTable Block

```xeto
@players-table: BoundTableBlock {
  type: "bound-table"
  props: {
    sourceId: "players"
    columns: [
      { key: "dis", label: "Name", sortable: true },
      { key: "position", label: "Position" },
      { key: "jerseyNumber", label: "#", align: "center" }
    ]
    onRowClick: { type: "navigate", route: "/players/{{ id }}" }
  }
}
```

### 5.2 Repeat Block with Data

```xeto
@player-cards: RepeatBlock {
  type: "repeat"
  props: {
    each: "{{ $data.players }}"
    as: "player"
  }
  template: {
    type: "object-card"
    props: {
      instance: "{{ player }}"
      variant: "compact"
    }
  }
}
```

## 6. Transforms

Transform functions shape data after fetch:

```typescript
// Transform registry
const transforms = {
  // Add computed fields
  withFullName: (data: Player[]) => data.map(p => ({
    ...p,
    fullName: `${p.firstName} ${p.lastName}`
  })),
  
  // Group by field
  groupByTeam: (data: Player[]) => 
    Object.groupBy(data, p => p.teamRef),
  
  // Sort
  sortByAvg: (data: Player[]) => 
    [...data].sort((a, b) => b.battingAvg - a.battingAvg),
};
```

Usage:
```xeto
@top-hitters: DataSourceDef {
  id: "top-hitters"
  type: "skyspark"
  config: { query: "readAll(player)" }
  transform: "sortByAvg"
}
```

## 7. Authentication

Data sources can reference auth providers:

```xeto
// ont.data::AuthProvider
AuthProvider: Dict {
  id:   Str
  type: AuthType                                // apiKey, bearer, basic, oauth2
  config: Dict
}

AuthType: Enum { apiKey, bearer, basic, oauth2 }
```

Example:
```xeto
@github-auth: AuthProvider {
  id: "github"
  type: "bearer"
  config: { tokenVar: "GITHUB_TOKEN" }
}

@repos-source: DataSourceDef {
  id: "repos"
  type: "rest"
  config: { url: "https://api.github.com/user/repos" }
  auth: "github"
}
```

## 8. Caching Strategy

| Setting | Description | Default |
|---------|-------------|---------|
| `staleTime` | Data considered fresh for this duration | 0 (always stale) |
| `cacheTime` | Keep in cache after unmount | 5 minutes |
| `refreshInterval` | Auto-refetch interval | 0 (no polling) |
| `refetchOnFocus` | Refetch when window regains focus | true |
| `refetchOnReconnect` | Refetch when network reconnects | true |

## 9. API

### Data Source Registry
```
GET    /api/v2/data/sources                     # List registered sources
GET    /api/v2/data/sources/:id                 # Get source definition
POST   /api/v2/data/sources/:id/fetch           # Execute fetch with variables
```

### Direct Queries
```
POST   /api/v2/skyspark/eval                    # Execute Axon query
POST   /api/v2/data/rest                        # Proxy REST request
```

## 10. Real-time Data

### SSE Source
```xeto
@live-scores: DataSourceDef {
  id: "live-scores"
  type: "sse"
  config: {
    url: "/api/v2/scores/stream"
    events: ["score-update", "game-end"]
  }
}
```

### WebSocket Source
```xeto
@chat-stream: DataSourceDef {
  id: "chat"
  type: "websocket"
  config: {
    url: "wss://api.example.com/chat"
    reconnect: true
    heartbeat: 30s
  }
}
```

## 11. Error Handling

```typescript
type DataError = {
  code: string;           // ERROR_CODE
  message: string;        // Human-readable message
  source: string;         // Data source ID
  details?: unknown;      // Additional context
};

// Error codes
const DataErrorCodes = {
  FETCH_FAILED: "Data fetch failed",
  VALIDATION_FAILED: "Response validation failed",
  TRANSFORM_FAILED: "Transform failed",
  AUTH_FAILED: "Authentication failed",
  TIMEOUT: "Request timed out",
  NOT_FOUND: "Data source not found",
};
```

## 12. Acceptance Criteria

- [ ] DataSourceDef Xeto spec defined
- [ ] SkySpark adapter executes Axon queries
- [ ] REST adapter handles HTTP requests with auth
- [ ] Mock adapter serves static data
- [ ] useDataSource hook provides data state
- [ ] DataProvider manages multiple sources
- [ ] BoundTable block renders from data source
- [ ] Variable interpolation works in queries/URLs
- [ ] Transforms shape data after fetch
- [ ] Caching respects staleTime/cacheTime
- [ ] Error states propagate to UI
- [ ] Real-time sources (SSE/WebSocket) work

