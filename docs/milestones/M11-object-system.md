# M11: Object System

## Goal
Implement the Object System that enables user-defined data types stored as Xeto specs in SkySpark. This milestone delivers ObjectCard and ObjectForm blocks, plus the backend services for type/instance management.

## Deliverables
- [ ] `skyspark/src/xeto/ont.app/object-system.xeto` - ObjectType and related specs
- [ ] `ui/lib/services/object-service.ts` - Object CRUD via SkySpark
- [ ] `ui/app/api/v2/objects/types/route.ts` - Type API routes
- [ ] `ui/app/api/v2/objects/types/[id]/route.ts` - Single type routes
- [ ] `ui/app/api/v2/objects/instances/route.ts` - Instance API routes
- [ ] `ui/app/api/v2/objects/instances/[id]/route.ts` - Single instance routes
- [ ] `ui/features/blocks/composed/object-card.tsx` - ObjectCardBlock
- [ ] `ui/features/blocks/data/object-form.tsx` - ObjectFormBlock
- [ ] `ui/features/blocks/data/object-list.tsx` - ObjectListBlock
- [ ] `ui/app/(dev)/test/m11/page.tsx` - Test page

## Implementation Details

### Object Type as Xeto Spec
User-defined types are stored in SkySpark's companion library:

```axon
// Create a new object type
compilerCompile(`
  Player: OntEntity {
    player
    workspaceRef: Ref<of:Workspace> "{{ workspaceId }}"
    team: Ref<of:Team>
    position: Enum<of:PositionEnum>
    jerseyNumber: Int
  }
`)
```

### Slot Resolution
When rendering ObjectForm, resolve full slot chain from inheritance:

```typescript
async function resolveSlots(typeId: string): Promise<Slot[]> {
  // 1. Get type spec from SkySpark
  // 2. Get parent type if exists
  // 3. Recursively merge slots (child overrides parent)
  // 4. Return flattened slot array
}
```

### ObjectCard Rendering
```tsx
<div className="flex items-center gap-3 p-3 bg-card rounded-lg border">
  {showIcon && icon && <Icon name={icon} />}
  <div>
    <span className="font-medium">{dis}</span>
    {showDescription && description && (
      <p className="text-sm text-muted-foreground">{description}</p>
    )}
  </div>
</div>
```

### ObjectForm Generation
Map slot types to form blocks:

| Slot Type | Form Block |
|-----------|------------|
| `Str` | InputBlock (type=text) |
| `Int`, `Number` | InputBlock (type=number) |
| `Bool` | CheckboxBlock or SwitchBlock |
| `Date` | InputBlock (type=date) |
| `DateTime` | InputBlock (type=datetime-local) |
| `Enum` | SelectBlock |
| `Ref` | SelectBlock with instance options |

## API Endpoints

### Types
```
GET    /api/v2/objects/types?workspaceId=X    # List types
GET    /api/v2/objects/types/:id              # Get type with resolved slots
POST   /api/v2/objects/types                  # Create type
PUT    /api/v2/objects/types/:id              # Update type
DELETE /api/v2/objects/types/:id              # Delete type
```

### Instances
```
GET    /api/v2/objects/instances?typeId=X     # List instances
GET    /api/v2/objects/instances/:id          # Get instance
POST   /api/v2/objects/instances              # Create instance
PUT    /api/v2/objects/instances/:id          # Update instance
DELETE /api/v2/objects/instances/:id          # Delete instance
```

## Acceptance Criteria
- [ ] ObjectType Xeto spec defined
- [ ] Types stored in SkySpark companion lib
- [ ] Slot inheritance resolution works
- [ ] API supports full type CRUD
- [ ] API supports full instance CRUD
- [ ] Ref slots validate target exists
- [ ] Required slots enforced on create
- [ ] ObjectCard renders instance with dis/icon
- [ ] ObjectCard variants (compact, default, full) work
- [ ] ObjectForm generates inputs from slots
- [ ] ObjectForm handles all slot types
- [ ] ObjectForm submit creates/updates instance
- [ ] ObjectList fetches and displays instances

## Test Cases
1. Create Player type with slots
2. Create Team type with slots
3. Player inherits from Person
4. Create player instance with team ref
5. ObjectCard displays player
6. ObjectForm edits player
7. ObjectList shows all players

