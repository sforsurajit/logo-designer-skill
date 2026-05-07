# Logo Designer — Claude Code Skill

A Claude Code skill that turns a conversation into a complete logo — from blank canvas to production-ready SVG and PNG files, all inside your terminal.

Instead of jumping straight into generating random designs, it first **interviews you** to understand your brand, then produces **3–5 distinct SVG concepts in parallel**, lets you pick a direction, and iterates until you're happy. Final export gives you PNG files at every standard size (16px → 2048px).

---

## Why this skill exists

Most AI logo tools either dump a single generic result or require you to describe everything upfront with no guidance. This skill works more like a real designer:

1. It asks the right questions first (format, style, colors) — and skips questions it can already answer from your project files
2. It generates multiple meaningfully different concepts, not minor variations of the same idea
3. It shows them side-by-side in a browser preview with a dark/light toggle, so you can see how the logo looks on both backgrounds
4. It checks favicon legibility (32px, 16px) automatically — because a logo that disappears at small sizes is useless
5. It iterates on your feedback and exports a complete set of production files when you're done

---

## What it produces

```
logos/
├── concepts/          # 3–5 initial SVG concepts
├── iterations/        # Your refinements
├── preview.html       # Side-by-side browser preview (dark/light mode)
└── export/
    ├── logo.svg
    ├── logo-16.png
    ├── logo-32.png
    ├── logo-48.png
    ├── logo-192.png
    ├── logo-512.png
    ├── logo-1024.png
    └── logo-2048.png
```

---

## Installation

```bash
git clone https://github.com/sforsurajit/logo-designer-skill
cp -r logo-designer-skill/logo-designer ~/.claude/skills/
```

On Windows:
```powershell
git clone https://github.com/sforsurajit/logo-designer-skill
xcopy /E /I logo-designer-skill\logo-designer "$env:USERPROFILE\.claude\skills\logo-designer"
```

---

## How to use

Just ask Claude naturally:

- `"Create a logo for my app"`
- `"Design a logo for my startup called NovaBit"`
- `"Make me a wordmark for my portfolio"`
- `"I need a favicon for my project"`

If you point Claude to an existing project, it will read your `README`, `package.json`, and CSS files first to extract colors and design language — so it won't ask things it can already figure out.

---

## Workflow

| Phase | What happens |
|-------|-------------|
| **Interview** | Claude asks about format (icon/wordmark/combo), style, and colors |
| **Explore** | 3–5 distinct SVG concepts generated in parallel, shown in `preview.html` |
| **Refine** | Pick a concept, give feedback, iterate — Claude regenerates the preview after each change |
| **Export** | Say "this is the one" → PNG files at all standard sizes are generated |
| **Repo integration** *(optional)* | Claude can commit the logo to your project repo and open a PR |

---

## Requirements

- [Claude Code](https://claude.ai/code) with the skill installed
- For PNG export: one of `resvg` (`npm install -g @aspect-build/resvg`), Inkscape, or librsvg

---

## License

MIT
