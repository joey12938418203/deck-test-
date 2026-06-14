# Black Bolt, Inhuman King — EDH Deck Browser

A single-page, self-contained **Magic: The Gathering Commander** deck browser themed
around **Black Bolt, Inhuman King** from *Marvel Super Heroes Commander* (set code `MSC`).

The page renders a curated ~99-card **Azorius (W/U) spellslinger-control** deck as an
EDHRec/Moxfield-style visual grid. **Every card image is pulled live from the
[Scryfall API](https://scryfall.com/docs/api) in the browser.**

> ⚠️ Scryfall is blocked inside Claude's build/sandbox containers, but **not** on
> GitHub Pages — the visitor's browser calls Scryfall directly, so images load there.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Everything — theme (inline CSS), fetch + render logic (inline JS), lightbox |
| `cards.json` | The deck definition: 8 thematic sections + exact card names |

## How it works

1. Loads the deck definition from `cards.json`.
2. For each card, fetches `https://api.scryfall.com/cards/named?exact=<name>&set=msc`
   (falling back to the no-set query on 404), **throttled ~90 ms apart** with an
   `Accept: application/json` header.
3. **Color-identity safety net:** every card's `color_identity` must be a subset of
   `{W, U}`. Violators (e.g. *Finest Hour*, which is Bant/green) are **dropped from the
   render and logged to the console** — they are never silently included.
4. Renders a responsive grid grouped by section. Cards from `MSC` get a **NEW · MSC**
   badge. Missing/unreleased art shows a styled **"art pending"** placeholder, never a
   broken image.
5. The list is padded to a full **99** with basic Islands/Plains (~60/40 split). Final
   counts are printed to the on-page status line and the console.
6. Click any card for a full-size lightbox.

## Deploy to GitHub Pages

1. Push to the default branch.
2. Repo **Settings → Pages → Source: `main` / `root` → Save**.
3. Wait ~1 minute, then open `https://<username>.github.io/<repo>/`.
4. Open in **Safari or Chrome** (not an in-app webview) so Scryfall images load.

## Credits

Fan-made. Card data & images © Scryfall and Wizards of the Coast. Not affiliated with
WotC, Marvel, or Scryfall. Flavor inspired by Lee/Kirby's *Inhumans*
(Fantastic Four #45–62, 1965).
