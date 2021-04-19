Welcome to the vision project wiki!

The initial concept for the game was hard. While I could think of a lot of cool gimmicks I didn't know how to implement any of them.

The concept I decided on was that certain parts of the level would be completely obscured until you destroyed certain enemies (I call them "Totems"), requiring you to find and defeat them to reveal more of the level. I decided that these enemies would be stationary, effectively like keys but not linked to a physical obstruction. In addition, the player and the enemies would always be visible even in the "blind" areas.

The following is a concept of the introductory area;
![](https://raw.githubusercontent.com/JohnPHealy/vision-D19127919/main/Vision%20Concept%201.png)

After that, various puzzles could include;
- A puzzle involving navigating an enemy-filled area in the dark, using the enemies to determine where the platforms are (hard)
- Navigating a lit area to find multiple totems to reveal one area (Easy-Medium)
- Platforming challenges in lit areas (Easy-Hard)
- Navigating dark areas before finding the totem, or areas with no totem at all (Medium-Hard)
- Breaking a totem, which reveals a secret path in the previous area (Easy-Hard)

This gameplay theme is simple as it doesn't involve any extra code or technical know-how; All I had to do to create the totems was child some black circles to stationary enemies and make sure all the sprites were layered correctly.

After some minor fiascos with some objects getting assigned to the wrong layer (notably the AI patrol points being assigned to the bullet layer, which went about as well as you might imagine) I had a working, playable variant of the tutorial mockup.

In terms of puzzles, the only one that underwent a major change was the final one; using enemies to see platforms in a dark area. I wanted to be sure that you couldn't die to the enemies or shoot them, so I encased the enemies in platforms and made them invincible. The only problem was that people were throwing themselves off the platform trying to kill the "enemies". I changed up the sprite to something different to communicate that you weren't supposed to kill them.