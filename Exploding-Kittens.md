See the [official rules](https://explodingkittens.com/how-to-play) to learn how to play.

Supported Aliases (`!p`): `exploding`, `kittens`, `explodingkittens`, `exploding kittens`, `exkit`, `ek`

# Commands
## Basics
### Base Game
- `!draw` or `!d`
  - Draws a card
- `!𝘤𝘢𝘳𝘥𝘐𝘋`
  - Discards the oldest card which matches the provided id.
  - See the [main page](https://github.com/Bedrockbreaker/unobot/wiki#discarding-cards) for details on more advanced discard commands.
  - Ex: `!no` would discard a Nope card.
- `!𝘤𝘢𝘳𝘥𝘐𝘋 𝘯𝘢𝘮𝘦`
  - Some cards require another player's name, such as a Favor.
  - `𝘯𝘢𝘮𝘦` Can be an @ or any portion of their username or nickname.
  - Ex: `!fv Phil` in a game with Phillip#1234 would discard a favor directed at them.
- `!ek 𝘯𝘶𝘮`
  - Places a defused Exploding Kitten back into the draw pile, 𝘯𝘶𝘮 cards from the top.
  - Ex: `!ek 23` would place the Exploding Kitten 23 cards from the top.
- `!2 𝘤𝘢𝘳𝘥𝘐𝘋1 [𝘤𝘢𝘳𝘥𝘐𝘋2] 𝘯𝘢𝘮𝘦 [𝘤𝘢𝘳𝘥𝘐𝘋3]`
  - Plays a 2-card combo, directed at 𝘯𝘢𝘮𝘦, optionally stealing a marked 𝘤𝘢𝘳𝘥𝘐𝘋3
  - Will find up to 2 cards which match 𝘤𝘢𝘳𝘥𝘐𝘋1 in your hand, before finding cards which match 𝘤𝘢𝘳𝘥𝘐𝘋2
  - Ex: `!2 tc Phil` will play a 2-card combo with 2 Taco Cats, directed toward Phillip.
  - Ex: `!2 tc fc Phil de` will play a 2-card combo with a Taco and Feral Cat, directed toward Phillip, stealing the marked Defuse they have.
- `!3 𝘤𝘢𝘳𝘥𝘐𝘋1 [𝘤𝘢𝘳𝘥𝘐𝘋2] [𝘤𝘢𝘳𝘥𝘐𝘋3] 𝘯𝘢𝘮𝘦 𝘤𝘢𝘳𝘥𝘐𝘋4`
  - Plays a 3-card combo, directed at 𝘯𝘢𝘮𝘦, stealing 𝘤𝘢𝘳𝘥𝘐𝘋4 from their hand
  - Will find up to 3 cards which match 𝘤𝘢𝘳𝘥𝘐𝘋1 in your hand, before finding cards which match 𝘤𝘢𝘳𝘥𝘐𝘋2, before finding cards which match 𝘤𝘢𝘳𝘥𝘐𝘋3
  - Ex: `!3 mc Phil de` will play a 3-card combo with 3 Melon Cats, directed toward Phillip, attempting to steal their Defuse.
  - Ex: `!3 mc.marked mc Phil de` will play a 3-card combo with a marked Melon Cat and 2 normal Melon Cats, directed towards Phillip, attempting to steal their defuse.
  - Ex: `!3 mc.marked fc mc Phil de` will play a 3-card combo with a marked Melon Cat, a Feral Cat, and a normal Melon Cat, directed towards Phillip, attempting to steal their defuse.
- `!5 𝘤𝘢𝘳𝘥𝘐𝘋1 𝘤𝘢𝘳𝘥𝘐𝘋2 𝘤𝘢𝘳𝘥𝘐𝘋3 𝘤𝘢𝘳𝘥𝘐𝘋4 𝘤𝘢𝘳𝘥𝘐𝘋5 𝘤𝘢𝘳𝘥𝘐𝘋6`
  - Plays a 5-card combo, grabbing 𝘤𝘢𝘳𝘥𝘐𝘋6 from the discard pile.
  - Ex: `!5 mc at tc rc fc de` would discard a Melon Cat, Attack, Taco Cat, Rainbow Cat, and Feral Cat, and grab a Defuse from the discard pile.
- `!fv 𝘤𝘢𝘳𝘥𝘐𝘋`
  - Gives the card matching 𝘤𝘢𝘳𝘥𝘐𝘋 in your hand over the player who asked a favor of you.
  - Ex: `!fv sp` would give the player asking a favor of you a Skip from your hand.
### Imploding Kittens
- `!af 𝘯𝘶𝘮1 𝘯𝘶𝘮2 𝘯𝘶𝘮3`
  - After discarding the Alter the Future normally, this rearranges the order of the next 3 cards.
  - Ex: `!af 3 2 1` swaps the first and third cards
- `!ta 𝘯𝘢𝘮𝘦`
  - Discards a Targeted Attack directed towards 𝘯𝘢𝘮𝘦
  - Ex: `!ta Phil` would discard a Targeted Attack directed towards Phillip
- `!ik 𝘯𝘶𝘮`
  - Places the Imploding Kitten back into the draw pile face up, 𝘯𝘶𝘮 cards from the top.
  - Ex: `!ik 23` would place the Imploding Kitten face up, 23 cards from the top.
### Streaking Kittens
- `!a5 𝘯𝘶𝘮1 𝘯𝘶𝘮2 𝘯𝘶𝘮3 𝘯𝘶𝘮4 𝘯𝘶𝘮5`
  - After discarding the Alter the Future x5 normally, this rearranges the order of the next 5 cards.
  - Ex: `!af 3 2 1 5 4` swaps the first and third cards, and swaps the fourth and fifth cards.
- `!gc 𝘤𝘢𝘳𝘥𝘐𝘋`
  - Gives the card matching 𝘤𝘢𝘳𝘥𝘐𝘋 from your hand to the Garbage Collection
  - Ex: `!gc sp` gives a Skip to the Garbage Collection
- `!mk 𝘯𝘢𝘮𝘦`
  - Attempts to mark an already unmarked card from 𝘯𝘢𝘮𝘦's hand
  - Ex: `!mk Phil` marks a random unmarked card from Phillip's hand
- `!cc 𝘯𝘢𝘮𝘦`
  - Curses 𝘯𝘢𝘮𝘦 and makes them blind
  - Ex: `!cc Phil` discards a Curse of the Cat Butt and causes Phillip to become blind.
<details>
<summary> Curse of the Cat Butt Commands </summary>

- `!`
  - Forces a random card to be discarded
  - Ex: `!` might say "You must discard a Defuse next. (!de)"
  - The card must be discarded like normal before play can continue.
- `!𝘤𝘢𝘳𝘥𝘐𝘋`
  - If the card matching 𝘤𝘢𝘳𝘥𝘐𝘋 is marked, it is discarded.
  - Ex: `!sp` will discard a marked Skip.
- `!fv [𝘤𝘢𝘳𝘥𝘐𝘋]`
  - If 𝘤𝘢𝘳𝘥𝘐𝘋 matches a marked card, it is given to the player asking a favor of you. Otherwise, a random card is given.
  - Ex: `!fv` will give a random card from your hand to the player asking a favor of you.
  - Ex: `!fv sf` will give the player asking a favor of you a marked See the Future.
- `!gc [𝘤𝘢𝘳𝘥𝘐𝘋]`
  - If 𝘤𝘢𝘳𝘥𝘐𝘋 matches a marked card, it is given to the Garbage Collection. Otherwise, a random card is given.
  - Ex: `!gc` will give a random card from your hand to the Garbage Collection.
  - Ex: `!fv sh` will give the Garbage Collection a marked Shuffle.
- `!bk [𝘤𝘢𝘳𝘥𝘐𝘋1 ... 𝘤𝘢𝘳𝘥𝘐𝘋𝘯]`
  - If you are the player handing half their cards over first:
    - If the cards matching the provided IDs are marked, they are given to the other player.
    - Any number of IDs fewer than half your hand are randomly chosen.
    - Ex: `!bk` with 7 cards in your hand would randomly hand over 4 cards.
    - Ex: `!bk mc` would hand over a marked Melon Cat and 3 additional random cards.
  - If you are the player receiving cards and handing the same number back:
    - If the cards matching the provided IDs are marked, they are given to the other player.
    - Any number of IDs fewer than needed are randomly chosen.
    - Ex: `!bk` with 4 cards given would randomly hand over 4 cards.
    - Ex: `!bk mc` would hand over a marked Melon Cat and 3 additional random cards.
- `!pl [𝘤𝘢𝘳𝘥𝘐𝘋]`
  - If 𝘤𝘢𝘳𝘥𝘐𝘋 matches a marked card, it is given to the Potluck. Otherwise, a random card is given.
  - Ex: `!pl` gives a random card to the potluck.
  - Ex: `!pl fv` gives a marked favor to the potluck.

</details>

### Barking Kittens
- `!bk 𝘯𝘢𝘮𝘦`
  - If both Barking Kittens were collected, specifies a player a target
  - Ex: `!bk Phil` would target Phillip if you had both Barking Kittens.
- `!bk [𝘤𝘢𝘳𝘥𝘐𝘋1 ... 𝘤𝘢𝘳𝘥𝘐𝘋𝘯]`
  - After discarded normally, this gives 𝘯 cards to the other player
  - Ex: `!bk mc fc no at` with a hand of 7 cards (or after receiving 4 cards) gives a Melon Cat, Feral Cat, Nope, and Attack to the other player.
- `!an 𝘯𝘶𝘮1 𝘯𝘶𝘮2 𝘯𝘶𝘮3`
  - After discarding the Alter the Future Now normally, this rearranges the order of the next 3 cards.
  - Ex: `!an 3 2 1` swaps the first and third cards
- `!br 𝘯𝘶𝘮`
  - Places the top card on the draw pile 𝘯𝘶𝘮 cards down from the top, after it has been removed.
  - Ex: `!br 23` removes the top card from the draw pile, then places it 23 cards from the top.
- `!pl 𝘤𝘢𝘳𝘥𝘐𝘋`
  - Gives the card matching 𝘤𝘢𝘳𝘥𝘐𝘋 to the Potluck.
  - Ex: `!pl af` gives an Alter the Future to the Potluck.
- `!tt 𝘯𝘢𝘮𝘦`
  - Places an I'll Take That in front of 𝘯𝘢𝘮𝘦
  - Ex: `!tt Phil` places the I'll Take That card in front of Phillip
- `!hf 𝘯𝘶𝘮1 𝘯𝘶𝘮2 𝘯𝘶𝘮3`
  - After discarding the Share the Future normally, this rearranges the order of the next 3 cards.
  - Ex: `!hf 3 2 1` swaps the first and third cards
## Other Commands
- `!remove 𝘯𝘶𝘮` or `!r 𝘯𝘶𝘮`
  - During setup, removes 𝘯𝘶𝘮 percent of cards from the deck, creating a quicker game.

# Notes
Due to the nature of being an online game, play can differ from a real game.
- Cards' actions are evaluated instantaneously, so Nope cards take a slight nerf with "information" cards, such as See the Future.
  - However, this is slightly balanced with the fact they can be played at any point before another action is taken.
- In cases where the number of players demand another deck of cards, things become slightly more funky.
  - Barking Kittens and Tower of Power cards gain a new attribute: pair.
  - Barking Kittens will only interact between Barking Kittens of the same pair.
  - If a player were to steal a Tower of Power card from the discard pile (using a 5-card combo), then they could specify `!5 ... tp.pair:2` to steal a tower belonging to a specific player