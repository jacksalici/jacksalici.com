---
title: "PaletteTweaker"
pubDate: 2026-11-29
slug: "palette-tweaker"
description: "A palette editor that explains which colors work and why: contrast, harmony, light and dark mode, color blindness and print."
news: "Enter a palette, tweak each color in OKLCH and see which colors work and why."
hidden: true
stack: ["React", "TypeScript", "Vite", "Tailwind CSS", "culori", "Vercel"]
playground:
  link: "https://palettetweaker.jacksalici.com/"
  tagline: "Enter a palette, tweak each color and see which ones work, and why."
  emoji: "🎨"
  how: "/projects/palette-tweaker"
  howLabel: "Read more"
kind: development
---

PaletteTweaker is a tool to refine a color palette. You enter a few colors (typed, pasted or sampled from an image with movable pins), and the palette becomes the URL: the path holds the original colors and the query string the tweaks, roles and section settings, so every state can be shared or bookmarked. Each color can then be edited with OKLCH, HSL or CMYK sliders, alone or together with other selected colors, and compared with the original at any time, with undo and redo.

All tweaking and analysis is done in OKLCH, which is perceptually uniform, rather than HSL. The analysis is split into sections, each with a short explanation of what it checks: a contrast matrix with both WCAG 2 ratios and APCA, with a suggested fix for failing pairs; an OKLCH color wheel that detects harmony schemes (complementary, analogous, triadic and so on) and can snap or lock the palette to one; light and dark mode previews; distinctness between colors as CIEDE2000 ΔE; and color-blindness simulation for protanopia, deuteranopia and tritanopia ([Machado et al., 2009](https://doi.org/10.1109/TVCG.2009.113)), plus grayscale.

Further sections cover similar brand colors (from [Simple Icons](https://simpleicons.org) data), gradients interpolated in OKLab, OKLCH or sRGB, 50–950 shade scales including a neutral scale tinted by one of the colors, and a print check: each color is mapped into the gamut of coated (FOGRA51) and uncoated (FOGRA52) paper using the ICC characterization data, with relative colorimetric intent and black point compensation, and flagged when it would shift visibly. Palettes can be exported as CSS or SCSS variables, a Tailwind theme, JSON, design tokens, CSV or SVG, with values in hex, OKLCH, OKLab, CMYK or other color spaces.

Everything runs in the browser, built with React, TypeScript and Vite; color math uses [culori](https://culorijs.org) and APCA contrast [apca-w3](https://github.com/Myndex/apca-w3).
