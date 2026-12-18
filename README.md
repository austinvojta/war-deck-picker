# War Deck Picker

A free, single-page tool for Clash Royale Clan Wars. Open the page here: **https://austinvojta.github.io/war-deck-picker/**

It finds:

- **Your best four war decks** (32 different cards) for the most medals per day, including which deck to play in each Duel game
- **What to upgrade or unlock next**: every card upgrade, Evo and Hero you could get, tested by picking your best four decks again with it
- **Your best Ranked deck for each win condition**, at your real card levels
- **Your best boat defense**: which 12 cards to use and where to put them, from a model fitted on over 100,000 attacks on the boats of top war clans

## How to use it

Use it on a computer, not a phone.

1. **Load your cards.** Enter your player tag, click *Open my RoyaleAPI cards page*, select the whole page (Ctrl+A or Cmd+A), copy it, and paste it into the box.
2. **Enter your resources**: gold, Wild Cards, Evo shards and Hero Coins.
3. **Collect deck stats.** Drag the *⚡ Deck Picker* button to your bookmarks bar once. Then click *Collect ▶* in a section, and click the bookmark in the RoyaleAPI tab that opens. It goes through every search in that section by itself, about 6 seconds each. You can also copy and paste each search by hand.
4. Read your results. They update as you go.

## How it decides

- Win rates come from RoyaleAPI's deck stats for the days since the last balance change. Small samples are pulled toward 50%, because most of a deck's games come from a handful of players.
- A Duel is best of three, so the page tries every order of your decks and counts game 3 only when it's 1–1.
- Decks are ranked as if every card were level 16 (you can change this in Settings). Results also show what to expect at your current levels.

## Privacy

Everything runs in your browser. What you enter and collect stays in your browser's storage and is never sent anywhere. The page only opens RoyaleAPI pages in your own browser, and the ⚡ bookmark passes those pages back to this page. Its code is in `index.html` here.

## Credits

Deck stats come from [RoyaleAPI](https://royaleapi.com). QR codes use [QR Code Generator](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase (MIT license).

This content is not affiliated with, endorsed, sponsored, or specifically approved by Supercell and Supercell is not responsible for it. For more information see [Supercell's Fan Content Policy](https://supercell.com/en/fan-content-policy/).
