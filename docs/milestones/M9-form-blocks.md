# M9: Form Blocks

## Goal
Implement form input blocks with variable binding support. Form blocks enable user input and data collection through the block system.

## Deliverables
- [ ] `ui/features/blocks/form/input.tsx` - InputBlock
- [ ] `ui/features/blocks/form/textarea.tsx` - TextareaBlock
- [ ] `ui/features/blocks/form/checkbox.tsx` - CheckboxBlock
- [ ] `ui/features/blocks/form/switch.tsx` - SwitchBlock
- [ ] `ui/features/blocks/form/select.tsx` - SelectBlock
- [ ] `ui/features/blocks/form/radio-group.tsx` - RadioGroupBlock
- [ ] `ui/app/(dev)/test/m9/page.tsx` - Test page

## Implementation Details

### Variable Binding Pattern
All form blocks follow the same pattern for variable binding:

```tsx
function InputRenderer({ block }: { block: InputBlock }) {
  const { vars, setVar } = useBlockContext();
  
  // Read current value from vars if varKey provided
  const value = block.props.varKey
    ? (vars[block.props.varKey] as string) ?? block.props.defaultValue ?? ""
    : block.props.defaultValue ?? "";
  
  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    if (block.props.varKey) {
      setVar(block.props.varKey, e.target.value);
    }
  };
  
  return (
    <Input
      value={value}
      onChange={handleChange}
      placeholder={scope.interpolate(block.props.placeholder ?? "")}
      type={block.props.type ?? "text"}
      disabled={block.props.disabled}
    />
  );
}
```

### Input Types
Map `type` prop to HTML input types:
- `text` → `<input type="text">`
- `email` → `<input type="email">`
- `password` → `<input type="password">`
- `number` → `<input type="number">`
- `search` → `<input type="search">`

### Select Options
Options can come from:
1. Static `options` prop array
2. Data source via variable interpolation

### Radio Group Orientation
Support horizontal and vertical layouts via flex direction.

## Acceptance Criteria
- [ ] Input renders and captures text
- [ ] Input supports all type variants
- [ ] Input binds to variable via varKey
- [ ] Textarea renders multi-line input
- [ ] Textarea respects rows prop
- [ ] Checkbox toggles boolean value
- [ ] Checkbox shows label
- [ ] Switch toggles boolean value
- [ ] Select shows options dropdown
- [ ] Select binds to variable
- [ ] RadioGroup shows all options
- [ ] RadioGroup supports orientation
- [ ] All inputs support disabled state
- [ ] All inputs support placeholder interpolation
- [ ] Variables update in real-time

## Test Cases
1. Form with all input types
2. Variable binding round-trip
3. Disabled states
4. Placeholder interpolation
5. Select with dynamic options
6. RadioGroup horizontal vs vertical

