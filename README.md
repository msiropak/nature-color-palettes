# Nature Color Palettes

A reusable AI agent skill (`SKILL.md`) and WCAG-verified color token library built from **nature- and fruit-inspired 4-color combinations** (`Skin / Flesh / Interior / Pit or Leaves`) plus scientific mineral/botanical palettes.

## What's Inside

- `SKILL.md` — Instructions for AI coding agents (Antigravity, Claude Code, Cursor, Codex, etc.) to pick, apply, and contrast-check 4-role nature palettes.
- `data/palettes.json` — 24 structured palettes (12 fruit, 3 scientific/mineral, 3 botanical, 2 coastal, and 4 dark-mode nature palettes) with both original swatches and WCAG AA-verified UI tokens (`bg`, `surface`, `ink`, `muted`, `accent`, `accent_ink`, `highlight`).
- `references/palettes.md` — Quick reference catalog and bright-accent usage guidance.
- `scripts/check_contrast.py` — Zero-dependency Python script to validate WCAG 2.1 contrast ratios and export CSS variables or Tailwind v4 `@theme` blocks.

## Palettes Included (24)

- **Fruit Palettes (12):** Blueberry, Kiwi, Pomegranate, Mango, Dragonfruit, Peach, Passionfruit, Lemon, Grape, Strawberry, Avocado, Blood Orange
- **Scientific & Mineral Palettes (3):** Azurite & Quartz, Malachite & Marble, Cinnabar & Limestone
- **Botanical Palettes (3):** Eucalyptus & Bark, Matcha & Rice Paper, Lavender & Chalk
- **Coastal Palettes (2):** Kelp & Seafoam, Coral & Sand
- **Dark-Mode Nature Palettes (4):** Obsidian & Amber, Midnight Pine, Volcanic Basalt, Deep Indigo & Mist

## Installation

### Antigravity (Global Skill)
Copy this folder into your global skills directory:
```text
~/.gemini/config/skills/nature-color-palettes/
```

### Project-Local (Antigravity / Claude Code / Agent Skills)
Copy into your repository's `.agents/skills/nature-color-palettes/` or `.claude/skills/nature-color-palettes/` folder.

## CLI Usage

Verify WCAG 2.1 contrast ratios across all palettes:
```bash
python scripts/check_contrast.py
```

Export CSS custom properties for a palette:
```bash
python scripts/check_contrast.py --id blueberry --format css
```

Export Tailwind v4 `@theme` tokens:
```bash
python scripts/check_contrast.py --id azurite-quartz --format tailwind
```

## License

MIT License — see [LICENSE](LICENSE).
