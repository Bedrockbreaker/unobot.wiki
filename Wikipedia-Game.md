Originally created by Tom Scott on Youtube.

# How to Play
1. A single player is designated the "Judge."
2. All other players research a random Wikipedia article, preferably something whose title, when taken out of context, is relatively funny, or a variety of possible explanations for the title can be created.
3. When each player has submitted just the title of the article they've researched (and vaguely memorized), the Judge picks an article at random, and asks each player to describe what the title is supposed to be about.
4. Players who did not research that article are to come up with a lie on the spot, and pretend they were the ones who really did research it.
5. The one player who did simply tells the truth.
6. After the Judge was gone to each player, they chose one who they think is telling the truth. Whether or not they were correct, that player gets 1 point for being chosen. If the judge was correct, they also get 1 point.
7. The player telling the truth researches another article and submits just the title, so the process can be repeated.

# Commands
Commands marked with a * are redundant of Buttons/Select Menus
- `/g <article name>`
  - Submits the article. If multiple are submitted, each player is given an equal chance of being chosen, before a random article is chosen from that player.
  - Ex: `/g Gigelorum` (https://en.wikipedia.org/wiki/Gigelorum)
- `/g delete <num>`
  - Removes your Nth submission (1-indexed)
  - Ex: `/g delete 2`
- *`/g get`
  - Pulls a random article from all submissions, except from the one who typed the command.
  - Also designates them as the Judge for this round.
- *`/g guess <player>`
  - Used by the Judge when they want to guess who is telling the truth. Automatically calculates points.
  - See the main wiki page for player-selection syntax

# Technical Notes
- Article titles cannot begin with the words `get, delete, guess`