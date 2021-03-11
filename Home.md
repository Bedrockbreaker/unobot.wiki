# CARD BOT
_A modular card game bot made for Discord._
## Supported games:
* [Uno](https://github.com/Bedrockbreaker/unobot/wiki/Uno)
* [Exploding Kittens](https://github.com/Bedrockbreaker/unobot/wiki/Exploding-Kittens)
* [Wikipedia Game](https://github.com/Bedrockbreaker/unobot/wiki/Wikipedia-Game)
## Discarding cards
- Simple: `!𝘤𝘢𝘳𝘥𝘐𝘋`
  - Finds the oldest card in your hand, matching _cardID_.
- Advanced: `!𝘤𝘢𝘳𝘥𝘐𝘋[.𝘵𝘳𝘢𝘪𝘵[:true|false][,𝘴𝘵𝘳𝘪𝘯𝘨:𝘷𝘢𝘭𝘶𝘦[,𝘯𝘶𝘮:𝘷𝘢𝘭𝘶𝘦[,...]]]`
  - Finds the oldest card in your hand, matching any provided traits.
  - Examples, without syntax jargon:
    - `!r2.marked` - Finds the oldest "r2" card in your hand, with the trait "marked" being "true".
    - `!bd.stolenfrom:bob` - Finds the oldest "bd" card in your hand, with the trait "stolenfrom" being "bob".
    - `!gs.score:42` - Finds the oldest "gs" card in your hand, with the trait "score" being "42".
    - `!y0.marked,stolenfrom:bob,score:42` - Finds the oldest "y0" card in your hand, with all of the above mentioned traits.
  - Note: `!r2.marked:false` is the same as `!r2`

## General Commands
- `!help`
  - Provides you a link to this page
- `!play 𝘨𝘢𝘮𝘦𝘕𝘢𝘮𝘦` or `!p 𝘨𝘢𝘮𝘦𝘕𝘢𝘮𝘦`
  - If _gameName_ is a supported game, will start that game in the server, and designate you as the leader.
- `!join` or `!j`
  - Attempts to join a game currently receiving players.
- `!start` or `!s`
  - Leader-only command. After players are finished joining, starts the game. Some games require additional setup -- type this again after the setup is done.
- `!quit`
  - Quit from the game you are playing.
- `!kick @𝘶𝘴𝘦𝘳`
  - Leader-only command. Attempts to kick the mentioned user from the game.
- `!endgame`
  - Leader-only command. Abruptly ends the game.
- `!timelimit 𝘯𝘶𝘮` or `!tl 𝘯𝘶𝘮`
  - Sets the time limit of the game to _num_ seconds. If _num_ is 0, no time limit exists. Range 0~360