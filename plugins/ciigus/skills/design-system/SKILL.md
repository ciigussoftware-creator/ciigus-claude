---
name: design-system
description: Use when styling UI, choosing colours, fonts or spacing, turning a Figma design into code, or making screens responsive. Ciigus design tokens and UI rules.
---

# Ciigus design system

Owner: Ashen · Backup: open

## Design tokens
Each project sets its brand values in `apps/web/styles/tokens.css`. Always use the tokens, never raw values.

```css
:root {
  --color-primary: /* brand colour */;
  --color-primary-foreground: /* text on primary */;
  --color-background: /* page background */;
  --color-foreground: /* main text */;
  --color-muted: /* secondary text */;
  --color-border: /* lines and borders */;
  --color-danger: /* errors */;
  --color-success: /* success */;
  --radius: 8px;
}
```

## Spacing and type
- Spacing steps: 4, 8, 12, 16, 24, 32, 48, 64 px (Tailwind 1, 2, 3, 4, 6, 8, 12, 16)
- Body text 16px, small text 14px, never below 12px
- One font family for headings and one for body at most

## Screen sizes
- Design mobile first, starting at 360px wide
- Breakpoints: 640px (sm), 768px (md), 1024px (lg), 1280px (xl)
- Tap targets at least 44 x 44 px

## From Figma to code
1. Use the Figma frame's spacing and sizes, rounded to the nearest spacing step
2. Map every Figma colour to a token; if it has none, ask the designer before adding one
3. Reuse existing components when the Figma component matches one

## Always
- Keep text contrast at WCAG AA (4.5:1 for body text)
- Give every interactive element a visible focus state

## Never
- Hard-code hex colours or pixel font sizes in components
- Add a new colour or font without the design owner's approval

## Restaurant sites
- Menu prices align right and use the same currency format everywhere
- Menu photos are cropped to one ratio per page
- Opening hours, phone and location are reachable in one tap from the home page
