See the [official rules](http://www.tactic.net/site/rules/FIN/03140.pdf) to learn how to play.

Supported Aliases (`!p`): `phase`, `phase10`, `phase 10`, `phaseten`, `phase ten`, `p10`

# Commands
## Basics
- `!draw` or `!d`
  - Draws a card from the draw pile.
- `!discard` or `!dis`
  - Draws a card from the discard pile.
- `!𝘤𝘢𝘳𝘥𝘐𝘋`
  - Discards the oldest card which matches the provided id.
  - See the [main page](https://github.com/Bedrockbreaker/unobot/wiki#discarding-cards) for details on more advanced discard commands.
  - Ex: `!r2` would discard a Red 2.
- `!phase 𝘤𝘢𝘳𝘥𝘐𝘋1[;𝘤𝘢𝘳𝘥𝘐𝘋2][;𝘤𝘢𝘳𝘥𝘐𝘋3...] [𝘤𝘢𝘳𝘥𝘐𝘋4][;𝘤𝘢𝘳𝘥𝘐𝘋5][;𝘤𝘢𝘳𝘥𝘐𝘋6...]` or `!ph ...`
  - Attempts to phase using the cards specified
  - Ex: Completing a set of 3 + run of 4 could look like `!phase r2;g2;g2;b2 b5;y6;ww;g8` (the extra Blue 2 is automatically added as part of the set of 3)
  - Also works for Partial Phasing, if that rule is on
- `!phase 𝘤𝘢𝘳𝘥𝘐𝘋1[;𝘤𝘢𝘳𝘥𝘐𝘋2][;𝘤𝘢𝘳𝘥𝘐𝘋3] [𝘯𝘢𝘮𝘦 [𝘱𝘪𝘭𝘦𝘕𝘶𝘮]] [s]`
  - Attempts to add the specified cards to 𝘯𝘢𝘮𝘦's phase. (Leave 𝘯𝘢𝘮𝘦 blank for yourself.) Accepts an @, or any portion of their username or nickname.
  - If 𝘱𝘪𝘭𝘦𝘕𝘶𝘮 is specified, attempts to specifically add the cards to the 𝘕th pile of that player's phase. (Leftmost pile is 1, after that is 2, etc.)
  - If the Move Wilds rule is off, and "s" is specified, and the list of cards has wilds at the start, it will add the wilds to the beginning of the specified run instead of defaulting to the end. (Does nothing if adding cards to a set or color group)
  - Ex: `!phase r2;ww;g7` would attempt to add a Red 2, Wild, and Green 7 to your own phase.
  - Ex: `!phase r2;ww;g7 Phil` would attempt to add a Red 2, Wild, and Green 7 to Phillip's phase.
  - Ex: `!phase ww;r2;g7 Phil 2 s` would attempt to add a Wild (at the beginning), a Red 2, and Green 7 to Phillip's 2nd pile of their phase.
- `!sk 𝘯𝘢𝘮𝘦`
  - Skips 𝘯𝘢𝘮𝘦's turn. Accepts an @, or any portion of their username or nickname.
  - If there are only 2 players, 𝘯𝘢𝘮𝘦 does not need to be specified.
  - Ex: `!sk Phil` would skip Phillip's turn.
## Other Commands
- `!phasetype 𝘵𝘺𝘱𝘦` or `!ps 𝘵𝘺𝘱𝘦`
  - Chooses how phases are selected when players phase. 𝘵𝘺𝘱𝘦 can be `Normal, n, Random, r, RandomNoRepeats, rnr, Manual, m`
  - Defaults to `Normal` (phases are completed sequentially)
  - `Random` means phases are completed at random, until the required number of phases is completed. Duplicate phases are possible.
  - `RandomNoRepeats` means phases are completed at random, until all phases are completed. Duplicate phases are not possible.
  - `Manual` means players choose the next phase they play, until all phases are completed.
  - Ex: `!phasetype rnr` changes phase selection to `RandomNoRepeats`
- `!choose 𝘯𝘶𝘮` or `!c 𝘯𝘶𝘮`
  - If manual phase selection is on, chooses phase 𝘯𝘶𝘮 as the next phase you're playing.
  - Ex: `!choose 4` would choose phase 4 as your next phase (1 run of 7)
- `!phases`
  - Before the game starts, sends a message describing how to change which phases will be played during the game.
  - After the game starts, sends a message showing which phases each player is on.
- `!phases all`
  - Before the game starts, sends a message detailing all 30 supported phases in the game, and which ones are currently enabled.
  - After the games starts, sends a message detailing all phases enabled for that specific game. (Defaults to 1-10)
- `!phases add 𝘯𝘶𝘮` or `!phases a 𝘯𝘶𝘮` or `!phases + 𝘯𝘶𝘮`
  - Adds phase 𝘯𝘶𝘮 to the end of the current list of phases.
  - Ex: `!phases add 11` adds phase 11 to the end of the list.
- `!phases add 𝘯𝘶𝘮1-𝘯𝘶𝘮2` or `!phases a 𝘯𝘶𝘮1-𝘯𝘶𝘮2` or `!phases + 𝘯𝘶𝘮1-𝘯𝘶𝘮2`
  - Adds a range of phases 𝘯𝘶𝘮1-num2 to the end of the current list of phases.
  - Ex: `!phases add 16-27` adds phases 16-27 to the end of the list.
- `!phases subtract 𝘯𝘶𝘮` or `!phases sub 𝘯𝘶𝘮` or `!phases s 𝘯𝘶𝘮` or `!phases remove 𝘯𝘶𝘮` or `!phases rem 𝘯𝘶𝘮` or `!phases r 𝘯𝘶𝘮` or `!phases - 𝘯𝘶𝘮`
  - Removes all occurrences of phase 𝘯𝘶𝘮 from the current list of phases.
  - Ex: `!phases rem 7` removes all occurrences of phase 7 from the list.
- `!phases subtract 𝘯𝘶𝘮1-𝘯𝘶𝘮2` or `!phases sub 𝘯𝘶𝘮1-𝘯𝘶𝘮2` or `!phases s 𝘯𝘶𝘮1-𝘯𝘶𝘮2` or `!phases remove 𝘯𝘶𝘮1-𝘯𝘶𝘮2` or `!phases rem 𝘯𝘶𝘮1-𝘯𝘶𝘮2` or `!phases r 𝘯𝘶𝘮1-𝘯𝘶𝘮2` or `!phases - 𝘯𝘶𝘮1-𝘯𝘶𝘮2`
  - Removes all occurrences of phases 𝘯𝘶𝘮1-𝘯𝘶𝘮2 from the current list of phases.
  - Ex: `!phases rem 1-10` removes all occurrences of phases 1-10 from the list.

# Supported Phases
1. 2 sets of 3
2. 1 set of 3 + 1 run of 4
3. 1 set of 4 + 1 run of 4
4. 1 run of 7
5. 1 run of 8
6. 1 run of 9
7. 2 sets of 4
8. 7 cards of one color
9. 1 set of 5 + 1 set of 2
10. 1 set of 5 + 1 set of 3
11. 1 run of 4 of one color
12. 1 run of 6 of one color
13. 1 run of 4 + 6 cards of one color
14. 1 run of 6 + 4 cards of one color
15. 8 cards of one color
16. 9 cards of one color
17. 3 sets of 3
18. 1 set of 4 + 1 run of 6
19. 1 set of 5 + 1 run of 5
20. 1 set of 5 + 5 cards of one color
21. 5 sets of 2
22. 1 run of 10
23. 10 cards of one color
24. 1 run of 5 of odd numbers of one color + 1 run of 5 of even numbers of one color
25. 1 set of 5 + 1 run of 5 odd numbers
26. 1 set of 5 + 1 run of 5 even numbers
27. 1 set of 4 + 1 run of 3 + 1 set of 3 of one color
28. 1 run of 5 + 1 run of 5 odd numbers of one color
29. 1 run of 5 + 1 run of 5 even numbers of one color
30. 2 sets of 5

# Notes
- Wilds within a run which could exist at either the start of end always prioritize the end of the run. Most of the time, this doesn't matter. However, if a wild needed to be placed at the beginning, such as knowing an opponent picked up a card which could've been placed at the end had the wild been there, ending the phase command with an "s" (`!ph ww s`) is necessary to place it at the beginning.
- With careful use of the `!phases a` / `!phases r` commands, phases can be set up in any way desired, including needing to complete the same phase multiple times.