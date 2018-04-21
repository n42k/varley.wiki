Now let's add movement to the Hello Varley project!

## Player Input

Player input is as simple as adding, before `varley.run()`, in `server.js`:
```
let moves = {
  LEFT: [-1, 0],
  UP: [0, -1],
  RIGHT: [1, 0],
  DOWN: [0, 1]
}

varley.on('press', (player, key) => {
  if(!(key in moves))
    return

  let [vx, vy] = moves[key]
  player.x += vx, player.y += vy
})
```

Now try restarting the Varley server by pressing Ctrl+C in the terminal window and running `node server.js` again. You will have to do this every time you modify `server.js` or `shared.js`.

You can now go to [http://localhost:8080](http://localhost:8080) in 2 tabs and see 2 independent players, which you can move in their respective tab!

## Holding multiple keys

The previous example only allows you to move in a single direction at once, not permitting diagonal movement, and relies on the keyboard repeat function of your computer to work. To surpass these issues, you have the `player.keys` object available.

Try replacing the previous handler with the one below, so that we check every tick which keys are pressed, and move the player accordingly.

```
varley.on('playertick', player => {
  if(player.keys.LEFT) player.x--
  if(player.keys.UP) player.y--
  if(player.keys.RIGHT) player.x++
  if(player.keys.DOWN) player.y++
})
```

You can use this method for handling events that should happen continuously such as players moving, while the previous method should be used for detecting when a specific key is pressed to handle discrete events, such as swinging a sword.

Note that there's also a `varley.on('release', (player, key) => { ... })` handler, which fires when a key is released.

Previous: [Hello Varley](https://github.com/n42k/varley/wiki/Hello-Varley)

Next: [Public Object](https://github.com/n42k/varley/wiki/Public-object)