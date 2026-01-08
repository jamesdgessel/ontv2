# Feature: Branding System

## Overview
The Branding System enables white-label customization of Jammie v2, allowing different visual identities (colors, typography, assets) per deployment or workspace. All branding configuration is defined in Xeto and applied at runtime through CSS variables.

## 1. Purpose
- **Multi-tenant support**: Different organizations get their own look and feel
- **Theme switching**: Light/dark modes with semantic color tokens
- **Runtime theming**: Switch brands without rebuild
- **Consistency**: Single source of truth for all styling tokens

## 2. Core Concepts

### 2.1 Color System

#### Semantic Colors
All UI components use semantic color tokens, never hardcoded values.

| Token | Usage |
|-------|-------|
| `background` | Page/section backgrounds |
| `foreground` | Primary text |
| `card` | Card/panel backgrounds |
| `cardForeground` | Text on cards |
| `popover` | Popover/dropdown backgrounds |
| `popoverForeground` | Text in popovers |
| `primary` | Primary buttons, accents |
| `primaryForeground` | Text on primary backgrounds |
| `secondary` | Secondary buttons |
| `secondaryForeground` | Text on secondary backgrounds |
| `muted` | Subtle backgrounds |
| `mutedForeground` | Secondary text |
| `accent` | Accent backgrounds |
| `accentForeground` | Text on accent |
| `destructive` | Error/danger states |
| `destructiveForeground` | Text on destructive |
| `border` | Standard borders |
| `input` | Form input borders |
| `ring` | Focus rings |

#### Color Shades
Custom palettes support full shade ranges (50-950):

```xeto
// ont.branding::ColorShades
ColorShades: Dict {
  50:  Str
  100: Str
  200: Str
  300: Str
  400: Str
  500: Str
  600: Str
  700: Str
  800: Str
  900: Str
  950: Str
}
```

### 2.2 Typography

```xeto
// ont.branding::FontConfig
FontConfig: Dict {
  family:   Str       // Font family name
  weights:  List<of:Int>  // Available weights [400, 500, 600, 700]
  fallback: Str?      // Fallback stack
}

// ont.branding::TypographyConfig
TypographyConfig: Dict {
  heading: FontConfig  // Headings font
  body:    FontConfig  // Body text font  
  mono:    FontConfig  // Code/monospace font
}
```

### 2.3 Assets

```xeto
// ont.branding::LogoConfig
LogoConfig: Dict {
  primary: Str   // Full logo URL/path
  icon:    Str?  // Icon-only logo for compact displays
  light:   Str?  // Light variant for dark backgrounds
  dark:    Str?  // Dark variant for light backgrounds
  alt:     Str   // Alt text
}

// ont.branding::AssetConfig
AssetConfig: Dict {
  logo:    LogoConfig
  favicon: Str?
  ogImage: Str?  // OpenGraph image
}
```

### 2.4 Component Customization

```xeto
// ont.branding::ComponentConfig
ComponentConfig: Dict {
  radius:  Enum<of:["none", "sm", "md", "lg", "full"]>? "md"  // Border radius scale
  shadows: Enum<of:["none", "sm", "md", "lg"]>? "sm"         // Shadow intensity
}
```

## 3. Xeto Spec

```xeto
// ont.branding::BrandingConfig
BrandingConfig: OntEntity {
  brandingConfig                                 // Marker
  dis:         Str                               // Display name (e.g., "Acme Corp")
  description: Str?                              // Brand description
  
  // Colors
  colorsLight: SemanticColors                    // Light theme colors
  colorsDark:  SemanticColors                    // Dark theme colors
  palette:     Dict?<of:ColorShades>             // Custom color palettes
  
  // Typography
  typography: TypographyConfig
  
  // Assets
  assets: AssetConfig
  
  // Component styling
  components: ComponentConfig?
  
  // Custom CSS variables
  cssVariables: Dict?<of:Str>
  
  // Audit
  createdAt: DateTime?
  updatedAt: DateTime?
}

// ont.branding::SemanticColors
SemanticColors: Dict {
  background:           Str
  foreground:           Str
  card:                 Str
  cardForeground:       Str
  popover:              Str
  popoverForeground:    Str
  primary:              Str
  primaryForeground:    Str
  secondary:            Str
  secondaryForeground:  Str
  muted:                Str
  mutedForeground:      Str
  accent:               Str
  accentForeground:     Str
  destructive:          Str
  destructiveForeground: Str
  border:               Str
  input:                Str
  ring:                 Str
}
```

## 4. Implementation

### 4.1 Branding Context

```tsx
// React context for branding
type BrandingContextValue = {
  config: BrandingConfig;
  theme: "light" | "dark" | "system";
  setTheme: (theme: "light" | "dark" | "system") => void;
  setBrand: (brandId: string) => void;
  colors: SemanticColors;  // Current theme's colors
  getCssVar: (name: string) => string;
};
```

### 4.2 CSS Variable Injection

Branding config is converted to CSS variables at runtime:

```css
:root {
  --background: 0 0% 100%;
  --foreground: 222.2 84% 4.9%;
  --card: 0 0% 100%;
  --card-foreground: 222.2 84% 4.9%;
  --primary: 222.2 47.4% 11.2%;
  --primary-foreground: 210 40% 98%;
  /* ... */
}

.dark {
  --background: 222.2 84% 4.9%;
  --foreground: 210 40% 98%;
  /* ... */
}
```

### 4.3 Theme Switching

- System preference detection via `prefers-color-scheme`
- Manual override stored in localStorage
- SSR-safe with no flash of wrong theme

## 5. Pre-built Brands

### Default Brand
Clean, neutral styling based on shadcn/ui defaults.

### Example Custom Brands
- **Ocean**: Blue/teal palette, modern feel
- **Sunset**: Warm orange/amber tones
- **Corporate**: Conservative, professional styling

## 6. Usage

### In Tailwind Classes
```tsx
// Always use semantic colors
<div className="bg-background text-foreground" />
<button className="bg-primary text-primary-foreground hover:bg-primary/90" />
<span className="text-muted-foreground" />
```

### In Components
```tsx
function MyComponent() {
  const { colors, theme, setTheme } = useBranding();
  
  return (
    <button onClick={() => setTheme(theme === "dark" ? "light" : "dark")}>
      Toggle Theme
    </button>
  );
}
```

## 7. Anti-Patterns

```tsx
// BAD - hardcoded colors
<div className="bg-zinc-950 text-zinc-100" />
<button className="bg-blue-600 hover:bg-blue-500" />

// GOOD - semantic tokens
<div className="bg-background text-foreground" />
<button className="bg-primary hover:bg-primary/90" />
```

## 8. Workspace Association

Workspaces can optionally reference a BrandingConfig:

```xeto
Workspace: OntEntity {
  // ...
  brandingRef: Ref?<of:BrandingConfig>  // Optional custom branding
}
```

When a workspace has custom branding, it overrides the default for users in that workspace.

## 9. API

### Endpoints
```
GET  /api/v2/branding                    # List all brands
GET  /api/v2/branding/:id                # Get brand config
POST /api/v2/branding                    # Create brand
PUT  /api/v2/branding/:id                # Update brand
DELETE /api/v2/branding/:id              # Delete brand
```

### Response Format
Returns Xeto instance as JSON with resolved CSS variable values.

## 10. Acceptance Criteria

- [ ] BrandingConfig Xeto spec defined and compiled
- [ ] CSS variables generated from branding config
- [ ] Light/dark theme switching works
- [ ] System preference respected
- [ ] No flash of wrong theme on load
- [ ] Workspace-specific branding supported
- [ ] Pre-built brand configs available
- [ ] Branding context accessible in all components

