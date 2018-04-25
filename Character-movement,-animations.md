Setting up movement in Varley is extremely easy! The [Movement](https://github.com/n42k/varley/wiki/Movement) tutorial discusses the easiest to understand way to do it, but Varley also has many constructs for quickly building how players move!

Let's build a character that can move around in your scene with the following spritesheet (taken from https://opengameart.org/content/simple-character-base-16x16):

![](https://i.imgur.com/UDMjXuO.png)

First, save this spritesheet in the resources folder of your project as 'spritesheet.png'. Then, import it for use in the `shared.js` file:
```
let spritesheet = Sheet('spritesheet.png', 16, 16)
```

Afterwards, make it so that players use this spritesheet, by having the following somewhere in your `server.js`:
```
varley.on('connect', player => {
  player.Interactible(spritesheet, 0, 0)
})
```

The `Interactible` part tells Varley which spritesheet to use for the player, along with his X and Y position (in this case, 0).

Additionally, to render it, use, in `client.js`:
```
function update() {
  players.forEach(player => spritesheet.draw(player.frame, player.x, player.y))
}
```

If you run this example, you should see the first frame of the spritesheet in the top left corner of your game. Now, let's make it move!

Simply add the following, near `player.Interactible(...)`:
```
player.Interactible(farmer, 0, 0)
  .Movement()
  .TopDown()
  .Animations(2, [3, 1, 2, 0])
```

The `Movement` line signals that our player is able to move. The `TopDown` line allows the person who's playing to use their keys to move the character around, as a top down game. Finally, the `Animations` line, informs how to animate the character: every frame in the spritesheet will take 2 ticks (default tick rate is 10 every second), and in which directions the rows of the spritesheet go, following this pattern: [left, up, right, down]. In this case, the 4th row goes left, the 2nd row goes up, the 3rd row goes right, and the 1st row goes down.

And that's it! You can run what's been given and have an animated player moving around!