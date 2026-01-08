# M10: Composed Blocks

## Goal
Implement pre-built UI patterns that combine primitives into commonly needed components. These blocks accelerate UI development by providing ready-to-use patterns.

## Deliverables
- [ ] `ui/features/blocks/composed/card.tsx` - CardBlock
- [ ] `ui/features/blocks/composed/page.tsx` - PageBlock
- [ ] `ui/features/blocks/composed/stat-card.tsx` - StatCardBlock
- [ ] `ui/features/blocks/composed/alert.tsx` - AlertBlock
- [ ] `ui/features/blocks/composed/list-item.tsx` - ListItemBlock
- [ ] `ui/features/blocks/composed/badge.tsx` - BadgeBlock
- [ ] `ui/features/blocks/composed/avatar.tsx` - AvatarBlock
- [ ] `ui/features/blocks/composed/progress.tsx` - ProgressBlock
- [ ] `ui/features/blocks/composed/tooltip.tsx` - TooltipBlock
- [ ] `ui/features/blocks/composed/skeleton.tsx` - SkeletonBlock
- [ ] `ui/app/(dev)/test/m10/page.tsx` - Test page

## Implementation Details

### Card Structure
```tsx
<div className="bg-card rounded-lg border shadow-sm">
  {(title || description) && (
    <div className="p-4 border-b">
      {title && <h3>{title}</h3>}
      {description && <p className="text-muted-foreground">{description}</p>}
    </div>
  )}
  <div className={cn(padding && "p-4")}>
    {renderChildren(children)}
  </div>
</div>
```

### StatCard with Change Indicator
```tsx
<div className="flex items-center gap-2">
  <span className={cn(
    changeType === "positive" && "text-green-600",
    changeType === "negative" && "text-red-600",
    changeType === "neutral" && "text-muted-foreground"
  )}>
    {change}
  </span>
</div>
```

### Alert Variants
- `default` - Info styling with `bg-secondary` background
- `destructive` - Error styling with `bg-destructive/10` background

### Progress Calculation
```tsx
const percentage = (value / max) * 100;
// Use CSS width for the fill bar
```

### Tooltip Integration
Use Radix Tooltip primitive for accessible tooltips.

## Acceptance Criteria
- [ ] Card renders with optional title/description
- [ ] Card renders children correctly
- [ ] Card respects padding prop
- [ ] Page renders as full-page container
- [ ] StatCard shows label/value/icon
- [ ] StatCard shows change indicator with correct color
- [ ] Alert renders with icon and variant styling
- [ ] ListItem shows title/description/avatar/icon
- [ ] ListItem executes action on click
- [ ] Badge renders with all variants
- [ ] Badge renders with all sizes
- [ ] Avatar shows image or fallback initials
- [ ] Avatar renders all sizes
- [ ] Progress shows bar at correct percentage
- [ ] Progress supports variant colors
- [ ] Progress shows label when showLabel=true
- [ ] Tooltip shows on hover
- [ ] Tooltip positions correctly (top/right/bottom/left)
- [ ] Skeleton renders with size and rounded options

## Test Cases
1. Dashboard with StatCards
2. Alert variants showcase
3. ListItems with avatars and icons
4. Badges in various contexts
5. Progress bars with different values
6. Tooltips on buttons
7. Loading states with skeletons

