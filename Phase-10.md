See the [official rules](http://www.tactic.net/site/rules/FIN/03140.pdf) to learn how to play.

# Commands
Commands marked with a * are redundant of Buttons/Select Menus
- `/help phase10 phases all`
  - Shows all available 30 phases and their descriptions.
- `/g phases [add|remove|set] [<num>[-<num>][,<num>[-<num>...]]]`
  - *If used with no arguments, displays the enabled phases and their descriptions for the game.
  - "Enabled Phases" are allowed to contain duplicate instances of the same phase.
    - For example, if the enabled phases were "1, 3, 1", then players would complete phase 1, then 3, then 1 again, before finishing the game.
    - This is intended for modifying the frequency of randomly selected phases, or just creating complicated setups.
  - `/g phases add <num>[-<num>]`
    - Appends the range of phases to the list of enabled phases.
    - Ex: `/g phases add 11` or `/g phases add 11-15` or `/g phases add 15-11`
  - `/g phases remove <num>[-<num>]`
    - Removes all instances of the range of phases from the list of enabled phases.
    - Ex: `/g phases remove 11` or `/g phases remove 11-15`
  - `/g phases set <num>[-<num>][,<num>[-<num>...]]`
    - Sets the enabled list of phases.
    - Ex: `/g phases set 1` or `/g phases set 1-3` or `/g phases set 1,4-7` or `/g phases set 1-5,10-6,21,14,1-2`
- *`/g choose <phase>`
  - If manual phase selection is enabled, chooses your next phase.
  - Ex: `/g choose 4`
- *`/g sort number|color`
  - Sorts your hand by either color or number first.
  - Ex: `/g sort number` or `/g sort color`
- *`/g discard`
  - Draws from the discard pile
- *`/g draw`
  - Draws from the draw pile
- *`/g ph <player> <card1>[;<card2>[;<card3>...]];<s1> <card4>[;<card5>[;<card6>...]];<s2> [...]`
  - Phases or partial phases, if applicable. Adds cards from each group (space-delimited) to each of the player's phase piles, with a specified number of wilds required to come at the start of a run (`<sN>`), if applicable.
  - See the main wiki page for player-selection syntax.
  - Ex: `/g ph <@123> r1;r2;r3;ww;1 b2;r2;y2;b2;ww;0`
- *`/g sk [<player>]`
  - Skips the specified player.
  - See the main wiki page for player-selection syntax.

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

# Technical Notes
- When the draw pile is exhausted, a new deck is created and used, instead of reshuffling the discard pile.
- If there's a tie between players' scores who both completed the last phase at the same time, the player who joined the game first wins.