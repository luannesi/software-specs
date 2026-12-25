# Visual style

Minimalist, understated, and identical across products. Someone who knows one product should recognize the others.

## Principles

1. One primary action per screen, within thumb reach.
2. White space: when in doubt, remove instead of adding.
3. Flat: thin lines separate content. No gradients, glows, frosted glass, or card shadows.
4. Color carries meaning: the base is neutral, there is a single accent, and green, amber, and red are reserved for status.
5. Light and dark themes from day one, always through color variables.

## Colors

60/30/10 ratio: neutral base, text and lines, accent.

| Usage | Light | Dark |
|---|---|---|
| Background | `#FAFAF9` | `#121212` |
| Surface | `#FFFFFF` | `#1A1A1A` |
| Neutral surface | `#F2F2F0` | `#232323` |
| Text | `#1A1A1A` | `#EDEDED` |
| Secondary text | `#6B6B68` | `#9A9A96` |
| Line | `#E4E4E2` | `#2A2A2A` |
| Strong line | `#C4C4C0` | `#4A4A4A` |
| Accent | `#2F6FEB` | `#6C9BFF` |
| Text on accent | `#FFFFFF` | `#0B0B0B` |
| Success | `#2E7D32` | `#6FCF73` |
| Warning | `#B26A00` | `#F2B24B` |
| Danger | `#C62828` | `#FF7B72` |

Notice background: the status color at 12%. Color is never the only signal.

## Typography

- A single family, the system font. Weights 400 and 500.
- Sizes: 44 focal number, 24 title, 22 value, 15 body, 13 secondary, 12 caption. At most four per screen.
- Sentence case. Numbers that change use tabular figures.

## Spacing and shape

- A 4 and 8 grid: 4, 8, 12, 16, 24, 32. Side margin of 24.
- Corner radius of 10 on controls and 16 on cards. Pills only for filters.
- Touch targets of 48.
- Shadows only on floating elements.

## Copywriting

- Say what the thing does, in everyday words. No exclamation marks, greetings, emoji, or marketing language.
- Labels, buttons, and one-sentence summaries take no final period.
- An empty screen says what it is and what to do. An error says how to fix it, without blaming anyone.
- Deleting offers **Undo**. Ask for confirmation only when there is no way back.

## Before delivering

- Readable in both themes and on a narrow screen, with single-line button labels?
- Only one primary button per screen?
- Empty, loading, error, and success states ready?
- Does every standalone icon have a screen reader description?
- If the product name changed, could the screen belong to another product? Then it is missing something only this one says.
