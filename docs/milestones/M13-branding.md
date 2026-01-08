# M13: Branding System

## Goal
Implement the Branding System that enables white-label customization with themes, colors, typography, and assets. Support workspace-specific branding.

## Deliverables
- [ ] `skyspark/src/xeto/ont.branding/branding.xeto` - BrandingConfig spec
- [ ] `ui/lib/branding/types.ts` - TypeScript types
- [ ] `ui/lib/branding/context.tsx` - BrandingContext
- [ ] `ui/lib/branding/loader.ts` - Brand config loader
- [ ] `ui/lib/branding/css-generator.ts` - CSS variable generator
- [ ] `ui/lib/branding/presets/default.ts` - Default brand
- [ ] `ui/lib/branding/presets/ocean.ts` - Ocean brand
- [ ] `ui/app/api/v2/branding/route.ts` - Brand API
- [ ] `ui/app/(dev)/test/m13/page.tsx` - Test page

## Implementation Details

### CSS Variable Generation

```typescript
function generateCssVariables(colors: SemanticColors): string {
  return Object.entries(colors)
    .map(([key, value]) => {
      // Convert camelCase to kebab-case
      const cssKey = key.replace(/([A-Z])/g, "-$1").toLowerCase();
      // Convert hex to HSL format for Tailwind
      const hsl = hexToHsl(value);
      return `--${cssKey}: ${hsl.h} ${hsl.s}% ${hsl.l}%;`;
    })
    .join("\n");
}
```

### BrandingContext

```tsx
const BrandingContext = createContext<BrandingContextValue | null>(null);

export function BrandingProvider({ 
  children,
  defaultBrandId = "default"
}: { 
  children: React.ReactNode;
  defaultBrandId?: string;
}) {
  const [brandId, setBrandId] = useState(defaultBrandId);
  const [theme, setTheme] = useState<"light" | "dark" | "system">("system");
  
  const config = useBrandConfig(brandId);
  
  // Inject CSS variables
  useEffect(() => {
    const resolvedTheme = theme === "system" 
      ? window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light"
      : theme;
    
    const colors = resolvedTheme === "dark" ? config.colors.dark : config.colors.light;
    const cssVars = generateCssVariables(colors);
    
    document.documentElement.style.cssText = cssVars;
    document.documentElement.classList.toggle("dark", resolvedTheme === "dark");
  }, [config, theme]);
  
  return (
    <BrandingContext.Provider value={{
      config,
      theme,
      setTheme,
      setBrand: setBrandId,
      colors: resolvedColors,
      getCssVar: (name) => getComputedStyle(document.documentElement).getPropertyValue(`--${name}`),
    }}>
      {children}
    </BrandingContext.Provider>
  );
}
```

### Theme Persistence

```typescript
// Save theme preference
const setTheme = (newTheme: Theme) => {
  localStorage.setItem("theme", newTheme);
  _setTheme(newTheme);
};

// Load on mount (SSR-safe)
useEffect(() => {
  const saved = localStorage.getItem("theme") as Theme | null;
  if (saved) setTheme(saved);
}, []);
```

### Workspace Branding

```typescript
// Load workspace-specific branding
async function loadWorkspaceBranding(workspaceId: string): Promise<BrandingConfig | null> {
  const workspace = await skyspark.readById(workspaceId);
  if (workspace.brandingRef) {
    return await skyspark.readById(workspace.brandingRef);
  }
  return null;
}
```

## Acceptance Criteria
- [ ] BrandingConfig Xeto spec defined
- [ ] Default brand preset works
- [ ] Custom brand presets (ocean, etc.)
- [ ] CSS variables generated from colors
- [ ] Light/dark theme switching
- [ ] System preference detection
- [ ] No flash of wrong theme on load
- [ ] Theme persists across sessions
- [ ] Workspace-specific branding loads
- [ ] BrandingContext accessible everywhere
- [ ] Typography config applied
- [ ] Component radius/shadow config works
- [ ] API supports brand CRUD

## Test Cases
1. Default brand renders correctly
2. Switch between light/dark themes
3. System preference respected
4. Custom brand with different colors
5. Workspace overrides default brand
6. Theme persists after refresh
7. No flash on initial load

