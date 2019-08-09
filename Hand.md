# Hand
 * Initialization: <br />
 Takes no arguments.
 * `Hand.pick_up(card)`: <br />
 Adds `card` to the hand.
 * `Hand.put_down(card)`: <br />
 Removes `card` from the hand if it can, otherwise throws a [`Hand.HandError`](#`Hand.HandError(*args)`_class).
 * `Hand.draw(d)`: <br />
 Draws a card from [Deck](#Deck_class) d or throws [`Deck.DeckError`](#`Deck.DeckError(*args)`_class).
 * `Hand.ret(d, card)`: <br />
 Transfers `card` from the hand to [Deck](#Deck_class) d else throws error.