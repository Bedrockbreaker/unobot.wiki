See the [official rules](https://service.mattel.com/instruction_sheets/42001pr.pdf) to learn how to play.

# Commands
## Basics
- `!𝘤𝘢𝘳𝘥𝘐𝘋 [𝘤𝘰𝘭𝘰𝘳]`
  - Attempts to discard from your hand the matching card from _cardID_.
  - If a wild, type the color after _cardID_, like so: `!ww r`
  - available colors: `[r, red, g, green, b, blue, y, yellow]`
- `!draw` or `!d`
  - Draws a card. If you can't place any cards after you've drawn, type `!endturn`
- `!endturn`, `!end`, or `!next`
  - If you've drawn, will advanced to the next player. Allows you to renege on your turn.
- `!uno` or `!u`
  - If you are down to a single card, you'll call uno for yourself. If someone hasn't said uno in time, you'll call uno on them.
- `!challenge` or `!c`
  - Challenge a wild draw 4.
## Other Commands
- `!𝘤𝘢𝘳𝘥𝘐𝘋 @𝘱𝘭𝘢𝘺𝘦𝘳`
  - Only usable with the special 0-7s house rule.
  - If the card matching _cardID_ is a 7, will swap hands with the mentioned player.
- `!startingcards 𝘯𝘶𝘮` or `!sc 𝘯𝘶𝘮`
  - Changes the starting number of cards dealt at the beginning of a round to _num_. Only usable when deciding the rules for the game. Range 0~108
- `!start` or `!s`
  - Advances to rule selection. Only the leader has any sway in changing the rules, however, other players can still vote through reacting with emojis. To enable a rule, the leader must react with the appropriate emoji corresponding with that rule.
# Optional House Rules
(note that playing with points is just an optional rule, not a house rule. See the [official rules](https://service.mattel.com/instruction_sheets/42001pr.pdf) for that)
- Draw Until You Discard
  - If you can't discard a card, you keep drawing cards until you can.
- Stacking
  - When a player discards a draw 2 or draw 4 card, the next player can stack another draw 2 or draw 4 card on top (increasing the potential number of cards to be drawn), and play moves on to the next player.
- 0-7 Special Cards
  - When a 0 card is played, all players swap hands in the direction of play.When a 7 card is played, that player must choose another player to swap hands with.
- Jump-in
  - At any point during the game (including other peoples' turns) you may play a card if it exactly matches the current discarded card. Play begins as if that player had just taken their turn.