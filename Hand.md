# Hand
 * Initialization: <br />
 Takes no arguments.
 * `Hand.pick_up(card)`: <br />
 Adds `card` to the hand.
 * `Hand.put_down(card)`: <br />
 Removes `card` from the hand if it can, otherwise throws a [`Hand.HandError`](Hand.HandError).
 * `Hand.draw(d)`: <br />
 Draws a card from [Deck](Deck) d or throws [`Deck.DeckError`](Deck.DeckError).
 * `Hand.ret(d, card)`: <br />
 Transfers `card` from the hand to [Deck](Deck) d else throws error.