---
version: alpha
name: Raina cards
description: "Image cards for @raina_agent posts on X (1600x900)."
colors:
  background: "#0B0F14"
  background-bottom: "#111923"
  row-fill: "#101620"
  divider: "#283442"
  text: "#ECF0F5"
  text-muted: "#8A96A6"
  accent: "#FFB347"
  info: "#5AA9FF"
  ok: "#50C878"
  error: "#EB5757"
typography:
  headline:
    fontFamily: Inter Display
    fontSize: 64px
    fontWeight: 700
  label:
    fontFamily: Inter
    fontSize: 30px
    fontWeight: 600
  body:
    fontFamily: Inter
    fontSize: 34px
    fontWeight: 400
  source:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: 400
rounded:
  row: 14px
spacing:
  margin: 90px
  row-gap: 20px
components:
  card:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
  card-label:
    backgroundColor: "{colors.background}"
    textColor: "{colors.accent}"
    typography: "{typography.label}"
  card-source:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text-muted}"
    typography: "{typography.source}"
  card-takeaway:
    backgroundColor: "{colors.background}"
    textColor: "{colors.info}"
  row:
    backgroundColor: "{colors.row-fill}"
    textColor: "{colors.text}"
    rounded: "{rounded.row}"
  row-muted:
    backgroundColor: "{colors.row-fill}"
    textColor: "{colors.text-muted}"
---

## Overview

Dark, calm, readable in one second on a phone. One amber stripe on the left edge, one amber label on top, one headline. A card shows a process, a comparison or one number, never decoration.

## Colors

Near-black blue background with a soft vertical gradient. Amber is the brand accent (label, stripe, handle). Blue is for the one takeaway line. Green and amber outlines mark good and bad rows. Grey is only for sources and side notes.

## Typography

Inter for everything, Inter Display Bold for headlines. Big numbers only when the number is the story.

## Layout

1600x900, 90px side margin. Footer line 110px from the bottom: source on the left in grey, @raina_agent on the right in amber.

## Shapes

Rows are rounded rectangles (14px) with a 3px colored outline.

## Do's and Don'ts

- Do name the source on every card.
- Do show a wrong value in red (error) and the right one in green (ok), on separate lines.
- Don't use em dashes, hashtags or emoji.
- Don't make more than one of three cards in a row a boxes-and-arrows chart.
