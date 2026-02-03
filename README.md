# give-me-style

[![CI](https://github.com/getskillsdev/give-me-style/actions/workflows/ci.yml/badge.svg)](https://github.com/getskillsdev/give-me-style/actions/workflows/ci.yml)

Build a CSS style guide for your project through guided questions.

## Why use this?

Starting a new project? Inheriting a codebase with inconsistent styling? This plugin walks you through defining a complete style guide — from framework choice to color palette to component patterns — so Claude understands your design system.

## Features

- Detects existing CSS frameworks (Tailwind, Bootstrap, Open Props, etc.)
- Extracts color palettes from images using ImageMagick
- Creates semantic CSS tokens for colors, typography, and spacing
- Generates component templates with accessibility notes
- Produces a `/style-guide` command for querying and extending

## Install (quit Claude first)

```bash
claude plugin marketplace add getskillsdev/give-me-style
claude plugin install gsd@give-me-style
```

## Usage (in Claude)

```
/gsd:give-me-style
```

Walks you through 11 steps:

1. **Permission** — Check for existing style-guide directory
2. **Framework** — Detect/choose CSS framework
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

## Update (quit Claude first)

```bash
claude plugin marketplace update give-me-style
claude plugin update gsd@give-me-style
```

## Uninstall (quit Claude first)

```bash
claude plugin uninstall gsd@give-me-style
claude plugin marketplace remove give-me-style
```

## Troubleshooting

**Skill not available?**

Restart Claude after installing or updating plugins.

**ImageMagick not found?**

Color extraction requires ImageMagick. Install from https://imagemagick.org/script/download.php

## License

MIT - see [LICENSE.md](./LICENSE.md)

## Disclaimer

Not affiliated with, endorsed by, or sponsored by Anthropic.
