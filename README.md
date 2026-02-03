# give-me-style

Build a CSS style guide for your project through guided questions.

## Installation

```bash
claude plugins add getskillsdev/give-me-style
```

## Usage

```
/gsd:give-me-style
```

Walks you through 11 steps to create a comprehensive style guide:

1. **Permission** — Check for existing style-guide directory
2. **Framework** — Detect/choose CSS framework (Tailwind, Bootstrap, vanilla, etc.)
3. **Brand** — Capture company name, identity, audience
4. **Tokens** — Set up semantic CSS variables
5. **Colors** — Define palette (extract from image, or choose)
6. **Grid** — Pick a layout system
7. **Typography** — Select fonts based on tone
8. **Icons** — Choose an icon set
9. **Components** — Define common UI components
10. **Dos/Don'ts** — Capture style rules and anti-patterns
11. **Modern CSS** — Enable cutting-edge features

## Output

Creates:
- `style-guide/` directory with markdown docs and CSS files
- `.claude/commands/style-guide.md` command for querying/extending the guide

## License

MIT
