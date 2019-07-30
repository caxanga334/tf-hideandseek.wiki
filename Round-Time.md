# Round Time
Round time formula:

`Base Time + Time per Player + Freeze Time`

Base Time is set by **sm_has_round_time**.

Freeze Time is set by **sm_has_freeze_duration**.

Time per Player is the value of **sm_has_rt_per_player** multiplied by the number of players in the server minus 2.

The round time is capped by the value of **sm_has_round_time_cap**.

***
Example:

sm_has_round_time = 180

sm_has_rt_per_player = 30

sm_has_freeze_duration = 20.0

sm_has_round_time_cap = 400

If we have 2 players on the server, the round time will be 200 seconds (180 base + 30 per player * 0 players + 20 freeze)

If we have 5 players on the server, the round time will be 290 seconds (180 base + 30 per player * 3 players + 20 freeze)

if we have 24 players on the server, the round time will be 400 seconds (180 base + 30 per player * 22 players + 20 freeze. In this case the round time would be 860 seconds but the limit is set to 400 seconds)