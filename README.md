# Hold'em assistant pro

A step-by-step Texas Hold'em study helper that runs in the browser. Tap the cards you were dealt, say what the other players did, and it shows your win chance, the odds for every next card, and a suggested move with the reason.

## How to use it

1. Set your seat, players, chips and big blind under **Table and opponent**.
2. Tap your two cards.
3. Answer one question at a time: before the flop, flop, turn, river, showdown.

The app keeps track of the pot and your chips.

## How it works

- Everything is in `index.html`, with no build step and no server.
- Turn and river odds against one opponent count every possible card. Other spots are simulated.
- Suggested moves are rules built from published charts and strategy guides, not a solver. Close spots can go either way.
- Your hand is saved only in your own browser.

## Fair play

Online poker sites and tournaments ban outside help during a hand. Use this for practice, reviewing hands, or home games where everyone agrees.
