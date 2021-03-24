# CARD BOT
_A modular card game bot made for Discord._
## Supported games:
* [Uno](https://github.com/Bedrockbreaker/unobot/wiki/Uno)
* [Exploding Kittens](https://github.com/Bedrockbreaker/unobot/wiki/Exploding-Kittens)
* [Wikipedia Game](https://github.com/Bedrockbreaker/unobot/wiki/Wikipedia-Game)
* [Phase 10](https://github.com/Bedrockbreaker/unobot/wiki/Phase-10)
## Discarding cards
- Simple: `!𝘤𝘢𝘳𝘥𝘐𝘋`
  - Finds the oldest card in your hand, matching _cardID_.
- Advanced: `!𝘤𝘢𝘳𝘥𝘐𝘋.𝘵𝘳𝘢𝘪𝘵𝘴`
  - Finds the oldest card in your hand, matching any provided traits.
  - All listed features can be combined together, in any order
    - `!*.marked,score:<=3/>5,!stolenfrom:bob,r` finds any cards which are marked, have a score <= 3 or > 5, were not stolen from bob, and returns a random one.
  - `!𝘤𝘢𝘳𝘥𝘐𝘋.𝘣𝘰𝘰𝘭𝘦𝘢𝘯[:true|false]`
    - Finds the oldest card in your hand, which matches the provided boolean trait.
    - Ex: `!r2.marked` finds the oldest Red 2, which is marked.
    - Ex: `!r2.marked:true` is the same as the above.
    - Ex: `!r2.marked:false` finds the oldest Red 2, which is not marked.
  - `!𝘤𝘢𝘳𝘥𝘐𝘋.𝘯𝘶𝘮𝘣𝘦𝘳:𝘯𝘶𝘮`
    - Finds the oldest card in your hand, which matches the provided number trait.
    - Can also specify `>, <, >=, <=` after the colon for ranges of numbers.
    - Ex: `!r2.score:3` finds the oldest Red 2, with a score of 3
    - Ex: `!r2.score:<=3` finds the oldest Red 2, with a score of less than or equal to 3.
  - `!𝘤𝘢𝘳𝘥𝘐𝘋.𝘴𝘵𝘳𝘪𝘯𝘨:𝘴𝘵𝘳`
    - Finds the oldest card in your hand, which matches the provided string trait.
    - Ex: `!r2.stolenfrom:bob` finds the oldest Red 2, which was stolen from bob.
  - `!𝘤𝘢𝘳𝘥𝘐𝘋.𝘵𝘳𝘢𝘪𝘵:𝘷𝘢𝘭1/𝘷𝘢𝘭2`
    - Finds the oldest card in your hand, which matches the trait with either 𝘷𝘢𝘭1 or 𝘷𝘢𝘭2
    - Can chain as many "/" as necessary for 3, 4, or many values.
    - Ex: `!r2.stolenfrom:bob/steve/joe` Finds the oldest Red 2, which was stolen from either bob, steve, or joe.
    - Ex: `!r2.score:<=3/>5` Finds the oldest Red 2, which has a score of less than or equal to 3, or greater than 5.
  - `!𝘤𝘢𝘳𝘥𝘐𝘋.!𝘵𝘳𝘢𝘪𝘵`
    - Finds the oldest card which does not match the specified trait
    - Ex: `!r2.!stolenfrom:bob` finds the oldest Red 2 which was not stolen from bob.
  - `!𝘤𝘢𝘳𝘥𝘐𝘋.random` or `!𝘤𝘢𝘳𝘥𝘐𝘋.rand` or `!𝘤𝘢𝘳𝘥𝘐𝘋.r`
    - If multiple cards match the provided ID and traits, it randomizes which one will be chosen, instead of the oldest one.
  - `!*` or `!any`
    - Matches any card's ID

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