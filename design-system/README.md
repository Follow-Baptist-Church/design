# Follow Church design system

The Follow Baptist Church brand as tokens, rules and assets. It's built from the **Follow Brand Guide V2.01 (2025)** and the 2021 logo files (SharePoint › FOLLOWCHURCHADMIN › MEDIA › BRANDING).

Public-facing brand page for church members: `site/` (the "Follow brand basics" artifact, https://claude.ai/artifact/Lg3kW1DabHVCBXmQ7tp2Xq).

Live, browsable version: the "Follow Church design system" artifact in Claude (https://claude.ai/artifact/Mac81HWv1fw4c1WXAM5x2D).

## What's here

| Path | What |
| --- | --- |
| `project/README.md` | The brand book: tone of voice, logo rules, colour pairings, type, patterns. Start here. |
| `project/sub-brands.md` | Every ministry mark: Kids, Little Followers, Youth, Young Adults, Men's, Women's, Seniors, Rubies, Age and Stage, Follow Central, AsONE, Follow Bless Collective (bless.org.au). |
| [Ezra](project/sub-brands.md#ezra) | Wordmark and green e circle for Follow’s AI assistant for volunteers. |
| `project/design-brief.md` | How to request a design, every format and size, layout recipes, accessibility and pre-send checklists. |
| `project/using-with-claude.md` | Rules for AI agents and ready-made prompts. |
| `project/legacy-2019.md` | The 2019 guide and what changed (Follow Green #8CC440 → #00AD7D). |
| `project/tokens.json` | Every colour (light and dark), type style, spacing and radius, each with a usage note. |
| `project/assets/` | Logos, sub-brand and ministry marks, the three brand patterns (SVG) and both brand guide PDFs. |
| `project/components/Cover/` | The system's cover. |
| `css/follow-church.css` | The tokens as CSS custom properties and `.text-*` classes, generated from `tokens.json`. |

## Using it in code

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;700&display=swap">
<link rel="stylesheet" href="design-system/css/follow-church.css">
```

```css
.button-primary { background: var(--brand); color: var(--on-brand); border-radius: var(--radius-sm); }
a { color: var(--link); }
```

Set `data-theme="dark"` on `<html>` to force dark, or let `prefers-color-scheme` decide.

`project/` mirrors the artifact's files, so it can be republished with Claude.
