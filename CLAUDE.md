# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Interactive portfolio site built with Next.js, React, and TypeScript. Features smooth scrolling, custom animations, 3D graphics, and a component-based architecture using shadcn/ui and Radix UI.

## Technology Stack

**Core Framework:**
- Next.js 16.0.3 (App Router)
- React 19.2.0
- TypeScript 5 (strict mode)

**Styling:**
- Tailwind CSS 4.1.9 with `@tailwindcss/postcss`
- CSS custom properties for design tokens
- Dark mode as default

**Animation & Interactive:**
- Framer Motion 12.23.24 (scroll-triggered animations, transitions)
- Three.js 0.181.2 + React Three Fiber 9.4.0 (3D graphics)
- Lenis 1.3.15 (smooth scrolling)

**UI & Components:**
- shadcn/ui (Radix UI primitives + Tailwind)
- Lucide React (icons)
- Class Variance Authority (component variants)

**Forms & Validation:**
- React Hook Form 7.60.0
- Zod 3.25.76 (schema validation)

**Other:**
- Vercel Analytics 1.3.1
- Embla Carousel 8.5.1 (carousel component)
- Recharts 2.15.4 (charts)

## Project Structure

```
app/
  ├── page.tsx              # Home page entry point
  ├── layout.tsx            # Root layout with metadata & fonts
  └── globals.css           # Global styles & design tokens

components/
  ├── navbar.tsx            # Navigation with smooth scroll links
  ├── hero.tsx              # Hero section
  ├── about.tsx             # About/philosophy section
  ├── works.tsx             # Portfolio/works showcase
  ├── tech-marquee.tsx      # Animated tech stack carousel
  ├── footer.tsx            # Footer section
  ├── custom-cursor.tsx     # Custom cursor with hover effects
  ├── sentient-sphere.tsx   # 3D sphere with shaders (Three.js)
  ├── smooth-scroll.tsx     # Lenis wrapper for smooth scrolling
  ├── section-blend.tsx     # Blend/transition section
  └── ui/                   # shadcn/ui components (generated)

lib/
  └── utils.ts              # Utility functions (cn() classname merge)

public/                      # Static assets (SVGs, etc.)

config files:
  ├── tsconfig.json         # TypeScript configuration
  ├── next.config.ts        # Next.js configuration
  ├── eslint.config.mjs     # ESLint rules (flat config)
  ├── postcss.config.mjs    # PostCSS with Tailwind plugin
  └── components.json       # shadcn/ui CLI configuration
```

## Key Development Commands

```bash
npm run dev      # Start dev server (localhost:3000, hot reload)
npm run build    # Production build
npm start        # Run production server
npm run lint     # Run ESLint
```

## Architecture Patterns

**Component Structure:**
- All components are **client components** (marked with `"use client"`)
- Composed in `page.tsx` following a linear, single-page layout
- Stateful components use React hooks (useState, useRef, useEffect)

**Animation Patterns:**
- **Scroll-triggered:** useScroll, useTransform, AnimatePresence from Framer Motion
- **Spring physics:** useSpring for smooth, physics-based motion
- **Custom animations:** CSS keyframes in globals.css (marquee, noise overlay)

**Styling:**
- Utility-first Tailwind CSS with custom design tokens as CSS variables
- Color space: oklch() for modern, perceptually uniform colors
- Icons via Lucide React with `lucide-react` package
- Use `cn()` from `@/lib/utils` to merge conditional Tailwind classes

**3D Graphics:**
- Three.js for complex 3D rendering (e.g., sentient-sphere.tsx)
- Vertex/fragment shaders for dynamic effects
- React Three Fiber provides declarative syntax

**Fonts:**
- Primary: Playfair Display (serif, headings)
- Monospace: Geist Mono (code, labels)
- Loaded via next/font/google for optimization

## Development Guidelines

1. **TypeScript:** Use strict mode. Type all props and state explicitly.

2. **Client Components:** Use "use client" at the top for interactive components. Prefer server components in layout.tsx when possible.

3. **Styling:** Use Tailwind utilities exclusively. Add custom animations to globals.css if needed. Use `cn()` helper for conditional classes.

4. **Framer Motion:** Use for scroll-triggered and transitional animations. Reference Framer Motion docs for scroll-based effects.

5. **3D Components:** Use Three.js directly in client components. Pass three refs through React Three Fiber context.

6. **Forms:** Use React Hook Form + Zod for validation. Example:
   ```tsx
   const form = useForm({ resolver: zodResolver(schema) })
   ```

7. **Data Attributes:** Add `data-cursor-hover` to interactive elements for custom cursor effects.

8. **Accessibility:** Leverage Radix UI primitives from shadcn/ui for semantic HTML and ARIA support.

## Design System

**Colors (CSS Variables - oklch):**
- Background: `oklch(0.145 0 0)` (very dark)
- Foreground: `oklch(0.985 0 0)` (white)
- Accent: `oklch(0.546 0.245 262.881)` (purple-blue)
- Muted: Various grays via okch()

**Typography Scale:**
Defined in Tailwind config via `fontSize` utilities

**Custom Animations (globals.css):**
- `marquee` - Infinite horizontal scroll animation (50s)
- `ping` - Built-in Tailwind pulse effect

## Configuration Notes

- **Aliases:** Path aliases configured in tsconfig.json: `@/*` maps to project root for clean imports
- **shadcn/ui:** Uses "new-york" style, Neutral base color, CSS variables enabled
- **ESLint:** Extends "next/core-web-vitals" and "next/typescript"
- **No Prettier config:** Code formatting not standardized (consider adding one)

## Known Gaps & Recommendations

- **No test framework:** Consider adding Jest or Vitest for component testing
- **No environment variables:** Add `.env.example` template for configuration
- **No CI/CD:** No GitHub Actions or deployment pipeline configured
- **Limited Next.config:** Consider adding image optimization, compression, etc.

## Common Tasks

**Adding a new section:**
1. Create component in `components/SectionName.tsx` with "use client"
2. Add animation patterns using Framer Motion
3. Use Tailwind for styling
4. Import and add to `app/page.tsx` in desired order

**Adding new form:**
1. Define Zod schema for validation
2. Use React Hook Form with zodResolver
3. Build form UI with shadcn/ui form components
4. Submit handling with async functions

**3D Components:**
1. Create component with React Three Fiber Canvas
2. Define Three.js objects (geometries, materials, shaders)
3. Use useFrame for animation updates
4. Wrap in Suspense for async resource loading
