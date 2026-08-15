# FitVerse

**[Try the live app →](https://fit-verse-app.base44.app)**

## The problem

You cannot tell how clothes will look on you until they arrive.

Online product photos show a garment on a model who isn't you, in a pose you
didn't choose, from the one angle the brand picked. So people buy several
sizes intending to return most of them, or they don't buy at all. Returns are
the single largest cost in online fashion, and the reason is almost always the
same: the item didn't look right on the person who ordered it.

Existing try-on tools don't close the gap. Most overlay a flat cutout of the
garment onto a stock avatar. It doesn't drape, it doesn't match your build,
and it doesn't look like you.

## What we built

FitVerse renders you actually wearing the outfit.

Upload one photo. We generate a full-body likeness of you, matched to your
measurements. Build an outfit from the catalog — top, bottom, outerwear,
shoes, bag, jewelry — and the clothes are rendered onto that likeness with
real fabric drape, not pasted on top.

Then turn it around. Front, side and back, so you can see how it reads from
behind before you commit.

- Search across brands in one place
- Build a complete outfit, not one item at a time
- See it on your own body, at your own proportions
- View it from three angles
- Add anything you like straight to the cart
- Save outfits and come back to them

## How it fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/architecture.svg">
  <img alt="FitVerse system architecture" src="docs/architecture.svg" width="100%">
</picture>

Three layers. The browser runs the app. The Base44 platform holds the data and
the backend functions, and is the only place API keys ever live. Outside
services handle product feeds, payments and image generation — always called
outward, never inward.

The dashed boxes are trust boundaries. What crosses them is the part worth
reviewing whenever the design changes.

---

Built on [Base44](https://base44.com).
