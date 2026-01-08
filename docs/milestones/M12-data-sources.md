# M12: Data Sources & Bound Blocks

## Goal
Implement the Data Source System with adapters for SkySpark, REST, and Mock data. Also implement data-bound blocks (BoundTable, Filter) that consume data sources.

## Deliverables
- [ ] `skyspark/src/xeto/ont.data/data-source.xeto` - DataSourceDef spec
- [ ] `ui/lib/data/source-registry.ts` - Data source registry
- [ ] `ui/lib/data/adapters/skyspark.ts` - SkySpark adapter
- [ ] `ui/lib/data/adapters/rest.ts` - REST adapter
- [ ] `ui/lib/data/adapters/mock.ts` - Mock adapter
- [ ] `ui/lib/data/hooks/use-data-source.ts` - React hook
- [ ] `ui/lib/data/context/data-provider.tsx` - DataProvider component
- [ ] `ui/features/blocks/data/filter.tsx` - FilterBlock
- [ ] `ui/features/blocks/data/bound-table.tsx` - BoundTableBlock
- [ ] `ui/app/api/v2/data/sources/route.ts` - Source API
- [ ] `ui/app/api/v2/data/sources/[id]/fetch/route.ts` - Fetch API
- [ ] `ui/app/(dev)/test/m12/page.tsx` - Test page

## Implementation Details

### Data Source Registry

```typescript
class DataSourceRegistry {
  private sources = new Map<string, DataSourceDef>();
  private adapters = new Map<DataSourceType, DataAdapter>();
  
  register(source: DataSourceDef) {
    this.sources.set(source.id, source);
  }
  
  registerAdapter(type: DataSourceType, adapter: DataAdapter) {
    this.adapters.set(type, adapter);
  }
  
  async fetch<T>(sourceId: string, variables?: Record<string, unknown>): Promise<T> {
    const source = this.sources.get(sourceId);
    const adapter = this.adapters.get(source.type);
    
    // Interpolate variables in config
    const config = interpolateConfig(source.config, variables);
    
    // Execute fetch
    let data = await adapter.fetch(config, variables);
    
    // Apply transform
    if (source.transform) {
      data = transforms[source.transform](data);
    }
    
    // Validate schema
    if (source.schema) {
      data = source.schema.parse(data);
    }
    
    return data as T;
  }
}
```

### SkySpark Adapter

```typescript
const skysparkAdapter: DataAdapter = {
  type: "skyspark",
  
  async fetch(config: SkySparkConfig, variables) {
    const query = interpolate(config.query, variables);
    const result = await skyspark.eval(query, config.project);
    return result;
  }
};
```

### useDataSource Hook

```typescript
function useDataSource<T>(
  sourceId: string,
  variables?: Record<string, unknown>
): DataState<T> {
  const [state, setState] = useState<DataState<T>>({
    data: null,
    isLoading: true,
    isError: false,
    error: null,
    lastUpdated: null,
  });
  
  useEffect(() => {
    const fetchData = async () => {
      try {
        const data = await registry.fetch<T>(sourceId, variables);
        setState({
          data,
          isLoading: false,
          isError: false,
          error: null,
          lastUpdated: new Date(),
        });
      } catch (error) {
        setState(s => ({
          ...s,
          isLoading: false,
          isError: true,
          error: error as Error,
        }));
      }
    };
    
    fetchData();
    
    // Set up polling if refreshInterval
    const source = registry.get(sourceId);
    if (source?.refreshInterval) {
      const interval = setInterval(fetchData, source.refreshInterval);
      return () => clearInterval(interval);
    }
  }, [sourceId, JSON.stringify(variables)]);
  
  return {
    ...state,
    refetch: () => { /* ... */ },
  };
}
```

### BoundTable Implementation

```tsx
function BoundTableRenderer({ block }: { block: BoundTableBlock }) {
  const { data, isLoading, isError } = useDataSource(block.props.sourceId);
  
  if (isLoading) return <Skeleton />;
  if (isError) return <Alert variant="destructive">Failed to load data</Alert>;
  
  return (
    <Table>
      <TableHeader>
        <TableRow>
          {block.props.columns.map(col => (
            <TableHead key={col.key}>{col.label}</TableHead>
          ))}
        </TableRow>
      </TableHeader>
      <TableBody>
        {data.map((row, i) => (
          <TableRow key={i} onClick={() => executeAction(block.props.onRowClick, row)}>
            {block.props.columns.map(col => (
              <TableCell key={col.key}>{row[col.key]}</TableCell>
            ))}
          </TableRow>
        ))}
      </TableBody>
    </Table>
  );
}
```

### Filter Integration

Filters update variables in DataProvider context, which triggers refetch.

## Acceptance Criteria
- [ ] DataSourceDef Xeto spec defined
- [ ] Registry supports source registration
- [ ] SkySpark adapter executes Axon queries
- [ ] REST adapter makes HTTP requests
- [ ] Mock adapter returns static data
- [ ] Variable interpolation in queries/URLs
- [ ] useDataSource hook manages loading/error states
- [ ] DataProvider activates multiple sources
- [ ] Polling works with refreshInterval
- [ ] Transform functions shape data
- [ ] BoundTable renders data from source
- [ ] BoundTable supports sortable columns
- [ ] BoundTable row click executes action
- [ ] Filter updates source variables
- [ ] Filter types all work (text, select, date-range)

## Test Cases
1. SkySpark query with interpolation
2. REST API with auth
3. Mock data with delay
4. Table with sorting
5. Table with row actions
6. Filter → Table integration
7. Multiple sources in provider

