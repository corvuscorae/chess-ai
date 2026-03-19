*IMPORTANT DISCLAIMER* 
This repo is a copy of another [chess engine repo](https://github.com/corvuscorae/chess-123), made specifically for an assignment. Both repos are built on the engine made by [Professor Graeme Devine](https://github.com/gdevine-ucsc/chess-123).

You may also notice that all of my commits are in my original repo. Unfortunately, I didn't realize I was working in the wrong repo and pushed everything there, to the wrong repo. I blame post-GDC, post-capstone, post-triple-vaccination brain.

-- disclaimer over --

2/13/2025
Game loads from FEN string.

![My game board after loading from FEN](./docs/setup.png)

I compared the assembly code in the piece checking in `FENtoBoard()` in two different cases: (1) using a case-switch (and no variable to store the lower-case version of the piece char), and (2) using my original implementation with the variable + an if-else-if structure. I found that in case (2), there were ten less machine instructions. It's not a huge difference, but it validated my original direction, which I was unsure about due to the variable declaration. I also tried a version of the if-else-if without the variable declration, and it added five lines in addition to the case structure. So it seems that version (2) is, by a tiny margin, the preference. 

**Moves**
Full disclosure: last week, I had playtests in 171, so I didn't have a lot of bandwidth to work on the first move sets (pawns, knights, kings). I followed along with lecture recordings. I will hopefully have time soon to watch Sebastian Lague's chess videos and maybe improve my code. I made some notes with comments in areas where I plan to replace stuff with templates so my code is faster.

![Initial moves for pawns, knights, and kings totaling to 20](./docs/pawnsknightkings_initmoves.png)
![Bishops, rooks, queens too](./docs/bishopsrooksqueens.png)