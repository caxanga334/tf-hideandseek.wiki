# Ratio
This page explains the BLU/RED player ratio.

The ratio is set by the convar **sm_has_blu_ratio**.

The number of players who will start on BLU team is determined by dividing the convar value with the number of players on the server.

***

Example:

sm_has_blu_ratio = 10

If we have 10 or less players on the server, only 1 player starts on BLU team.

If we have 16 players on the server, only 1 player starts on BLU team.

If we have 20 players on the server, 2 players starts on BLU team.

If we have 32 players on the server, 3 players starts on BLU team.