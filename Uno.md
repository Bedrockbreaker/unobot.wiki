See the [official rules](https://service.mattel.com/instruction_sheets/42001pr.pdf) to learn how to play.

# Commands
Commands marked with a * are redundant with buttons/select menus.
- `/g settings startingcards <num>` or `/g settings sc <num>`
  - Changes the number of cards dealt to each player at the beginning of a round.
  - This *can* be changed during the middle of a game, but will only affect following rounds, if applicable.
  - Ex: `/g settings startingcards 5`
- `/g settings score <num>`
  - Changes the number of points required to win or lose.
  - This can also be changed mid-game, but any effects from doing so won't take affect until a round is completed.
  - Ex: `/g settings score 250`
- *`/g draw` or `/g d`
  - Draws a card. If you want to renege, use `/g next` to end your turn.
- *`/g uno`
  - Calls uno.
  - Does only 1 action at a time, in this priority:
    1. If you have 1 card, you save yourself from drawing 2 cards.
    2. If someone else has 1 card and hasn't said uno, they draw 2 cards.
    3. Otherwise, you draw 2 cards for falsely calling uno.
- *`/g challenge`
  - Challenges a Draw 4.
  - Note: since there is no way to edit ephemeral messages after a set amount of time, you aren't briefly shown their hand like normal.
- *`/g <card> [<color>|<player>]`
  - Discards a card.
  - See the main wiki page for card-selection and player-selection syntax.
  - If the card is a wild and `<color>` is a string which starts with one of `r, g, b, y`, it changes the color appropriately.
  - Ex: `/g ww b`
  - If the card is a 7 with the special 7s house rule enabled, you swap hands with the specified player.
  - Ex: `/g r7 bob`

# Technical Notes
- When the draw pile is depleted, an entirely new deck of cards is created and used, instead of reshuffling the discard pile.
- Due to Discord's policies, ephemeral messages are *not* allowed to be edited or sent to users unless they specifically sent an interaction to the bot (slash command, button, select menu, etc.)
  - This means if your hand changes due to the action of another player (i.e. they play a 7 with the special 7s house rule), a "ping" notification will appear on the board, indicating you need to manually redisplay your hand.
- Teams are not currently supported.