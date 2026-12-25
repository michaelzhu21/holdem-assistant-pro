# Hold'em assistant pro

A step-by-step Texas Hold'em study helper that runs in the browser. Tap the cards you were dealt, say what the other players did, and it shows your win chance, the odds for every next card, and a suggested move with the reason.

## How to use it

1. Enter your buy-in, blinds, number of players, seat and how good the other players are.
2. Tap your two cards.
3. Answer one question at a time: before the flop, flop, turn, river, showdown.

The app keeps track of the pot and your chips.

## Modes

Pick how good the players are. It changes the odds, the bet sizes and when bluffing makes sense.

- **Bots:** really bad players who call too much. Bet bigger with good hands, and don't bluff.
- **Intermediate:** they know the basics.
- **Pretty good:** they raise and bluff more, so fold less when you have something.

How each kind of player behaves is an estimate, not measured data.

## How it works

- Everything is in `index.html`, with no build step and no server.
- Turn and river odds against one opponent count every possible card. Other spots are simulated.
- Suggested moves are rules built from published charts and strategy guides, not a solver. Close spots can go either way.
- Your hand is saved only in your own browser.

## Fair play

Online poker sites and tournaments ban outside help during a hand. Use this for practice, reviewing hands, or home games where everyone agrees.
