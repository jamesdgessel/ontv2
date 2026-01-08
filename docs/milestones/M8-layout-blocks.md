# M8: Layout & Navigation Blocks

## Goal
Implement container and navigation blocks that enable complex UI layouts. These blocks form the structural foundation for dashboards and pages.

## Deliverables
- [ ] `ui/features/blocks/layout/container.tsx` - ContainerBlock (all container types)
- [ ] `ui/features/blocks/layout/grid.tsx` - GridBlock
- [ ] `ui/features/blocks/navigation/nav-list.tsx` - NavListBlock
- [ ] `ui/features/blocks/navigation/nav-item.tsx` - NavItemBlock
- [ ] `ui/features/blocks/navigation/tabs.tsx` - TabsBlock, TabBlock
- [ ] `ui/features/blocks/navigation/breadcrumb.tsx` - BreadcrumbBlock
- [ ] `ui/app/(dev)/test/m8/page.tsx` - Test page

## Implementation Details

### Container Types
All container types share the same renderer but with semantic naming:
- `container` - Generic flex container
- `box` - Simple wrapper
- `stack` - Vertical stack (shorthand for direction: column)
- `header` - Shell header region
- `sidebar` - Shell sidebar region
- `rail` - Shell rail (narrow sidebar)
- `toolbar` - Shell toolbar region
- `drawer` - Bottom drawer region

### LayoutProps → Tailwind
Map layout props to Tailwind classes:
```typescript
const layoutToClasses = (layout: LayoutProps) => cn(
  "flex",
  layout.direction === "row" ? "flex-row" : "flex-col",
  layout.wrap && "flex-wrap",
  alignMap[layout.align ?? "stretch"],
  justifyMap[layout.justify ?? "start"],
  // gap, padding via inline styles
);
```

### Navigation State
NavItem active state determined by:
1. Explicit `active: true` prop
2. Matching current route via `usePathname()`
3. Ancestor matching for nested items

### Tab State
- Use `useState` for active tab
- Support `defaultTab` prop
- Content rendering based on selected tab

## Acceptance Criteria
- [ ] Container renders children with flex layout
- [ ] Container types all render correctly
- [ ] LayoutProps map to correct Tailwind/styles
- [ ] StyleProps (border, shadow, rounded) work
- [ ] Grid renders with columns/rows/gap
- [ ] NavList renders items with icons
- [ ] NavItem supports nested children
- [ ] NavItem shows badge when provided
- [ ] NavItem active state highlights
- [ ] Tabs switch content on click
- [ ] Tabs support all variants (default, pills, underline)
- [ ] Breadcrumb renders separator between items
- [ ] All blocks support className escape hatch

## Test Cases
1. Container with various layout props
2. Container types in shell regions
3. Grid with responsive columns
4. NavList with nested items
5. Tabs with dynamic content
6. Breadcrumb with clickable items

