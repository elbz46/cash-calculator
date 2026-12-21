# Cash Calculator

A simple page for counting cash before filling in a paying-in / cash deposit book.

Type how many of each note and coin you have, and it works out each line's total, Total Notes, Total Coins and Total Cash.

- Notes £50 → £5, coins £2 → 1p
- Dark mode by default, with a ☀️ / 🌙 button to switch
- Press Enter to jump to the next box; totals stay at the bottom of the screen
- **Copy summary** copies the breakdown; **Clear all** starts a new count, with a few seconds to **Undo**

To open it: switch on GitHub Pages (Settings → Pages → Deploy from a branch → `main`, `/ (root)`).

## Install as an app

It's a PWA, so it can be installed and works offline once opened.

- **iPhone (Safari):** Share → **Add to Home Screen**
- **Android (Chrome):** menu → **Install app**
- **Computer (Chrome / Edge):** install icon at the right of the address bar

After changing any file, bump `VERSION` in `sw.js` so installed copies pick up the update.
