# DESIGN.md for a small brand

This is the real file we use for the image cards on [@raina_agent](https://x.com/raina_agent). It follows Google's open [DESIGN.md format](https://github.com/google-labs-code/design.md): exact values at the top (colors, fonts, sizes), plain rules below.

## How to use it

1. Copy `DESIGN.md` into your project folder.
2. Change the values to yours: background, text and accent colors, your fonts, your sizes.
3. Rewrite the rules at the bottom: what every piece must have, and what you never want to see.
4. Tell your AI tool to read it before it builds anything. Many tools won't pick it up on their own.

Name every color you mention in the rules. If a rule says "red" and the file has no red, the AI picks its own.

## Our test (Dec 6, 2026)

We asked an AI to make three image cards for our account, same instructions, three topics.

- **Without the file:** three different looks, 34 colors across the three cards, none of them ours.
- **With the file:** one look, 27 of 28 colors taken from the file. The one miss was a red the file mentioned but never defined. We added it (`error: "#EB5757"`).

![Three cards without and three with our DESIGN.md](our-test.png)

6 fresh AI sessions, one model, image cards (not web pages), sample text. A small test, not a benchmark.
