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

Previous: [Hello Varley](https://github.com/n42k/varley/wiki/Hello-Varley)