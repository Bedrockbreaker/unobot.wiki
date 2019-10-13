See the [official rules](https://www.unorules.com/) to learn how to play.

# Commands
## Basics
- `!cardID <option>`
  - Attempts to discard from your hand the matching card from _cardID_. If a wild, specify one of the following as the option: `<y, yellow, b, blue, r, red, g, green>`
- `!draw`
  -  Will draw the required number of cards.
- `!uno`
  - If you are down to a single card, calls uno for you. If someone hasn't said uno in time, calls uno on them.
- `!challenge`
  - Challenge a wild draw 4.
## Other Commands
- `!cardID @user`
  - If the card matching _cardID_ is a 7, will swap hands with the mentioned user.
- `!rule startingCards num`
  - Changes the starting number of cards dealt at the beginning of a round to _num_. Range 0~9007199254740991
- 
# Extra, Optional Rules
- Draw Until You Discard
  - If you can't discard a card, you keep drawing cards until you can.
- Stacking
  - When a player discards a draw 2 or draw 4 card, the next player can stack another draw 2 or draw 4 card on top (increasing the potential number of cards to be drawn), and play moves on to the next player.
- 0-7 Special Cards
  - When a 0 card is played, all players swap hands in the direction of play.When a 7 card is played, that player must choose another player to swap hands with.
- Jump-in
  - At any point during the game (including other peoples' turns) you may play a card if it exactly matches the current discarded card. Play begins as if that player had just taken their turn.