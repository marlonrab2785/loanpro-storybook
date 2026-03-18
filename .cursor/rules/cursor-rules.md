# LoanPro Design System Storybook — Cursor Rules

## Project Overview
This is a single-file HTML storybook for the LoanPro Design System.
It documents components, design tokens, and usage guidelines for designers and developers.

## Stack
- Pure HTML + CSS + Vanilla JavaScript (no frameworks, no build tools, no dependencies)
- Single file: `index.html`
- Google Fonts: Poppins (loaded via CDN)
- All icons are inline SVG — never use external icon libraries or image URLs from Figma (they expire in 7 days)

## Architecture

### Page System
Pages are defined in a `pages` JavaScript object inside `index.html`.
Each page entry looks like this:

```js
'page-id': {
  title: 'Page Title',
  breadcrumb: 'Section Name',
  badge: 'ready', // or 'wip' or 'pending'
  desc: 'Short description shown in the header.',
  sections: [],           // for auto-generated section list
  customContent: `...`    // raw HTML string for full custom pages
}
```

Pages are rendered by `showPage(pageId)`.
Navigation is built from the `pages` object automatically.

### Search
`filterNav()` filters sidebar nav items by checking both the nav label and `CONTENT_INDEX[pageId]` keywords.
Always add a keyword entry to `CONTENT_INDEX` when adding a new page.

### Sidebar
Sidebar uses `.nav-group` > `.nav-item` structure.
Status dots use classes: `status-dot ready` (green), `status-dot wip` (amber), `status-dot pending` (gray).

## Design Tokens (CSS variables)
```css
--bg          /* page background */
--surface     /* card / canvas background */
--border      /* default border color: #D9DBE3 */
--text-primary   /* #12121C */
--text-secondary /* #30323D */
--text-muted     /* #767B93 */
--accent         /* #5233ED (LoanPro indigo) */
--green          /* #22C03C */
--amber          /* #FABC0B */
--red            /* #EE3357 */
--radius         /* 6px */
--font-mono      /* monospace stack */
```

## Component Page Structure
Every component page follows this exact 10-section pattern:
01 Component preview
02 Overview
03 Anatomy
04 Variants & Properties
05 Usage & Best Practices
06 When NOT to use
07 Accessibility
08 Design Tokens
09 Dependencies
10 Examples

Sections use these shared CSS classes:
```
.av-page         → outer wrapper for component pages
.av-section      → one section block
.av-section-header → section index badge + title row
.av-idx          → numbered badge (01, 02...)
.av-sec-title    → section title text
.av-canvas       → content card (white, bordered, rounded)
.av-text-canvas  → canvas with padding:24px 28px
```

## Avatar Component CSS Classes (reference for building new components)
```
.av-avatar-wrap       → 40x40 circle, bg:#F4F4F6, border:#D9DBE3
.av-avatar-icon-inner → centered icon inside avatar (60% size)
.av-status-dot        → 12x12 green dot, bottom-right, white bg padding
.av-avatar-initials   → avatar variant with centered text
.av-combo             → avatar + text layout (flex, gap:12px)
.av-combo-text        → name + subtext column
.av-combo-name        → 12px/500 weight, #12121C
.av-combo-sub         → 12px/400 weight, #767B93
```

## Tokens Table Pattern
```html
<div class="av-tokens-table">
  <div class="av-tokens-header"><span>Token name</span><span>Description</span></div>
  <div class="av-tokens-row"><code>--token-name</code><span>Description · value</span></div>
</div>
```
Token name column uses `grid-template-columns: max-content 1fr` — first column hugs text.

## Do/Don't Pattern
```html
<div class="av-usage-grid">
  <div class="av-usage-card av-usage-do">
    <div class="av-usage-tag av-do-tag">✓ Do</div>
    ...
  </div>
  <div class="av-usage-card av-usage-dont">
    <div class="av-usage-tag av-dont-tag">✗ Don't</div>
    ...
  </div>
</div>
```

## When NOT to use pattern
```html
<div class="av-when-list">
  <div class="av-when-item">
    <div class="av-when-icon"><!-- cancel SVG --></div>
    <div><p class="av-body-bold">Title</p><p class="av-body">Description</p></div>
  </div>
</div>
```

## Typography (Poppins)
```
av-body       → 12px / 400 / #3F414B
av-body-bold  → 12px / 600 / #30323D
av-section-sub → 13px / 600 / #30323D (subsection labels)
```

## Color Palette (LoanPro brand)
```
#12121C  black-100 (primary text, icons)
#30323D  black-90  (headings)
#3F414B  black-80  (body text)
#767B93  black-50  (muted/secondary)
#BEC0CB  black-30
#D9DBE3  black-20  (borders)
#F4F4F6  black-10  (avatar bg, surface)
#5233ED  indigo-100 (primary accent)
#22C03C  green-100  (success, status active)
#EE3357  red-100    (error, destructive)
#FABC0B  yellow-100 (warning)
#F533A3  fuchsia    (anatomy annotation lines)
```

## Critical Rules
- NEVER use Figma asset URLs (https://www.figma.com/api/mcp/asset/...) — they expire in 7 days. Always use inline SVG instead.
- NEVER add external dependencies or CDN libraries beyond Poppins font.
- NEVER use `<form>` tags.
- NEVER use localStorage or sessionStorage.
- All icons must be inline SVG with `viewBox="0 0 24 24"` and `fill="currentColor"` or explicit fill color.
- Status dot is a solid green circle — no ring, no white inner circle. White bg padding via CSS only.
- Anatomy annotation lines use color `#F533A3` (fuchsia), NOT `#FF2D78`.
- Photo-type avatars are represented as a gradient circle with NO silhouette SVG inside.
- Table headers background is always white (#FFFFFF), not gray.

## Adding a New Component Page
1. Add entry to `pages` object with `customContent`
2. Add keywords to `CONTENT_INDEX`
3. Add nav item in sidebar with correct status dot
4. Follow the 10-section structure
5. Use inline SVG for all icons and illustrations — no image dependencies

## File Location
- Main file: `index.html` (root of project folder)
- No other files needed — everything is self-contained
