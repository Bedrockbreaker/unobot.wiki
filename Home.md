# CARD BOT
_A card game bot made for Discord._
## Supported games:
* [Uno](https://github.com/Bedrockbreaker/unobot/wiki/Uno)
* [Exploding Kittens](https://github.com/Bedrockbreaker/unobot/wiki/Exploding-Kittens)
* [Wikipedia Game](https://github.com/Bedrockbreaker/unobot/wiki/Wikipedia-Game)
* [Phase 10](https://github.com/Bedrockbreaker/unobot/wiki/Phase-10)
* [Mille Bornes](https://github.com/Bedrockbreaker/wiki/Mille-Bornes)

## Slash Commands
- `/help <command>`
  - General help command. Use this to receive information on using other commands.
  - Ex: `/help play`
- `/play <game>`
  - Creates a new game in a new thread, and designates you as the Leader.
  - Use `/help games` for a list of playable games.
  - Ex: `/play uno`
- `/join`
  - If used within a thread with a joinable game, joins the game.
- `/quit`
  - Quits the game.
- `/kick <@user>`
  - Kicks the mentioned user. (Leader-only)
  - Ex: `/kick @bob`
- `/start`
  - Displays the settings, if applicable. (Leader-Only)
  - If the settings are already displayed, or otherwise, it begins the game.
- `/vote [enable|disable]`
  - Leader-only, default setting is `disabled`.
  - Controls whether majority-rules voting is the deciding factor on game settings.
  - Otherwise, only the Leader controls the settings.
  - Use `/vote` by itself to check the current setting.
  - Ex: `/vote enable`
- `/endgame`
  - Abruptly ends the game. (Leader-Only)
- `/g <command>`
  - Sends a command to the game.
  - *Technically,* this can be used in place of all buttons/select menus, but it's highly ill-advised.

## Card Selection Syntax
DEPRECATED
- `<cardId>[.<trait1>[,<trait2>[,...]]]`
  - Finds the oldest card in your hand, matching any provided traits.
  - All listed features can be combined together, in any order
    - `*.marked,score:<=3/>5,!stolenfrom:bob,r` finds any cards which are marked, have a score <= 3 or > 5, were not stolen from bob, and returns a random one.
  - `𝘤𝘢𝘳𝘥𝘐𝘋.𝘣𝘰𝘰𝘭𝘦𝘢𝘯[:true|false]`
    - Finds the oldest card in your hand, which matches the provided boolean trait.
    - Ex: `r2.marked` finds the oldest Red 2, which is marked.
    - Ex: `r2.marked:true` is the same as the above.
    - Ex: `r2.marked:false` finds the oldest Red 2, which is not marked.
  - `𝘤𝘢𝘳𝘥𝘐𝘋.𝘯𝘶𝘮𝘣𝘦𝘳:𝘯𝘶𝘮`
    - Finds the oldest card in your hand, which matches the provided number trait.
    - Can also specify `>, <, >=, <=` after the colon for ranges of numbers.
    - Ex: `r2.score:3` finds the oldest Red 2, with a score of 3
    - Ex: `r2.score:<=3` finds the oldest Red 2, with a score of less than or equal to 3.
  - `𝘤𝘢𝘳𝘥𝘐𝘋.𝘴𝘵𝘳𝘪𝘯𝘨:𝘴𝘵𝘳`
    - Finds the oldest card in your hand, which matches the provided string trait.
    - Ex: `r2.stolenfrom:bob` finds the oldest Red 2, which was stolen from bob.
  - `𝘤𝘢𝘳𝘥𝘐𝘋.𝘵𝘳𝘢𝘪𝘵:𝘷𝘢𝘭1/𝘷𝘢𝘭2`
    - Finds the oldest card in your hand, which matches the trait with either 𝘷𝘢𝘭1 or 𝘷𝘢𝘭2
    - Can chain as many "/" as necessary for 3, 4, or many values.
    - Ex: `r2.stolenfrom:bob/steve/joe` Finds the oldest Red 2, which was stolen from either bob, steve, or joe.
    - Ex: `r2.score:<=3/>5` Finds the oldest Red 2, which has a score of less than or equal to 3, or greater than 5.
  - `𝘤𝘢𝘳𝘥𝘐𝘋.!𝘵𝘳𝘢𝘪𝘵`
    - Finds the oldest card which does not match the specified trait
    - Ex: `r2.!stolenfrom:bob` finds the oldest Red 2 which was not stolen from bob.
  - `𝘤𝘢𝘳𝘥𝘐𝘋.random` or `𝘤𝘢𝘳𝘥𝘐𝘋.rand` or `𝘤𝘢𝘳𝘥𝘐𝘋.r`
    - If multiple cards match the provided ID and traits, it randomizes which one will be chosen, instead of the oldest one.
  - `*` or `any`
    - Matches any card's ID

## Player Selection Syntax
DEPRECATED
- `[<partialNick>|<partialUsername>][[#]<discriminator>]` or `<@[!]id>`
  - Grabs all players who match the specified nickname/username with their optional 4-digit discriminator, or match the provided mention.
  - Ex: suppose there are 2 players: Bobby#1234, nicknamed "Ralph", with id `123412341234123412` and Boberp#7890, nicknamed "bob", with id `098708970987098709`.
    - `Bob` will grab both players, since both Bobby and Boberp's Username contain the full string.
    - `bob` will grab both players, since selection is case-insensitive.
    - `Boberp` will only grab Boberp, since only their Username contains the full string.
    - `Bob#1234` will only grab Bobby, since only their Username and Discriminator contain the full string.
    - `Bob7890` will only grab Boberp, since only their Username and Discriminator contain the full string.
    - `7` will only grab Boberp, since only their Discriminator contains the full string.
    - `E` will only grab Boberp, since only their Nickname contains the full (case-insensitive) string.
    - `p` will grab both players, since Bobby's Nickname and Boberp's Username contain the full string.
    - `<@098709870987097809>` will only grab Boberp, since only they match the mention.
    - `<@!123412341234123412>` will only grab Bobby, since only they match the mention.
    - `foo` will grab no one