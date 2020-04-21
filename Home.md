# CARD BOT
_A modular card game bot made for discord._
## Supported games:
* [Uno](https://github.com/Bedrockbreaker/unobot/wiki/Uno)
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
- `!endGame`
  - Leader-only command. Abruptly ends the game.
- `!timelimit 𝘯𝘶𝘮` or `!tl 𝘯𝘶𝘮`
  - Sets the time limit of the game to _num_ seconds. If _num_ is 0, no time limit exists. Range 0~9007199254740991
- `!midgameJoin` or `!mgj`
  - Toggles the option to allow people to join in the middle of a game. Defaults to true