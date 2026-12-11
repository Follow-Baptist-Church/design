# Using this system with Claude

This section is for anyone asking Claude (or another AI tool) to make something for Follow, and for the agent itself. It sums up the rules an agent must follow and gives prompts that work.

## Rules for agents

When you make anything for Follow Church, do all of these:

1. **Colours only from `tokens.json`.** For screens, use the semantic tokens (`surface`, `ink`, `brand`, `link`…). For graphics, use the brand palette. Follow Green is **#00AD7D**. Never use #8CC440 (2019) in new work, even though the V2.01 guide page prints it.
2. **One light/dark pair per piece.** Text on a dark is its paired light or white; text on a light is its paired dark. Check contrast: the brand book lists the pairs that pass.
3. **Never** set Follow Green, Sunshine Yellow, Crayola Orange or Kids Teal as text on white, or white text on them below display size. Black on them is fine.
4. **Type:** Geomanist, falling back to Montserrat (load it from Google Fonts on the web). Headlines use weight 500, small headlines 700, body 400. Labels and footers are 700 in spaced capitals.
5. **Logos:** use the files in `assets/` exactly as supplied. When the logo is small (under 25mm or 120px wide, e.g. a corner mark, avatar, favicon or footer), use the F circle `follow-circle-symbol.png`, never the full circle logo. Don't redraw, recolour, crop, stretch or trace a logo, and don't invent a logo for a group that has none.
6. **Patterns:** use the SVGs in `assets/Patterns/`, one per piece, small and at an edge, recoloured only by changing their fill to a token colour.
7. **Voice:** conversational, approachable, empathetic, encouraging. Short headlines ending in a full stop, a plain call to action with a go.follow.church link, Australian English.
8. **Don't invent facts.** Never make up dates, times, venues, names, Bible references, links, quotes or statistics. Leave a clearly marked placeholder ([DATE], [LINK]) and say so.
9. **People and children:** don't generate realistic images of identifiable church members or children. Use placeholders for photos, or abstract shapes from the palette.
10. **Sizes:** use the formats in the **Design brief** section (slide 1920×1080, podcast 3000×3000, web banner 2800×1575 and so on).

## How to read the system

- `README.md`: the brand book (voice, logo, colour, type, photography, patterns).
- `design-brief.md`: formats, layout recipes, checklists.
- `sub-brands.md`: ministry marks and their exceptions.
- `legacy-2019.md`: how to treat old material.
- `tokens.json`: every value, with a usage note on each.
- `assets/`: logos, ministry marks, patterns and both brand guide PDFs.

## Prompts that work

Copy one, then fill in the brackets.

**Sermon series pack**
> Using the Follow Church design system, design a sermon series called "[TITLE]" with the tagline "[TAGLINE]". Theme: [THEME]. Feel: [3–4 WORDS]. Make the 1920×1080 slide first, then the 3000×3000 square, the 2800×1575 web banner and a transparent lower third. Use one light/dark pair and at most one brand pattern.

**Event flyer**
> Make an A5 flyer for [EVENT] on [DAY DATE, TIME] at [PLACE], for [AUDIENCE]. Call to action: [ACTION] at [go.follow.church/…]. Follow the Follow brand: split layout, photo placeholder, Geomanist/Montserrat, and the Follow logo in a corner.

**Ministry social post**
> Create a 1080×1350 Instagram post for [MINISTRY] using its mark from the design system. Message: [MESSAGE]. Write a caption in Follow's voice, under 60 words, with one link.

**Copy only**
> Write [an announcement / email / slide text] for [WHAT] in Follow Church's tone of voice: conversational, approachable, empathetic, encouraging. Headline under 6 words ending in a full stop, one short paragraph and a call to action with a go.follow.church link. Australian English.

**Web page or component**
> Build [PAGE/COMPONENT] with the Follow Church tokens (`css/follow-church.css` or `tokens.json`). Support the light and dark themes, use `brand` for the primary button with `on-brand` text, and keep every text pair at 4.5:1 or better.

## Review prompt

> Check this design against the Follow Church design system: colours (current green, one light/dark pair, contrast), type, logo use and clear space, pattern use, voice, the formats and the "Before you send it" checklist. List each problem and how to fix it.
