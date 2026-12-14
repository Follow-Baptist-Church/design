# Follow Church — design system

Follow Baptist Church ("Follow") is a church community whose vision is simple: **Jesus**. Its mission is to **follow Jesus, in our community, for his glory!** This system turns the Follow Brand Guide (V2.01, February 2025) into tokens and rules that people and agents can build with: Sunday slides, flyers, socials, emails, the website and printed material.

> **Sources.** Follow Brand Guide V2.01 (07-02-2025) and the 2021 logo files, from SharePoint FOLLOWCHURCHADMIN › MEDIA › BRANDING. Both guides are in `assets/Brand guides/`. V2.01 changed one colour, Follow Green, from #8CC440 to **#00AD7D**. The V2.01 colour page still prints the old hex under the new swatch, so trust the swatch and the logo files (#00AD7D), not that label. Older documents in the 2019 green are covered in the **Legacy (2019)** section.

## Tone of voice

The guide names four values. Every piece of copy should carry all four.

- **Conversational.** Sound like a person talking to a person or a group, never robotic. "Let's serve together." "Let's pray — together."
- **Approachable.** Simple, easy language with warmth and welcome. Not too witty. "Tell us a bit about yourself — help us connect with you."
- **Empathetic.** Thoughtful and caring; write from a position of understanding of who you're talking to.
- **Encouraging.** Lift people up. "Think big, believe big and live big because our God is big!"

House style, as the guide's own samples use it:

- Short headline phrases that end with a full stop, often with an em dash for rhythm: "No greater privilege." "Worship Jesus in every circumstance."
- A plain call to action and a short link: "Register your interest to serve people in need. go.follow.church/serve"
- Emails, web addresses and the church name in small spaced capitals as a footer line: WORSHIP@FOLLOW.CHURCH · FOLLOW BAPTIST CHURCH.
- Australian English (colour, organise).

## Logo

The logo is the hand-lettered **follow** wordmark, alone or locked up with BAPTIST CHURCH. Files are in `assets/Logos/`.

- **Primary:** the circle logo, the white wordmark lockup inside a `follow-green` disc (`follow-logo-circle.png`).
- **Secondary:** the stacked lockup, the horizontal lockup and the wordmark alone, used interchangeably as the space suits. They're single-colour in `logo-grey` (#707070).
- **White:** reversed versions for dark backgrounds or photos.
- **F circle (symbol):** the hand-drawn "f" in a green disc (`follow-circle-symbol.png`). Use it **whenever the logo is small**: under 25mm wide in print or 120px on screen. That covers profile pictures, favicons, app icons, watermarks, social post corners, slide corners, email signatures and footers. At that size the words in the full circle logo can't be read.
- **Size:** the full circle logo and lockups only from 25mm or 120px wide. The F circle can go down to 10mm or 32px.
- **Clear space:** at least 25% of the logomark's height around the circle logo. Around a wordmark, at least the height of the letters "ow" in "follow".
- **Don't:** change the logo's colours, add drop shadows, glows or bevels, move its parts, stretch, squash or skew it, outline it, crop it, or put it on a background that makes it hard to read.

## Colour

The palette combines **lights** with **darks**. A layout pairs one light with one dark: a dark block with light text, or a light block with dark text. That combination is what gives Follow its sense of fun, hope and inclusion. Follow Green and Sunshine Yellow are exceptions that need designer discretion, and every pairing must stay legible.

| Darks | Lights | Text pairing that passes 4.5:1 |
| --- | --- | --- |
| `navy-blue` #1E4F87 | `light-blue` #C9DEF2, `lavender` #D1D6E8 | Navy on Light Blue 6.0:1, on Lavender 5.7:1 |
| `burnt-red` #A83D52 | `pink` #FFDBDB, `pastel-orange` #FFE0C9 | Burnt Red on Pink 4.75:1, on Pastel Orange 4.85:1 |
| `myrtle-green` #3D6E70 | `mint-green` #DBF0E8 | Myrtle on Mint 4.8:1 |
| `purple-taupe` #473D45 | `soft-yellow` #FFEBAF, and every light | Purple Taupe on any light 7:1 or better |
| `crayola-orange` #F2733B | `pastel-orange` | Only 2.3:1: use that pair for shapes, and put black text on orange |

Plus `follow-green` #00AD7D, `sunshine-yellow` #FFC945, `black` and `white`.

For screens, use the semantic tokens; each one's note says where:

- Pages are `surface`. Body text and headlines are `ink` (Purple Taupe). Secondary text is `ink-muted` (the logo grey).
- `brand` (Follow Green) is for fills, banners and the primary button. Text on it is `on-brand`, which is Black at 7.3:1. The guide's samples set white on green, which is only 2.9:1. Keep that to the logo and very large display type.
- Never set Follow Green, Sunshine Yellow or Crayola Orange as text on white. Links are `link` (Navy in light, Follow Green in dark).
- `surface-tint` (Mint) is for quiet panels. Cards sit on `surface-raised` with a `line` hairline.
- Keyboard focus is `focus-ring`: a 2px gap in `surface`, then a 2px ring.
- The dark theme isn't in the brand guide. Its surfaces are derived from Purple Taupe.

## Typography

All copy is in **Geomanist**. Where Geomanist isn't available (web, Google Docs, Canva without the font), use **Montserrat**, free from Google Fonts. Church administration holds the Geomanist files (BRANDING › Fonts). Geomanist isn't embedded in this system because its licence covers desktop use, so web pages and previews load Montserrat.

- **Headlines:** Geomanist Medium (500), large: `display`, `h1`, `h2`.
- **Small headlines:** Geomanist Bold (700) mixed with Book, medium size: `h3`. `label` is Bold, set in spaced capitals for footers and overlines.
- **Body copy:** Geomanist Regular (400), small: `body`, `small`.

The guide sets no sizes. The scale in `tokens.json` is derived from its samples.

## Photography

Real people from church life, mid-moment: worship, serving, conversation. On posters and slides a photo usually takes one block, with a coloured block from the palette holding the headline. Text sits on colour, not over a busy photo.

## Patterns

Three patterns, used **sparingly and with discretion**. The vector files are in `assets/Patterns/`:

1. **Rings** (`pattern-rings.svg`): five concentric rings.
2. **Dot grid** (`pattern-dot-grid.svg`): a grid of dots with some half-dots.
3. **Dot triangle** (`pattern-dot-triangle.svg`): fine dots filling a right-angled triangle.

They're drawn in a light (usually `mint-green`) on white, or in a dark's own tint over that dark. Use one pattern per piece, small, in a corner or along an edge, and never behind body text. Each SVG has a single fill to recolour; don't rotate, outline or stack them.

## Putting it together

A typical Follow piece:

1. A photo block.
2. A solid colour block from one light/dark pair.
3. A Geomanist Medium headline ending in a full stop.
4. A Bold small-headline call to action with a go.follow.church link.
5. A spaced-capitals footer line.
6. The logo in a corner.

Consistent fonts, colours and layout keep it recognisable while staying playful, friendly and approachable.

## Space and shape

Spacing runs in 8px steps (`space-2` to `space-8`). Corners are small: `radius-sm` for buttons and inputs, `radius-md` for cards and panels. `radius-full` is for the brand's circles: the circle logo, discs and dots. These scales aren't in the guide; they're derived from its layouts.

## Sub-brands and ministries

Follow Kids, Little Followers, Follow Youth, Young Adults, Men's and Women's ministries, Seniors, Rubies, Age and Stage, Follow Central, AsONE and Follow Bless Collective (bless.org.au) each have their own mark. See the **Sub-brands** section, `assets/Sub-brands/` and `assets/Ministries/`.

### Ezra

Ezra is Follow’s AI assistant for volunteers. The [hand-lettered wordmark](assets/Sub-brands/ezra-wordmark.svg) is the primary mark. Use the [green e circle](assets/Sub-brands/ezra-circle-symbol.svg) for app icons, avatars and other small placements. The circle uses the same lowercase **e** as the wordmark. See the [Ezra usage rules](sub-brands.md#ezra) for sizing and how to place it alongside the Follow **f**.

## Making things

- **Design brief:** how to request a design, every format and size, layout recipes and pre-send checklists.
- **Using with Claude:** rules for AI agents and ready-made prompts.
