See the [official rules](https://explodingkittens.com/how-to-play) to learn how to play.

# Commands
Commands marked with a * are redundant of Buttons/Select Menus
## Base Game
- `/g remove <num>`
  - Removes a percentage of cards from the draw pile, after hands have been dealt, and before exploding kittens are added.
  - Ex: `/g remove 33`
- *`/g draw`
  - Draws a card
- *`/g combo 2|3|5 ...`
  - Uses a card combo. See the main wiki page for card-selection and player-selection syntax.
  - `/g combo 2 <card1> 0 <card2> 0 <player> [<card3>]`
    - Uses a 2-card combo.
    - `card3` must either be a random card (marked, non-marked, or unspecified), or a specific marked card. Otherwise, an entirely random card is given.
  - `/g combo 3 <card1> 0 <card2> 0 <card3> 0 <player> <card4>`
    - Uses a 3-card combo.
  - `/g combo 5 <card1> 0 <card2> 0 <card3> 0 <card4> 0 <card5> 0 <num>`
    - Uses a 5-card combo.
    - `<num>` indicates the Nth card in the discard pile (0-indexed)
- *`/g <card>`
  - Discards a card, or submits it as part of a favor/garbage collection/potluck.
  - `/g ek|ik <num>`
    - Puts the exploding/imploding kitten back into the draw pile, `<num>` cards from the top.
    - Ex: `/g ek 42`
  - `/g <card> <player>`
    - Discards the card which targets the specified player.
    - Ex: `/g fv <@123>`
  - `/g no use|submit`
    - Either submits the nope to the favor (if applicable), or uses it against the favor.
    - Ex: `/g no use`

## Imploding Kittens
- *`/g <num1> <num2> <num3>`
  - After discarding the Alter the Future normally, this rearranges the order of the next 3 cards.
  - Ex: `/g 3 2 1` swaps the first and third cards
## Streaking Kittens
- *`/g <num1> <num2> <num3> <num4> <num5>`
  - After discarding the Alter the Future x5 normally, this rearranges the order of the next 5 cards.
  - See command for alter the future.
- *`/g [<card>]`
  - If the specified card is marked, it is discarded. Otherwise, a random card is discarded.
  - The card must be discarded like normal before play can continue.
## Barking Kittens
- *`/g <num>`
  - After using a bury, places the drawn card back into the draw pile, `<num>` cards from the top.
  - Ex: `/g 42`

# Technical Notes
- Due to Discord's policies, ephemeral messages are not allowed to be edited or sent to users unless they specifically sent an interaction to the bot (slash command, button, select menu, etc.)
  - This means Nope cards cannot redact information from See the Future-type cards.
- Cards' actions are evaluated instantaneously, so Nope cards are slightly buffed since they are allowed to be played at any point before another action is taken.
  - Again, this is balanced with the fact that they cannot redact information from See the Future-type cards.