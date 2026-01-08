# Feature: Connectors System

## Overview
The Connectors System provides extensible adapters for integrating external data sources and services into Jammie v2. Connectors abstract the details of authentication, request formatting, and response parsing, enabling consistent data access across different backends.

## 1. Purpose
- **External integration**: Connect to REST APIs, databases, file systems
- **Unified interface**: Same patterns regardless of underlying source
- **Configuration-driven**: Define connectors via Xeto, not code
- **Testability**: Easy mocking and testing of integrations

## 2. Core Concepts

### 2.1 Connector vs Data Source

| Concept | Description |
|---------|-------------|
| **Connector** | Defines HOW to connect (auth, base URL, request formatting) |
| **Data Source** | Defines WHAT to fetch (specific query/endpoint using a connector) |

A Connector is reusable; multiple Data Sources can use the same Connector.

### 2.2 Connector Types

| Type | Description | Use Case |
|------|-------------|----------|
| `rest` | REST API client | External APIs (GitHub, Stripe, etc.) |
| `graphql` | GraphQL client | GraphQL APIs |
| `file` | File system access | Local/remote files |
| `mock` | Static mock data | Testing, demos |
| `skyspark` | SkySpark backend | Primary data source |

---

## 3. Xeto Specs

### 3.1 Connector Definition

```xeto
// ont.connector::Connector
Connector: OntEntity {
  connector
  dis:          Str                              // Display name
  connectorId:  Str                              // Internal ID
  type:         ConnectorType
  config:       ConnectorConfig                  // Type-specific config
  isEnabled:    Bool? "true"
  createdAt:    DateTime?
  updatedAt:    DateTime?
}

ConnectorType: Enum {
  rest
  graphql
  file
  mock
  skyspark
}
```

### 3.2 REST Connector

```xeto
// ont.connector::RestConnector
RestConnectorConfig: Dict {
  baseUrl:         Str                           // Base URL for all requests
  defaultHeaders:  Dict?<of:Str>                 // Headers applied to all requests
  auth:            AuthConfig?                   // Authentication config
  timeout:         Duration? "30s"               // Request timeout
  retries:         Int? "0"                      // Retry count on failure
  retryDelay:      Duration? "1s"                // Delay between retries
  rateLimit:       RateLimitConfig?              // Rate limiting
}

AuthConfig: Dict <choice> {
  apiKey:  ApiKeyAuth
  bearer:  BearerAuth
  basic:   BasicAuth
  oauth2:  OAuth2Auth
}

ApiKeyAuth: Dict {
  type:   "apiKey"
  key:    Str                                    // API key value or env var
  header: Str? "X-API-Key"                       // Header name
}

BearerAuth: Dict {
  type:   "bearer"
  token:  Str                                    // Token value or env var
}

BasicAuth: Dict {
  type:     "basic"
  username: Str
  password: Str
}

OAuth2Auth: Dict {
  type:         "oauth2"
  clientId:     Str
  clientSecret: Str
  tokenUrl:     Str
  scopes:       List?<of:Str>
}

RateLimitConfig: Dict {
  requests: Int                                  // Max requests
  window:   Duration                             // Time window
}
```

### 3.3 GraphQL Connector

```xeto
GraphQLConnectorConfig: Dict {
  endpoint:       Str                            // GraphQL endpoint URL
  defaultHeaders: Dict?<of:Str>
  auth:           AuthConfig?
  introspection:  Bool? "true"                   // Enable schema introspection
}
```

### 3.4 File Connector

```xeto
FileConnectorConfig: Dict {
  basePath:   Str                                // Base path for file operations
  type:       FileSourceType
  encoding:   Str? "utf-8"
  watchMode:  Bool? "false"                      // Watch for file changes
}

FileSourceType: Enum {
  local       // Local filesystem
  s3          // AWS S3
  gcs         // Google Cloud Storage
  azure       // Azure Blob Storage
}
```

### 3.5 Mock Connector

```xeto
MockConnectorConfig: Dict {
  dataPath:   Str                                // Path to mock data files
  delay:      Duration? "0s"                     // Simulated network delay
  failRate:   Number? "0"                        // Percentage of requests to fail (0-1)
}
```

---

## 4. Connector Registry

### 4.1 Registry Interface

```typescript
interface ConnectorRegistry {
  // Registration
  register(connector: Connector): void;
  
  // Access
  get(connectorId: string): Connector | undefined;
  getAll(): Connector[];
  getByType(type: ConnectorType): Connector[];
  
  // Execution
  execute<T>(
    connectorId: string,
    operation: ConnectorOperation
  ): Promise<T>;
  
  // Testing
  test(connectorId: string): Promise<ConnectorTestResult>;
}

type ConnectorOperation = {
  method?: string;          // HTTP method for REST
  path?: string;            // URL path
  query?: string;           // GraphQL query
  variables?: Record<string, unknown>;
  body?: unknown;
  headers?: Record<string, string>;
};

type ConnectorTestResult = {
  success: boolean;
  latency: number;
  error?: string;
  details?: Record<string, unknown>;
};
```

### 4.2 Built-in Connectors

```xeto
// Default SkySpark connector
@skyspark-connector: Connector {
  dis: "SkySpark"
  connectorId: "skyspark"
  type: "skyspark"
  config: {
    baseUrl: "{{ SKYSPARK_URL }}"
    project: "{{ SKYSPARK_PROJECT }}"
  }
}

// Mock connector for testing
@mock-connector: Connector {
  dis: "Mock Data"
  connectorId: "mock"
  type: "mock"
  config: {
    dataPath: "/data/mock"
    delay: "100ms"
  }
}
```

---

## 5. Usage with Data Sources

Data Sources reference Connectors:

```xeto
@github-connector: Connector {
  dis: "GitHub API"
  connectorId: "github"
  type: "rest"
  config: {
    baseUrl: "https://api.github.com"
    auth: { type: "bearer", token: "{{ GITHUB_TOKEN }}" }
    defaultHeaders: { "Accept": "application/vnd.github.v3+json" }
  }
}

@user-repos-source: DataSourceDef {
  id: "user-repos"
  type: "rest"
  connectorId: "github"                          // Uses GitHub connector
  config: {
    path: "/user/repos"
    method: "GET"
  }
  refreshInterval: "5min"
}
```

---

## 6. API Endpoints

### Connector Management
```
GET    /api/v2/connectors                        # List connectors
GET    /api/v2/connectors/:id                    # Get connector
POST   /api/v2/connectors                        # Create connector
PUT    /api/v2/connectors/:id                    # Update connector
DELETE /api/v2/connectors/:id                    # Delete connector
```

### Testing & Diagnostics
```
POST   /api/v2/connectors/:id/test               # Test connectivity
GET    /api/v2/connectors/:id/stats              # Get usage statistics
POST   /api/v2/connectors/:id/execute            # Execute raw operation
```

---

## 7. Request Pipeline

### 7.1 Request Flow

```
1. Data Source requests data
2. Lookup Connector by ID
3. Apply base configuration (URL, headers)
4. Resolve auth (inject token/key)
5. Apply request-specific config (path, body)
6. Execute request with retries
7. Parse response
8. Apply transforms
9. Validate against schema
10. Return to Data Source
```

### 7.2 Interceptors

Custom logic at various stages:

```typescript
type Interceptor = {
  // Before request
  onRequest?: (config: RequestConfig) => RequestConfig;
  
  // After successful response
  onResponse?: (response: Response) => Response;
  
  // On error
  onError?: (error: Error) => Error | Response;
};
```

---

## 8. Error Handling

### 8.1 Error Types

```xeto
ConnectorError: Dict {
  code:        ErrorCode
  message:     Str
  connectorId: Str
  operation:   Str?
  details:     Dict?
  timestamp:   DateTime
}

ErrorCode: Enum {
  CONNECTION_FAILED    // Cannot reach endpoint
  AUTH_FAILED          // Authentication error
  RATE_LIMITED         // Rate limit exceeded
  TIMEOUT              // Request timed out
  NOT_FOUND            // Resource not found
  SERVER_ERROR         // 5xx from server
  INVALID_RESPONSE     // Response parsing failed
  CONFIG_ERROR         // Invalid connector config
}
```

### 8.2 Retry Strategy

```xeto
RetryConfig: Dict {
  maxRetries:     Int? "3"
  retryDelay:     Duration? "1s"
  backoffFactor:  Number? "2"                    // Exponential backoff
  retryOn:        List?<of:ErrorCode>            // Error codes to retry
}
```

---

## 9. Security

### 9.1 Credential Storage

- API keys stored as environment variables
- OAuth tokens stored encrypted in SkySpark
- Credentials never logged or exposed in responses

### 9.2 Request Validation

- All outgoing requests validated against connector config
- URL/path injection prevented via allowlist
- Headers sanitized before sending

### 9.3 Response Sanitization

- Sensitive headers stripped from responses
- Error messages sanitized for client
- Response size limits enforced

---

## 10. Examples

### 10.1 REST API Integration

```xeto
@stripe-connector: Connector {
  dis: "Stripe API"
  connectorId: "stripe"
  type: "rest"
  config: {
    baseUrl: "https://api.stripe.com/v1"
    auth: { type: "bearer", token: "{{ STRIPE_SECRET_KEY }}" }
    rateLimit: { requests: 100, window: "1s" }
  }
}

@customers-source: DataSourceDef {
  id: "stripe-customers"
  type: "rest"
  connectorId: "stripe"
  config: {
    path: "/customers"
    method: "GET"
    params: { limit: 100 }
  }
}
```

### 10.2 File-based Data

```xeto
@s3-connector: Connector {
  dis: "AWS S3"
  connectorId: "s3"
  type: "file"
  config: {
    type: "s3"
    basePath: "s3://my-bucket/data/"
    auth: {
      type: "oauth2"
      // AWS credentials...
    }
  }
}

@config-file-source: DataSourceDef {
  id: "app-config"
  type: "file"
  connectorId: "s3"
  config: {
    path: "config.json"
  }
}
```

---

## 11. Acceptance Criteria

- [ ] Connector Xeto spec defined
- [ ] REST connector implemented with auth options
- [ ] File connector implemented (local + S3)
- [ ] Mock connector for testing
- [ ] Connector registry with register/execute
- [ ] API endpoints for CRUD + testing
- [ ] Rate limiting enforced
- [ ] Retry logic with exponential backoff
- [ ] Error handling with proper codes
- [ ] Credentials stored securely
- [ ] Data Sources can reference Connectors

