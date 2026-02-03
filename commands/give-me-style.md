---
allowed-tools: Read, Glob, Write, Edit, AskUserQuestion, WebFetch, Bash
---

# /gsd:give-me-style

Build a CSS style guide for your project through guided questions.

## Flow

### Step 1: Permission

First, check if `style-guide/` directory already exists using Glob.

**If exists:** Ask: "Looks like you already have a `style-guide/` directory. Would you like to enhance it? I can add missing sections without overwriting your existing files."

- If yes → Continue to Step 2, but skip creating files that already exist
- If no → Stop here

**If doesn't exist:** Ask: "Can I create a `style-guide/` directory and `/style-guide` command in this project? (y/n)"

If no, stop here.

### Step 2: Framework choice

Scan project for existing setup:
- Check `package.json` (if exists) for `tailwindcss`, `open-props`, `bootstrap`, `bulma`, `unocss`, `@picocss/pico`
- Check for `tailwind.config.*`, `postcss.config.*`, `uno.config.*`
- Check existing CSS files for framework imports (`@tailwind`, `@import "open-props"`, etc.)

**No package.json?** Skip dependency check, rely on config files and CSS imports only. Non-Node projects (Rails, Django, static sites) still work.

**Report what you found explicitly:**

```
I found:
- tailwindcss in package.json ✓
- tailwind.config.js ✗ (not found)
- No Tailwind imports in CSS files

This looks like Tailwind is installed but not configured.
```

Then ask based on findings:

- **Fully configured** (package + config + imports): "You're using {framework}. Want to build on that, or start fresh?"
- **Partially set up** (package only, or config only): "I see {framework} is installed but not fully configured. Want to: 1) Set it up now, 2) Use something else, 3) Go vanilla"
- **Multiple frameworks**: "I found both {a} and {b}. Which are you actively using?"
- **Nothing found**: "No CSS framework detected. What do you want to use?"

Options (by popularity):
- **Tailwind** - Utility-first framework
- **Bootstrap** - Component framework with utility classes
- **Bulma** - Flexbox-based component framework
- **Open Props** - CSS custom properties library with design tokens
- **UnoCSS** - Atomic CSS engine (Tailwind-compatible, more flexible)
- **Pico CSS** - Classless, semantic HTML focused
- **Vanilla CSS** - No framework, just custom properties

### Step 3: Brand context

**Step 3a:** Ask: "What is the company or brand name?"

Save to top of `style-guide/index.md` as the heading.

**Step 3b:** Ask: "Do you have any existing documentation or a public website URL you can share before I make suggestions?"

If provided, fetch/read and note key design elements (colors, fonts, tone) in `style-guide/brand.md`.

**Step 3c:** Ask: "Tell me about the brand identity — company, product, goals. Who is the audience?"

Save to `style-guide/brand.md` with their answer.

### Step 4: Semantic tokens

**Step 4a:** Ask: "Would you like to use semantic tokens (CSS variables) to reduce duplication and enable theming?"

Pitch:
- Single source of truth - change `--brand` once, updates everywhere
- Meaningful names - `--text-1` is clearer than `#374151`
- Easy theming - swap tokens for dark mode
- Works with Tailwind - reference CSS vars in `tailwind.config.js`

If no → skip to Step 5

**Step 4b:** If yes, ask: "What do you want to tokenize?"

Options:
- **Colors** - brand, text, surfaces
- **Layout** - sizes, spacing, gaps
- **Typography** - font sizes, weights, line heights
- **All** - colors, layout, and typography

### Step 5: Color palette

**Step 5a:** Ask: "Would you like me to help define a suitable color palette, or do you have color guidance already? If you have a pic with colors you like, paste the image or URL here and I'll extract a palette from it."

Options:
- **I have colors** — User provides hex/RGB values, proceed to 5b
- **Extract from image** — User provides image/URL, extract dominant colors (see 5a-extract below), save palette to `style-guide/colors.md`, then ask 5b
- **Help me choose** — Based on brand identity from Step 3, suggest a palette (e.g., "For a fintech targeting professionals, I'd suggest..."), confirm, then ask 5b

**Step 5a-extract: Image palette extraction**

If user chooses "Extract from image":

1. Check if ImageMagick is installed:
   ```bash
   command -v magick >/dev/null 2>&1
   ```

2. **If not installed**, ask: "I need ImageMagick to extract colors. Please install it for your system and try again."
   - Point to https://imagemagick.org/script/download.php if they need help

3. **If installed** (or after installation), extract colors:
   ```bash
   magick "$IMAGE" -colors 6 -unique-colors -depth 8 txt: | tail -n +2 | awk '{print $3}' | sed 's/FF$//'
   ```

4. Present extracted hex colors to user for confirmation before saving

**Step 5b:** Ask: "How do you want to define colors in CSS?"

Options:
- **HSL values** - Store as `--brand: 220 80% 50%` for opacity manipulation: `hsl(var(--brand) / 0.5)`
- **Hex/named** - Simple hex or named colors: `--brand: #3b82f6`
- **color-mix()** - Derive tints/shades from base: `color-mix(in oklch, var(--brand), white 30%)`

### Step 6: Grid layout

Ask: "Would you like to use a consistent grid system? Paste the URL of a website you like and I'll try to determine the grid used, or pick one:"

Options:
- **12-column** — Most flexible, Bootstrap-style (subdivides into 2, 3, 4, 6)
- **4-column** — Common for dashboards, e-commerce product grids
- **3-column** — Content-focused, blog layouts
- **2-column** — Sidebar + main content (docs, apps)
- **Auto-fit** — CSS Grid `auto-fit`/`auto-fill`, responsive without breakpoints
- **None** — No grid system, handle layout case-by-case

If user provides URL, analyze the layout and suggest the closest match.

Save grid choice and any extracted details to `style-guide/layout.md`.

### Step 7: Typography

**Step 7a:** Ask: "Can I help you select some fonts? What is the tone of the website?"

Options based on tone:
- **Professional/Corporate** — Clean sans-serifs (Inter, IBM Plex Sans)
- **Creative/Artistic** — Distinctive display fonts, serif + sans pairings
- **Technical/Developer** — Monospace-friendly, clear hierarchy (JetBrains Mono, Fira Code)
- **Friendly/Approachable** — Rounded sans-serifs (Nunito, Poppins)
- **Editorial/Publishing** — Strong serifs (Playfair Display, Lora)

**Step 7b:** Ask: "Would you like me to open a font pairing site so you can experiment?"

Offer:
- **Typewolf** — Curated font recommendations and pairings
- **Fontpair** — Free Google Font pairings
- **Skip** — I'll suggest based on tone

If user picks a site, open it in their browser:
- **macOS**: `open "https://www.typewolf.com"` or `open "https://fontpair.co"`
- **Linux**: `xdg-open "https://www.typewolf.com"` or `xdg-open "https://fontpair.co"`
- **Windows**: `start "https://www.typewolf.com"` or `start "https://fontpair.co"`

If user explores a site and picks fonts, save to `style-guide/typography.md` with:
- Heading font
- Body font
- Monospace font (if needed)
- Font source (Google Fonts, system, self-hosted)

### Step 8: Icons

Ask: "Do you have an icon set in mind? I can open any of these sites for you to browse."

Options:
- **Lucide** — Clean, consistent strokes. Fork of Feather, actively maintained (lucide.dev)
- **Heroicons** — By Tailwind team. Outline + solid variants (heroicons.com)
- **Phosphor** — Flexible weights (thin to bold). Large library (phosphoricons.com)
- **Tabler** — 4,500+ icons, consistent 2px stroke (tabler.io/icons)
- **Font Awesome** — The classic. Huge library, some paid (fontawesome.com)
- **Browse first** — Open one or more sites to compare
- **None/Later** — Skip for now

If user wants to browse, open the requested site(s):
- **macOS**: `open "https://lucide.dev"`
- **Linux**: `xdg-open "https://lucide.dev"`
- **Windows**: `start "https://lucide.dev"`

Save choice to `style-guide/icons.md` with:
- Icon set name
- Preferred style (outline/solid/both)
- Installation method (CDN, npm, copy SVGs)

### Step 9: Components

Ask: "Would you like help defining the HTML & CSS structure for common web components? Pick the ones you'll need:"

Options (multi-select):
- **Buttons** — Primary, secondary, ghost, sizes, loading states
- **Forms** — Inputs, labels, selects, checkboxes, validation states
- **Cards** — Content containers with header, body, footer
- **Navigation** — Navbar, sidebar, breadcrumbs, mobile menu
- **Modals** — Dialog overlays, confirm dialogs
- **Alerts** — Notifications, toasts, banners
- **Tables** — Data tables, sortable headers, responsive
- **Tabs** — Tab navigation, content panels
- **Accordion** — Collapsible sections
- **Badges** — Tags, labels, status indicators
- **None** — Skip, I'll define as needed

For each selected component, save a starter structure to `style-guide/components/{name}.md` with:
- HTML structure
- CSS classes
- Variants (sizes, states)
- Accessibility notes

### Step 10: Dos and Don'ts

Ask: "Shall we add a dos and don'ts section? This captures style rules and anti-patterns to keep the codebase consistent."

If yes, ask: "What patterns do you want to encourage or discourage?"

Examples to prompt:
- "Always use semantic HTML over divs"
- "Never use inline styles"
- "Prefer CSS Grid over flexbox for page layouts"
- "Avoid !important"
- "Use rem for font sizes, px for borders"

Save to `style-guide/dos-and-donts.md` with:
- Do: {pattern}
- Don't: {anti-pattern}

This file can grow over time via `/style-guide add rule`.

### Step 11: Modern CSS features

Ask: "Use cutting-edge CSS features?"

Options:
- **Yes** - Use `:has()`, CSS nesting, `@layer`, container queries
- **Conservative** - Stick to widely-supported features only

## Output

Based on answers, generate:

### 1. The command: `.claude/commands/style-guide.md`

```markdown
---
allowed-tools: Read, Glob, Write, Edit
---
# /style-guide

Query and extend the project style guide.

## Usage

- `/style-guide` — show overview
- `/style-guide ls` — list all topics
- `/style-guide {topic}` — read a specific topic
- `/style-guide add {type} {name}` — add a new token or component

## Examples

- `/style-guide add color success` — add success color token
- `/style-guide add component button` — add button component styles
- `/style-guide add spacing section` — add section spacing token
- `/style-guide add rule "Use gap instead of margin for spacing"` — add a do/don't rule

## Instructions

1. Find `style-guide/index.md` in the project
2. Route by argument:
   - No arg: show index overview
   - `ls`: list topics from the index
   - Topic name: find and read that topic file
   - `add {type} {name}`: add to appropriate file (tokens.css or components.css), update index.md
```

### 2. The content: `style-guide/`

#### File structure

```
style-guide/
├── index.md           # Overview, philosophy, references table
├── tokens.md          # Semantic naming conventions
├── colors.md          # Palette, HSL patterns, color-mix()
├── layout.md          # Grid system, containers
├── typography.md      # Font choices, scale
├── icons.md           # Icon set, usage
├── modern-css.md      # :has(), nesting, @layer (if enabled)
├── dos-and-donts.md   # Patterns and anti-patterns
├── tokens.css         # CSS custom properties
├── base.css           # Element defaults using tokens
└── components.css     # Reusable component styles (grows over time)
```

#### Template: `style-guide/index.md`

```markdown
# {Brand Name} Style Guide

## Philosophy

### Problems with Typical CSS Workflows

- {Problem 1 based on their context}
- {Problem 2}
- {Problem 3}

### Our Approach

- **{Principle 1}** - {explanation}
- **{Principle 2}** - {explanation}
- **{Principle 3}** - {explanation}

## {Framework}

We use [{Framework}]({url}) for {reason}.

{Brief code example showing framework usage}

## Utility Classes

**Useful utilities** (earn their keep):

```css
/* Accessibility */
.sr-only { ... }

/* State toggles */
.hide { display: none; }
```

**Avoid** (creates classitis):
- {anti-pattern from dos-and-donts}

## Patterns

- {Pattern from dos-and-donts}
- {Pattern}

## Anti-patterns

- {Anti-pattern}
- {Anti-pattern}

## References

| Topic | File |
|-------|------|
| Semantic naming | `tokens.md` |
| HSL, color-mix, gradients | `colors.md` |
| Grid system | `layout.md` |
| Font choices | `typography.md` |
| Icon set | `icons.md` |
| Modern CSS features | `modern-css.md` |
```

#### Template: Topic files (e.g., `colors.md`)

Topic files are practical guides with code examples, not just decision records.

```markdown
# {Topic}

{One-line description of what this covers.}

## {Technique/Pattern}

{Explanation of why/when to use this.}

```css
/* Example with comments */
:root {
  --brand: var(--blue-7);
  --text-1: var(--gray-9);    /* headings */
  --text-2: var(--gray-7);    /* body */
}
```

## When to Use

| Pattern | Simple Site | Blog | App |
|---------|-------------|------|-----|
| `--brand` only | Yes | Yes | Yes |
| Full token system | Overkill | Maybe | Yes |
```

### Example output (HSL tokens + Modern CSS):

```css
/* tokens.css */
:root {
  /* HSL values only (no hsl wrapper) - enables opacity */
  --brand: 220 80% 50%;
  --text-1: 220 10% 10%;
  --text-2: 220 10% 40%;
  --surface-1: 220 20% 98%;
  --surface-2: 220 20% 95%;
}

/* base.css */
body {
  background: hsl(var(--surface-1));
  color: hsl(var(--text-2));
}

h1, h2, h3 {
  color: hsl(var(--text-1));
}

a {
  color: hsl(var(--brand));

  &:hover {
    color: hsl(var(--brand) / 0.8);
  }
}
```

## Execution

1. Follow **Flow** steps 1-11 in order
2. After each answer, save to the appropriate file and update `style-guide/index.md` References table
3. After Step 11, generate CSS files using **Output** templates
4. Summarize what was created and how to use `/style-guide`

### Step -> File mapping

| Step | File |
|------|------|
| 2. Framework | `framework.md` |
| 3. Brand | `brand.md` + index.md heading |
| 4. Tokens | `tokens.md` |
| 5. Colors | `colors.md` |
| 6. Grid | `layout.md` |
| 7. Typography | `typography.md` |
| 8. Icons | `icons.md` |
| 9. Components | `components/{name}.md` |
| 10. Dos/Don'ts | `dos-and-donts.md` |
| 11. Modern CSS | `modern-css.md` |
