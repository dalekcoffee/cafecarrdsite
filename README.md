# cafecarrdsite

Embeds for the ThePalCafe Carrd site, served with GitHub Pages. Each embed lives in its own folder with an `embed.js` and an `index.html` preview page.

| Embed | Preview | Script |
|---|---|---|
| Marketplaces | [Marketplaces/](https://dalekcoffee.github.io/cafecarrdsite/Marketplaces/) | `https://dalekcoffee.github.io/cafecarrdsite/Marketplaces/embed.js` |
| Inventory | [Inventory/](https://dalekcoffee.github.io/cafecarrdsite/Inventory/) | `https://dalekcoffee.github.io/cafecarrdsite/Inventory/embed.js` |
| Trade | [Trade/](https://dalekcoffee.github.io/cafecarrdsite/Trade/) | `https://dalekcoffee.github.io/cafecarrdsite/Trade/embed.js` |

## Using an embed in Carrd

Add an **Embed** element (Type: Code) and paste:

```html
<div id="tpc-markets"></div>
<script src="https://dalekcoffee.github.io/cafecarrdsite/Marketplaces/embed.js"></script>
```

## Marketplaces

Store tiles with platform logos and rarity chips, in two rows (Mercari, eBay; then CardTrader, CardNexus, TCGplayer), with no synced or separate headings, plus an optional rarity guide. Set `--bg` at the top of the CSS to your Carrd page background. Store links, rarities and copy are near the top of the `HTML` template in `Marketplaces/embed.js`.

## Inventory

A searchable card list: "Cards in stock" with a "Checked N min ago" note, a search box (card name or card number, so `075` or `ebp01 075` finds EBP01-075), filters for color, set, store and rarity, a sort menu (card number, name, color, set, rarity, store, price high to low or low to high), a results box that scrolls on its own and adds cards as you near the bottom (no "Show more" button), a footnote on why prices differ between stores, a **Sealed product** tab when sealed product is in stock (see Sealed product below), and one button per store on each card with the platform logo and price. There is no checkout: each button opens that store's own page in a new tab. Card art comes from the official card art cache; if a picture does not load the card shows a plain frame.

```html
<div id="tpc-inventory" data-src="LIST_ADDRESS"></div>
<script src="https://dalekcoffee.github.io/cafecarrdsite/Inventory/embed.js"></script>
```

The list address is never stored in this repo: it is read from `data-src` on the mount div (or on the script tag) and must be `https://`. The preview page uses the sample list `Inventory/sample.json`, which has made-up prices. The list is JSON: `{"v":1,"at":<ms epoch>,"cards":[{"code","name","rarity","colour","set","stores":[{"store","cents","url"}]}]}` with stores `ebay`, `mercari`, `tcgplayer`, `cardtrader`, `cardnexus`; store links are only shown when they point at that store's own domain. Set `--bg` at the top of the CSS to your Carrd page background.

### Sealed product

When the list has a `sealed` part (boxes, trial decks, booster packs and promo packs in stock), the Inventory embed gets two tabs, **Cards** and **Sealed product**; with only one of them in stock there are no tabs. The sealed tab has the same look as the cards: a search box (name, type or set), filters for **set** (the human set code, EBP01, ETD01), **type** (booster box, trial deck, booster pack, promo pack), **weight** and **store**, a sort menu (set, type, weight light to heavy or heavy to light, name, store, price) and the same store buttons and zoom view. A weighed pack shows its weight as "approx. 15.32 g"; the weight filter has whole-gram steps built from the weights in stock (at most six) and "Weight not listed", and the weight filter and sorts are left out when no weight is listed. Products with no weight sort after the weighed ones. The picture is the product picture on TCGplayer's own image host (`SEALED_ART` at the top of `Inventory/embed.js`); when it does not load the tile keeps a plain frame with the product type in words. The list format: `"sealed":[{"product":<TCGplayer product number>,"name","kind":"box"|"deck"|"pack"|"promo","set":"EBP01","grams":15.32,"stores":[{"store","cents","url"}]}]` (`grams` only on a weighed pack). The sample list has made-up sealed products.

### Live rarities on the Marketplaces tiles

When the Inventory embed is on the same page, it announces which rarities each store has in stock (`window.tpcStock` and a `tpc-stock` event). The Marketplaces tiles then show those rarities instead of their fixed chips. Without the Inventory embed on the page, or if its list fails to load, the fixed chips stay. No change to either Carrd snippet is needed.

### Marketplaces in a narrow column

The Marketplaces embed sizes itself to the column it sits in, not to the screen (CSS container queries).
Above 760 px wide it is the full desktop layout; from 521 to 760 px (a hero column, for example) the tiles
stay side by side in a slim form (small logo, small chips, an arrow in the corner in place of the "Shop on" line); at 520 px
and below each store becomes one row. The rarity chips always stay on one row: their text shrinks with the
number of chips, and they only wrap when there are too many to read.

### Card list width on desktop

From 737 px screen width (above phone size) the card list lines up with the row that holds the Marketplaces embed, from the left
edge of that row's content to the right edge of what sits beside it (a logo for example). Below that it follows
its own column, and without the Marketplaces embed on the page it keeps its own column too.

### Rarity guide

The rarity guide is one lean row at the top of the Inventory embed, above the search, and lists only the
rarities in stock. The Marketplaces embed no longer shows the big guide; add `data-guide="on"` to its
`tpc-markets` div to bring it back there.

### Fade in

Both embeds fade in the way the rest of the Carrd page does (Carrd's "On Visible" animation: Fade In, 1 s
long after a 1 s delay, not replayed). Readers who ask for reduced motion see the embeds at once.

### Zoom view

Each card in the Inventory list opens an enlarged view when you click it (or focus it and press Enter or Space): a bigger picture, the card number, rarity tag, name, color and set, and the same store buttons at a larger size. The store buttons on the card still go straight to the store in a new tab and never open the zoom. Close it with the × button, a click outside, or Esc; focus returns to the card. The picture uses the same official art through the proxy (ESOUL name first).

### Rarity order and the SSS tag

The Inventory list opens sorted by rarity, highest first: SSS, TSP, SSP, SP, OSR / TSR, SR, RR, PR, R, U, C, TD / S (the order of PalVault's rarity floors). The sort menu still changes it. SSS has a gold foil tag whose shine drifts and whose glow pulses; for readers who ask for reduced motion it stays still. No change to either Carrd snippet is needed: the embeds load `embed.js` from GitHub Pages, and browsers may keep the old script for about 10 minutes after the merge.

## Trade

A read-only trade list for the personal site (dalek.coffee), for people met at local game stores. It reads the same published card list as the Inventory embed but shows no store at all: no store names, logos, links or store prices. Each card shows the copies on hand and the **TCGplayer market price**, always labelled that way ("TCGplayer market $4.25"), because it is used as a trade value. A note under the list says store prices on other sites include platform fees and shipping.

```html
<div id="dc-trade" data-src="LIST_ADDRESS" data-title="Trade pick list"></div>
<script src="https://dalekcoffee.github.io/cafecarrdsite/Trade/embed.js"></script>
```

- **Look:** the dalek.coffee core style (Space Mono and Bebas Neue, white top border, sharp corners, colour only on hover). Everything is scoped to the mount div, so nothing else on the Carrd page is touched.
- **List:** search (name or card number, so `075` or `ebp01 075` finds EBP01-075), Set, Rarity and Colour filters (only values in the list), a sort menu (rarity high first by default, card number, name, TCGplayer market high to low or low to high, copies on hand), "N of M cards" and Clear filters. The list scrolls in its own box and adds cards as you near the bottom.
- **Picking:** each card has a - / quantity / + stepper, up to the copies on hand. A bar under the list shows "N cards picked, TCGplayer market total $X" (plus how many picked cards have no market price, counted as $0). Picks are kept in memory only: nothing is stored, no cookies, no forms, nothing is sent.
- **Zoom view:** click a card's picture or name (or focus the picture and press Enter or Space) on either tab to open an enlarged view: a bigger picture, number, rarity, name, set, colour, copies on hand (or "Cards I still need"), the TCGplayer market price and the same - / + stepper, which stays in step with the tile and the bar. The - / + buttons on the tile never open it. The arrow keys or the small < > buttons move through the current filtered and sorted list. Close it with the x button, a click outside or Esc; focus returns to the card and the page scroll is restored. It uses the same official art and makes no other request.
- **Pick sheet:** "Print pick sheet" opens a 4 x 6 in sheet in PalVault's packing slip look (no order number, no QR, no store, no buyer data); "Download pick sheet (PNG)" saves the same sheet at 203 dpi (812 x 1218 px), one file per page. More cards than fit make more pages, each marked "Page k of N". `data-title` (text only, 40 characters at most) is the sheet's header title.
- **Cards I need:** when the list also has a `need` part (the cards still missing from the master set), two tabs appear at the top, "My trade list" (the view above) and "Cards I need". Without `need` there are no tabs. The second tab has the same search, filters and sorts (no "Copies on hand" sort), built the first time it is opened. It opens sorted by rarity, lowest first (friendlier for in-person trades); a card with no rarity goes last. Each tile shows art, number, rarity, name, set and the TCGplayer market price, with a stepper from 0 to 4 for how many the visitor brings. Picks on both tabs are kept together. The bar then shows "You take: N cards, TCGplayer market $A", "You bring: M cards, TCGplayer market $B" and "Difference (TCGplayer market): $X in your favour" or "in my favour" (under $0.50 it says "Even trade"). Clear picks clears both sides.
- **Pick sheet with both sides:** with "bring" picks the sheet has two sections, "You take" and "You bring", each with its rows and "TCGplayer market total $X", then the difference line and the usual footer; a section that runs onto a new page repeats its heading with "(continued)". With only take picks the sheet is unchanged. A row with more than one copy shows "TCGplayer market $x.xx each".
- **Data:** `{"v":1,"at":<ms>,"cards":[{"code","name","rarity","colour","set","count"?,"market"?, "stores":[...]}],"need"?:[{"code","name","rarity","colour","set","market"?}]}`. `need` is cleaned like `cards` (invalid entries dropped, duplicates removed, at most 5,000). `count` (1 to 999, default 1) is the copies on hand and `market` is the TCGplayer market price in cents; `stores` and `sealed` are ignored. The list address is never stored in this repo (it must be `https://`; a relative address only works on the preview page). The preview page uses `Trade/sample.json`, which is made up (cards, counts, prices and the time are all invented, so the preview shows "may be out of date" once its time is more than 6 hours old).
- **When the list cannot be reached:** a network error, a timeout (10 s), an error reply, a reply that is not a valid list, or a list stamped 0 with no cards shows "The trade list is offline for a moment" with a countdown and a "Try again now" button. It retries by itself after 15, 30, 60 and 120 s, then every 5 min, pauses while the tab is hidden and retries when it comes back, and after 30 min says "The trade list is still offline. Please check back later." When it comes back the list appears without reloading. A valid empty list says "Nothing is in the trade list right now. Check back soon." A list older than 6 hours is marked "This list may be out of date."
