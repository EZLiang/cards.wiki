# Deck class
* Initialization: <br />
 Takes 1 argument: `Deck(builtin deck name or list of cards)`. See [Adding decks](#Adding_decks).
 * `Deck.draw(n=1)`: <br />
 Takes 1 argument, `n`, how many cards to draw (default is 1), and returns them as a list. If it can't draw `n` cards, it throws a [`Deck.DeckError`](#`Deck.DeckError(*args)`_class).
 * `Deck.put_back(card)`: <br />
 Puts `card` back in the deck if possible, else throws a [`Deck.DeckError`](#`Deck.DeckError(*args)`)_class.
 * `Deck.shuffle()`: <br />
 No arguments, shuffles the deck.
 * `Deck.append(card)`: <br />
 Adds `card` to the bottom of the deck.
 * `Deck.remove(card)`: <br />
 Removes `card` if possible, else throws a [`Deck.DeckError`](#`Deck.DeckError(*args)`_class).
 * `len(Deck)`: <br />
 Returns how many cards are in the deck.