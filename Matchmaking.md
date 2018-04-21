Matchmaking enables your game to have a lobby where players can wait until there are enough players to start the game, and then starts the game with a number of players between 2 values, after a delay.

To enable matchmaking, simply include the matchmaking argument to `varley.run()` as follows:

```
varley.run({matchmaking: [minPlayers, maxPlayers, minTime, maxTime]})
```

Where minPlayers is the minimum amount of players to start a game with, maxPlayers is the maximum amount of players to start a game with, minTime is the minimum delay before starting a game and maxTime is the maximum delay before starting a game (if minPlayers is met).