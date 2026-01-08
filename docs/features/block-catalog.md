# Feature: Block Catalog

## Overview
Complete reference of all block types available in Jammie v2. Each block is defined as a Xeto spec in `ont.block` and has a corresponding React renderer. Blocks are the atomic units of UI composition.

---

## Block Categories

| Category | Purpose | Block Count |
|----------|---------|-------------|
| Primitive | Basic building blocks | 11 |
| Layout | Containers and positioning | 2 |
| Navigation | Menus, tabs, breadcrumbs | 5 |
| Form | User inputs | 7 |
| Composed | Pre-built patterns | 12 |
| Data | Data-bound components | 4 |
| Template | Control flow | 2 |
| **Total** | | **43** |

---

## 1. Primitive Blocks

### TextBlock
Renders text with typography variants.

```xeto
TextBlock: BlockBase {
  type: "text"
  props: {
    content: Str                                 // Supports {{ interpolation }}
    variant: TextVariant? "body"
    weight:  FontWeight? "normal"
    color:   Str?
    align:   TextAlign? "left"
  }
}

TextVariant: Enum { h1, h2, h3, h4, label, body, caption, code }
FontWeight: Enum { normal, medium, semibold, bold }
TextAlign: Enum { left, center, right }
```

### IconBlock
Renders Lucide icons.

```xeto
IconBlock: BlockBase {
  type: "icon"
  props: {
    name:  Str                                   // Lucide icon name
    size:  IconSize? "md"
    color: Str?
  }
}

IconSize: Enum { sm, md, lg } // or Number for custom
```

### ButtonBlock
Clickable button with action.

```xeto
ButtonBlock: BlockBase {
  type: "button"
  props: {
    label:        Str?
    icon:         Str?
    iconPosition: IconPosition? "left"
    variant:      ButtonVariant? "default"
    size:         ButtonSize? "default"
    action:       ActionConfig
    disabled:     Bool? "false"
  }
}

ButtonVariant: Enum { default, secondary, outline, ghost, destructive }
ButtonSize: Enum { sm, default, lg, icon }
IconPosition: Enum { left, right }
```

### SpacerBlock
Flexible or fixed space.

```xeto
SpacerBlock: BlockBase {
  type: "spacer"
  props: {
    size: Any?                                   // Number (px) or "flex"
  }
}
```

### DividerBlock
Horizontal or vertical divider.

```xeto
DividerBlock: BlockBase {
  type: "divider"
  props: {
    orientation: Orientation? "horizontal"
    label:       Str?
  }
}

Orientation: Enum { horizontal, vertical }
```

### LinkBlock
Hyperlink with routing support.

```xeto
LinkBlock: BlockBase {
  type: "link"
  props: {
    href:      Str
    label:     Str?
    external:  Bool? "false"
    variant:   LinkVariant? "default"
    underline: UnderlineStyle? "hover"
  }
}

LinkVariant: Enum { default, muted, destructive }
UnderlineStyle: Enum { always, hover, none }
```

### ImageBlock
Image with sizing and fit options.

```xeto
ImageBlock: BlockBase {
  type: "image"
  props: {
    src:     Str
    alt:     Str
    width:   Any?                                // Number or string
    height:  Any?
    fit:     ImageFit? "cover"
    rounded: BorderRadius? "none"
  }
}

ImageFit: Enum { cover, contain, fill, none }
```

### SpinnerBlock
Loading indicator.

```xeto
SpinnerBlock: BlockBase {
  type: "spinner"
  props: {
    size: SpinnerSize? "default"
  }
}

SpinnerSize: Enum { sm, default, lg }
```

### CodeBlock
Syntax-highlighted code.

```xeto
CodeBlock: BlockBase {
  type: "code"
  props: {
    content:         Str
    language:        Str?
    showLineNumbers: Bool? "false"
  }
}
```

### MarkdownBlock
Rendered markdown content.

```xeto
MarkdownBlock: BlockBase {
  type: "markdown"
  props: {
    content: Str
  }
}
```

---

## 2. Layout Blocks

### ContainerBlock
Flexible container for composition.

```xeto
ContainerBlock: BlockBase {
  type: ContainerType                            // container, box, stack, header, sidebar, rail, toolbar, drawer
  layout: LayoutProps?
  style:  StyleProps?
  children: List?<of:Block>
}

ContainerType: Enum { container, box, stack, header, sidebar, rail, toolbar, drawer }

LayoutProps: Dict {
  direction:  FlexDirection? "column"
  wrap:       Bool? "false"
  align:      AlignItems? "stretch"
  justify:    JustifyContent? "start"
  gap:        Any?                               // Number or string
  width:      Any?
  height:     Any?
  minWidth:   Any?
  maxWidth:   Any?
  minHeight:  Any?
  maxHeight:  Any?
  flex:       Any?
  padding:    Any?
  paddingX:   Any?
  paddingY:   Any?
  overflow:   Overflow? "visible"
}

StyleProps: Dict {
  background:  Str?
  border:      BorderSide?
  borderColor: Str?
  rounded:     BorderRadius?
  shadow:      Shadow?
  className:   Str?
}

FlexDirection: Enum { row, column }
AlignItems: Enum { start, center, end, stretch, baseline }
JustifyContent: Enum { start, center, end, between, around, evenly }
Overflow: Enum { auto, hidden, scroll, visible }
BorderSide: Enum { top, right, bottom, left, all, none }
BorderRadius: Enum { none, sm, md, lg, full }
Shadow: Enum { none, sm, md, lg }
```

### GridBlock
CSS grid layout.

```xeto
GridBlock: BlockBase {
  type: "grid"
  columns: Any?                                  // Number or template string
  rows:    Str?
  gap:     Any?
  style:   StyleProps?
  children: List?<of:Block>
}
```

---

## 3. Navigation Blocks

### NavListBlock
List of navigation items.

```xeto
NavListBlock: BlockBase {
  type: "nav-list"
  props: {
    showIcons:   Bool? "true"
    collapsible: Bool? "false"
  }
  children: List<of:NavItemBlock>
}
```

### NavItemBlock
Single navigation item.

```xeto
NavItemBlock: BlockBase {
  type: "nav-item"
  props: {
    label:  Str
    icon:   Str?
    route:  Str?
    action: ActionConfig?
    active: Bool? "false"
    badge:  Any?                                 // String or number
  }
  children: List?<of:NavItemBlock>               // Nested items
}
```

### TabsBlock
Tabbed content container.

```xeto
TabsBlock: BlockBase {
  type: "tabs"
  props: {
    variant:    TabVariant? "default"
    defaultTab: Str?
  }
  children: List<of:TabBlock>
}

TabVariant: Enum { default, pills, underline }
```

### TabBlock
Single tab with content.

```xeto
TabBlock: BlockBase {
  type: "tab"
  props: {
    label: Str
    icon:  Str?
    value: Str
  }
  children: List?<of:Block>
}
```

### BreadcrumbBlock
Breadcrumb navigation.

```xeto
BreadcrumbBlock: BlockBase {
  type: "breadcrumb"
  props: {
    items:     List<of:BreadcrumbItem>
    separator: Str? "/"
  }
}

BreadcrumbItem: Dict {
  label: Str
  href:  Str?
}
```

---

## 4. Form Blocks

### InputBlock
Text input field.

```xeto
InputBlock: BlockBase {
  type: "input"
  props: {
    placeholder:  Str?
    defaultValue: Str?
    type:         InputType? "text"
    disabled:     Bool? "false"
    varKey:       Str?                           // Bind to variable
  }
}

InputType: Enum { text, email, password, number, search }
```

### TextareaBlock
Multi-line text input.

```xeto
TextareaBlock: BlockBase {
  type: "textarea"
  props: {
    placeholder:  Str?
    defaultValue: Str?
    rows:         Int? "3"
    disabled:     Bool? "false"
    varKey:       Str?
  }
}
```

### CheckboxBlock
Boolean checkbox.

```xeto
CheckboxBlock: BlockBase {
  type: "checkbox"
  props: {
    label:          Str?
    defaultChecked: Bool? "false"
    disabled:       Bool? "false"
    varKey:         Str?
  }
}
```

### SwitchBlock
Toggle switch.

```xeto
SwitchBlock: BlockBase {
  type: "switch"
  props: {
    label:          Str?
    defaultChecked: Bool? "false"
    disabled:       Bool? "false"
    varKey:         Str?
  }
}
```

### SelectBlock
Dropdown select.

```xeto
SelectBlock: BlockBase {
  type: "select"
  props: {
    placeholder:  Str?
    options:      List<of:SelectOption>
    defaultValue: Str?
    disabled:     Bool? "false"
    varKey:       Str?
  }
}

SelectOption: Dict {
  value: Str
  label: Str
}
```

### RadioGroupBlock
Radio button group.

```xeto
RadioGroupBlock: BlockBase {
  type: "radio-group"
  props: {
    options:      List<of:SelectOption>
    defaultValue: Str?
    disabled:     Bool? "false"
    varKey:       Str?
    orientation:  Orientation? "vertical"
  }
}
```

---

## 5. Composed Blocks

### CardBlock
Card container with optional header.

```xeto
CardBlock: BlockBase {
  type: "card"
  props: {
    title:       Str?
    description: Str?
    padding:     Bool? "true"
  }
  layout:   LayoutProps?
  children: List?<of:Block>
}
```

### PageBlock
Page container with title.

```xeto
PageBlock: BlockBase {
  type: "page"
  props: {
    title:       Str?
    description: Str?
  }
  layout:   LayoutProps?
  children: List?<of:Block>
}
```

### StatCardBlock
Statistics display card.

```xeto
StatCardBlock: BlockBase {
  type: "stat-card"
  props: {
    label:      Str
    value:      Any                              // String or number
    icon:       Str?
    change:     Str?
    changeType: ChangeType? "neutral"
  }
}

ChangeType: Enum { positive, negative, neutral }
```

### AlertBlock
Alert/notification.

```xeto
AlertBlock: BlockBase {
  type: "alert"
  props: {
    title:       Str?
    description: Str
    variant:     AlertVariant? "default"
    icon:        Str?
  }
}

AlertVariant: Enum { default, destructive }
```

### ListItemBlock
List item with avatar/icon.

```xeto
ListItemBlock: BlockBase {
  type: "list-item"
  props: {
    title:       Str
    description: Str?
    avatar:      AvatarConfig?
    icon:        Str?
    action:      ActionConfig?
    actionLabel: Str?
  }
}

AvatarConfig: Dict {
  src:      Str?
  fallback: Str
}
```

### BadgeBlock
Status badge/tag.

```xeto
BadgeBlock: BlockBase {
  type: "badge"
  props: {
    text:    Str
    variant: BadgeVariant? "default"
    size:    BadgeSize? "default"
  }
}

BadgeVariant: Enum { default, secondary, destructive, outline }
BadgeSize: Enum { sm, default, lg }
```

### AvatarBlock
User/entity avatar.

```xeto
AvatarBlock: BlockBase {
  type: "avatar"
  props: {
    src:      Str?
    fallback: Str
    size:     AvatarSize? "default"
  }
}

AvatarSize: Enum { sm, default, lg, xl }
```

### ProgressBlock
Progress bar.

```xeto
ProgressBlock: BlockBase {
  type: "progress"
  props: {
    value:     Number
    max:       Number? "100"
    size:      ProgressSize? "default"
    variant:   ProgressVariant? "default"
    showLabel: Bool? "false"
  }
}

ProgressSize: Enum { sm, default, lg }
ProgressVariant: Enum { default, success, warning, destructive }
```

### TooltipBlock
Tooltip wrapper.

```xeto
TooltipBlock: BlockBase {
  type: "tooltip"
  props: {
    content: Str
    side:    TooltipSide? "top"
  }
  children: List<of:Block>
}

TooltipSide: Enum { top, right, bottom, left }
```

### SkeletonBlock
Loading placeholder.

```xeto
SkeletonBlock: BlockBase {
  type: "skeleton"
  props: {
    width:   Any?
    height:  Any?
    rounded: BorderRadius? "md"
  }
}
```

### ObjectCardBlock
Generic object instance visualizer.

```xeto
ObjectCardBlock: BlockBase {
  type: "object-card"
  props: {
    instanceId:      Str?                        // Fetch from backend
    instance:        Dict?                       // Or inline data
    variant:         ObjectCardVariant? "default"
    showIcon:        Bool? "true"
    showDescription: Bool? "true"
    showType:        Bool? "false"
    action:          ActionConfig?
  }
}

ObjectCardVariant: Enum { compact, default, full }
```

### ObjectFormBlock
Dynamic form from object type.

```xeto
ObjectFormBlock: BlockBase {
  type: "object-form"
  props: {
    typeId:       Str?
    slots:        List?<of:SlotDef>
    varPrefix:    Str? "form"
    instanceId:   Str?
    initialData:  Dict?
    includeSlots: List?<of:Str>
    excludeSlots: List?<of:Str>
    layout:       FormLayout? "vertical"
    columns:      Int?
    showLabels:   Bool? "true"
    showRequired: Bool? "true"
    onSubmit:     ActionConfig?
    submitLabel:  Str? "Save"
    showCancel:   Bool? "false"
    onCancel:     ActionConfig?
  }
}

FormLayout: Enum { vertical, horizontal, grid }
```

---

## 6. Data Blocks

### FilterBlock
Data source filter.

```xeto
FilterBlock: BlockBase {
  type: "filter"
  props: {
    sourceId:    Str
    field:       Str
    label:       Str?
    type:        FilterType
    options:     List?<of:SelectOption>
    placeholder: Str?
  }
}

FilterType: Enum { text, select, multi-select, date-range, number-range }
```

### BoundTableBlock
Data-bound table.

```xeto
BoundTableBlock: BlockBase {
  type: "bound-table"
  props: {
    sourceId:   Str
    columns:    List<of:TableColumn>
    striped:    Bool? "false"
    compact:    Bool? "false"
    selectable: Bool? "false"
    onRowClick: ActionConfig?
  }
}

TableColumn: Dict {
  key:        Str
  label:      Str
  align:      TextAlign? "left"
  sortable:   Bool? "false"
  filterable: Bool? "false"
}
```

### ObjectListBlock
List of object instances.

```xeto
ObjectListBlock: BlockBase {
  type: "object-list"
  props: {
    typeId:      Str
    workspaceId: Str?
    limit:       Int?
    sortBy:      Str?
    sortOrder:   SortOrder? "asc"
    itemVariant: ObjectCardVariant? "default"
    itemAction:  ActionConfig?
  }
}

SortOrder: Enum { asc, desc }
```

---

## 7. Template Blocks

### RepeatBlock
Iterate over array.

```xeto
RepeatBlock: BlockBase {
  type: "repeat"
  props: {
    each: Str                                    // Variable containing array
    as:   Str                                    // Name for current item
  }
  template: Block                                // Block to render per item
}
```

### ConditionalBlock
Conditional rendering.

```xeto
ConditionalBlock: BlockBase {
  type: "if"
  props: {
    condition: Condition
  }
  then: List<of:Block>
  else: List?<of:Block>
}
```

---

## 8. Common Types

### BlockBase
Base for all blocks.

```xeto
BlockBase: Dict <abstract> {
  id:        Str
  type:      Str
  visible:   Bool? "true"
  showWhen:  Condition?
  hideWhen:  Condition?
  vars:      List?<of:VarDef>
  provides:  List?<of:VarDef>
  children:  List?<of:Block>
  className: Str?                                // Tailwind escape hatch
}
```

### Condition
Visibility conditions.

```xeto
Condition: Dict <choice> {
  var:        VarCondition
  permission: PermissionCondition
  and:        AndCondition
  or:         OrCondition
  not:        NotCondition
}

VarCondition: Dict {
  type:  "var"
  key:   Str
  op:    ConditionOp
  value: Any?
}

ConditionOp: Enum { eq, neq, gt, lt, gte, lte, exists, empty }
```

### ActionConfig
User interaction handlers.

```xeto
ActionConfig: Dict <choice> {
  navigate:   NavigateAction
  external:   ExternalAction
  setVar:     SetVarAction
  toggle:     ToggleAction
  openModal:  OpenModalAction
  closeModal: CloseModalAction
  custom:     CustomAction
  sequence:   SequenceAction
}

NavigateAction: Dict { type: "navigate", route: Str }
ExternalAction: Dict { type: "external", url: Str }
SetVarAction: Dict { type: "set-var", key: Str, value: Any }
ToggleAction: Dict { type: "toggle", target: Str }
OpenModalAction: Dict { type: "open-modal", modal: Str, props: Dict? }
CloseModalAction: Dict { type: "close-modal" }
CustomAction: Dict { type: "custom", handler: Str, args: Dict? }
SequenceAction: Dict { type: "sequence", actions: List<of:ActionConfig> }
```

### VarDef
Variable definition.

```xeto
VarDef: Dict {
  key:         Str
  from:        VarSource?                        // "scope" to pull from parent
  value:       Any?                              // Fixed local value
  default:     Any?                              // Fallback
  type:        VarType?
  options:     List?<of:SelectOption>
  label:       Str?
  placeholder: Str?
  hidden:      Bool? "false"
  urlSync:     Bool? "false"                     // Sync to URL params
  urlKey:      Str?
}

VarSource: Enum { scope }
VarType: Enum { string, number, boolean, date, ref, select, multi-select }
```

---

## Acceptance Criteria

- [ ] All 43 block types have Xeto specs in ont.block
- [ ] All blocks have React renderers
- [ ] All blocks registered in block registry
- [ ] Playground has samples for every block
- [ ] Presets demonstrate all block types
- [ ] Variable interpolation works in all text props
- [ ] Actions execute correctly
- [ ] Conditions show/hide blocks correctly
- [ ] Theme-aware styling (semantic colors)
- [ ] className escape hatch works on all blocks

