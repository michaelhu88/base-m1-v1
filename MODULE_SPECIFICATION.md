# ERP Module Specification

## Overview

This document defines the required format and structure for TSX module files in the ERP system. Follow these specifications when creating new modules for AI loading.

---

## File Structure Requirements

### Location
- **Page Modules**: Place in `/src/pages/`
- **Reusable Components**: Place in `/src/components/`

### Naming Convention
- Use **PascalCase** for filenames: `ModuleName.tsx`
- Component name must match filename: `const ModuleName = () => {}`

---

## Module Templates

### Template 1: Basic Page Module (Recommended for Simple Modules)

```typescript
const ModuleName = () => {
  return (
    <div className="min-h-screen bg-black text-white flex items-center justify-center">
      <h1 className="text-4xl font-semibold">Module Name Module</h1>
    </div>
  );
};

export default ModuleName;
```

**Use Cases:**
- Simple placeholder modules
- Modules without complex layouts
- Initial module scaffolding

**Required Elements:**
- Arrow function component
- Default export
- Wrapper div with: `min-h-screen bg-black text-white flex items-center justify-center`
- Centered h1 heading

---

### Template 2: Full-Featured Page Module (Recommended for Complex Modules)

```typescript
import { IconName } from 'lucide-react';

const ModuleName = () => {
  return (
    <main className="container mx-auto px-6 py-8">
      <div className="flex flex-col gap-8 items-start">
        {/* Section 1 */}
        <div className="flex flex-col gap-4">
          <h2 className="text-white text-2xl font-semibold">Section Title</h2>
          <div className="bg-gray-900 rounded-xl p-6 border border-gray-800 hover:border-gray-700 transition-colors">
            {/* Content goes here */}
          </div>
        </div>

        {/* Section 2 */}
        <div className="flex flex-col gap-4">
          <h2 className="text-white text-2xl font-semibold">Another Section</h2>
          <div className="bg-gray-900 rounded-xl p-6 border border-gray-800 hover:border-gray-700 transition-colors">
            {/* Content goes here */}
          </div>
        </div>
      </div>
    </main>
  );
};

export default ModuleName;
```

**Use Cases:**
- Dashboard-style modules
- Multi-section layouts
- Production-ready modules

**Required Elements:**
- Semantic `<main>` wrapper
- Container with responsive padding: `container mx-auto px-6 py-8`
- Sectioned layout with gap spacing
- Card components with hover effects
- Optional icon imports from lucide-react

---

### Template 3: Reusable Component with Props

```typescript
import type { LucideIcon } from 'lucide-react';

interface ComponentNameProps {
  title: string;
  icon: LucideIcon;
  value: string;
  // Add additional props as needed
}

const ComponentName = ({ title, icon: Icon, value }: ComponentNameProps) => {
  return (
    <div className="bg-gray-900 rounded-xl p-6 border border-gray-800 hover:border-gray-700 transition-colors">
      {/* Header */}
      <div className="flex items-center gap-3 mb-4">
        <div className="bg-gray-800 p-2 rounded-lg">
          <Icon size={20} className="text-gray-400" />
        </div>
        <div>
          <h3 className="text-white font-semibold">{title}</h3>
        </div>
      </div>

      {/* Content */}
      <div className="text-2xl font-bold text-white">{value}</div>
    </div>
  );
};

export default ComponentName;
```

**Use Cases:**
- Reusable UI components
- Components used across multiple modules
- Components with configurable behavior

**Required Elements:**
- TypeScript interface for props (named `ComponentNameProps`)
- Type imports using `import type`
- Props destructuring in function parameters
- Default export

---

## Design System Requirements

### Color Palette (Tailwind Classes)

**Backgrounds:**
- Primary: `bg-black`
- Secondary: `bg-gray-900`
- Tertiary: `bg-gray-800`
- Accent: `bg-purple-600`

**Text Colors:**
- Primary: `text-white`
- Secondary: `text-gray-400`
- Tertiary: `text-gray-500`
- Accent: `text-purple-600`

**Borders:**
- Default: `border-gray-800`
- Hover: `hover:border-gray-700`

### Typography

**Headings:**
- H1: `text-4xl font-semibold`
- H2: `text-2xl font-semibold`
- H3: `font-semibold`

**Body Text:**
- Default: No classes needed (inherits from parent)
- Small: `text-sm`

### Spacing

**Padding:**
- Small: `p-2`
- Medium: `p-6`
- Large: `p-12`
- Container: `px-6 py-8`

**Gaps:**
- Small: `gap-1`
- Medium: `gap-4`
- Large: `gap-8`

### Borders & Radius

**Border Radius:**
- Default: `rounded-xl`
- Small: `rounded-lg`
- Top only: `rounded-t`

**Borders:**
- Default: `border`
- Specific: `border-gray-800`

### Interactive States

**Hover Effects:**
```typescript
className="hover:border-gray-700 transition-colors"
```

**Standard Transition:**
```typescript
className="transition-colors"
```

---

## Icon Integration

### Icon Library
Use **lucide-react** for all icons (v0.544.0)

### Import Pattern
```typescript
import { IconName } from 'lucide-react';
```

### Common Icon Sizes
- Small: `size={20}`
- Medium: `size={24}`
- Large: `size={48}`

### Icon Color
- Default: `className="text-gray-400"`

### Example Usage
```typescript
import { Plus, User, Settings } from 'lucide-react';

<Plus size={48} className="text-gray-400" />
```

---

## Layout Patterns

### Centering Content
```typescript
<div className="min-h-screen bg-black text-white flex items-center justify-center">
  {/* Centered content */}
</div>
```

### Container Layout
```typescript
<main className="container mx-auto px-6 py-8">
  {/* Responsive container content */}
</main>
```

### Vertical Stack
```typescript
<div className="flex flex-col gap-4">
  {/* Stacked items */}
</div>
```

### Card Component
```typescript
<div className="bg-gray-900 rounded-xl p-6 border border-gray-800 hover:border-gray-700 transition-colors">
  {/* Card content */}
</div>
```

### Grid Layout
```typescript
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  {/* Grid items */}
</div>
```

---

## Module Registration Process

### Step 1: Create Module File
Create your module in `/src/pages/ModuleName.tsx` following the templates above.

### Step 2: Import in App.tsx
Add import statement:
```typescript
import ModuleName from './pages/ModuleName';
```

### Step 3: Add Route
Add route in the Routes component:
```typescript
<Route path="/modulename" element={<ModuleName />} />
```

### Step 4: Update Navigation (Optional)
If the module should appear in the navigation bar, edit `/src/components/Navbar.tsx`:
```typescript
const navItems = [
  // ... existing items
  { name: 'Module Name', path: '/modulename' },
];
```

---

## Code Style Guidelines

### Component Definition
```typescript
// ✅ CORRECT: Arrow function with const
const ModuleName = () => {
  return <div>Content</div>;
};

// ❌ INCORRECT: Function declaration
function ModuleName() {
  return <div>Content</div>;
}
```

### Export Style
```typescript
// ✅ CORRECT: Default export at bottom
const ModuleName = () => { /* ... */ };
export default ModuleName;

// ❌ INCORRECT: Named export
export const ModuleName = () => { /* ... */ };
```

### Comments
```typescript
// ✅ CORRECT: JSX comments
{/* Section heading */}

// ❌ INCORRECT: Regular comments in JSX
// Section heading
```

### Props Destructuring
```typescript
// ✅ CORRECT: Inline destructuring with types
const Component = ({ title, value }: ComponentProps) => {
  return <div>{title}: {value}</div>;
};

// ❌ INCORRECT: Props object
const Component = (props: ComponentProps) => {
  return <div>{props.title}: {props.value}</div>;
};
```

---

## TypeScript Guidelines

### Type Imports
```typescript
// ✅ CORRECT: Use 'import type' for type-only imports
import type { LucideIcon } from 'lucide-react';

// ❌ INCORRECT: Regular import for types
import { LucideIcon } from 'lucide-react';
```

### Interface Naming
```typescript
// ✅ CORRECT: ComponentName + Props suffix
interface MetricCardProps {
  title: string;
  value: number;
}

// ❌ INCORRECT: Generic or unclear names
interface Props {
  title: string;
}
```

### Type Definitions
Place interface definitions immediately before component:
```typescript
interface ModuleNameProps {
  // props here
}

const ModuleName = ({ /* ... */ }: ModuleNameProps) => {
  // component here
};
```

---

## Best Practices

### 1. Styling
- Use **Tailwind CSS** exclusively (no CSS modules or inline styles)
- Follow the design system color palette
- Maintain consistent spacing using gap utilities
- Always include hover states for interactive elements

### 2. Component Structure
- Keep components focused and single-purpose
- Use semantic HTML elements (`<main>`, `<section>`, `<article>`)
- Comment major sections with `{/* Comment */}`
- Organize imports logically (external, then internal)

### 3. Responsive Design
- Use Tailwind responsive prefixes: `sm:`, `md:`, `lg:`, `xl:`
- Mobile-first approach: base styles are for mobile
- Test layouts at multiple breakpoints

### 4. Accessibility
- Use appropriate heading hierarchy (h1 → h2 → h3)
- Include semantic HTML elements
- Ensure sufficient color contrast (built into design system)

### 5. Performance
- Keep components simple and focused
- Avoid unnecessary re-renders
- Use appropriate React patterns (no class components)

---

## Common Patterns

### Empty State with Icon
```typescript
import { Plus } from 'lucide-react';

<div className="bg-gray-900 rounded-xl p-12 border border-gray-800 hover:border-gray-700 transition-colors cursor-pointer">
  <Plus size={48} className="text-gray-400" />
</div>
```

### Section Header
```typescript
<div className="flex flex-col gap-4">
  <h2 className="text-white text-2xl font-semibold">Section Title</h2>
  {/* Section content */}
</div>
```

### Icon with Text
```typescript
<div className="flex items-center gap-3">
  <div className="bg-gray-800 p-2 rounded-lg">
    <Icon size={20} className="text-gray-400" />
  </div>
  <div>
    <h3 className="text-white font-semibold">Title</h3>
    <p className="text-gray-500 text-sm">Subtitle</p>
  </div>
</div>
```

### Dynamic List Rendering
```typescript
{items.map((item, index) => (
  <div key={index} className="bg-gray-900 p-4 rounded-lg">
    {item.name}
  </div>
))}
```

---

## Technology Stack Reference

- **React**: v19.1.1
- **React Router**: v7.9.5
- **TypeScript**: v5.9.3
- **Vite**: v7.1.7 (build tool)
- **Tailwind CSS**: v3.4.17
- **Lucide React**: v0.544.0

---

## Example: Complete Module

```typescript
import { Users, TrendingUp } from 'lucide-react';

const Sales = () => {
  const metrics = [
    { label: 'Total Revenue', value: '$1.2M' },
    { label: 'Active Clients', value: '234' },
    { label: 'Growth Rate', value: '+12%' },
  ];

  return (
    <main className="container mx-auto px-6 py-8">
      <div className="flex flex-col gap-8 items-start">
        {/* Header */}
        <div className="flex items-center gap-3">
          <div className="bg-gray-800 p-3 rounded-lg">
            <TrendingUp size={24} className="text-purple-600" />
          </div>
          <h1 className="text-white text-4xl font-semibold">Sales Module</h1>
        </div>

        {/* Metrics Section */}
        <div className="flex flex-col gap-4 w-full">
          <h2 className="text-white text-2xl font-semibold">Key Metrics</h2>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
            {metrics.map((metric, index) => (
              <div
                key={index}
                className="bg-gray-900 rounded-xl p-6 border border-gray-800 hover:border-gray-700 transition-colors"
              >
                <p className="text-gray-400 text-sm mb-2">{metric.label}</p>
                <p className="text-white text-3xl font-bold">{metric.value}</p>
              </div>
            ))}
          </div>
        </div>

        {/* Clients Section */}
        <div className="flex flex-col gap-4 w-full">
          <h2 className="text-white text-2xl font-semibold">Recent Clients</h2>
          <div className="bg-gray-900 rounded-xl p-6 border border-gray-800 hover:border-gray-700 transition-colors">
            <div className="flex items-center gap-3">
              <Users size={20} className="text-gray-400" />
              <span className="text-white">Client list coming soon...</span>
            </div>
          </div>
        </div>
      </div>
    </main>
  );
};

export default Sales;
```

---

## Validation Checklist

Before submitting a module for AI loading, verify:

- [ ] File is in `/src/pages/` directory
- [ ] Filename uses PascalCase: `ModuleName.tsx`
- [ ] Component uses arrow function syntax
- [ ] Component has default export
- [ ] All Tailwind classes follow design system
- [ ] Icons imported from lucide-react
- [ ] TypeScript interfaces defined (if using props)
- [ ] Comments added for major sections
- [ ] Responsive design implemented
- [ ] Hover states on interactive elements
- [ ] No inline styles or CSS modules
- [ ] Code follows formatting guidelines

---

## Troubleshooting

### Module Not Appearing
1. Check import in `/src/App.tsx`
2. Verify route is added to `<Routes>` component
3. Ensure path doesn't conflict with existing routes

### Styling Issues
1. Verify Tailwind classes are spelled correctly
2. Check that color palette matches design system
3. Ensure parent containers have proper layout classes

### TypeScript Errors
1. Check interface naming convention
2. Verify all props are typed
3. Use `import type` for type-only imports

### Build Errors
1. Run `npm run build` to check for errors
2. Verify all imports resolve correctly
3. Check for unused variables or imports

---

## Quick Reference

**Minimal Module:**
```typescript
const Name = () => (
  <div className="min-h-screen bg-black text-white flex items-center justify-center">
    <h1 className="text-4xl font-semibold">Name Module</h1>
  </div>
);
export default Name;
```

**Registration:**
```typescript
// In App.tsx
import Name from './pages/Name';
<Route path="/name" element={<Name />} />
```

**Card:**
```typescript
<div className="bg-gray-900 rounded-xl p-6 border border-gray-800 hover:border-gray-700 transition-colors">
  {/* content */}
</div>
```

**Icon:**
```typescript
import { Icon } from 'lucide-react';
<Icon size={20} className="text-gray-400" />
```
