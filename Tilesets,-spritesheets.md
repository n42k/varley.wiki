## Tilesets
Tilesets are very easy to use in Varley. Simply load your tileset in `shared.js`:

```
let tileset = Sheet('tileset.png', 32, 32)
```

You must ensure that there's a directory called `resources` at the same level as the Javascript files, with, in this case, a file with the name `tileset.png` inside of it. To quickly continue with the tutorial, you can use the tileset below (taken from https://opengameart.org/content/tileset-1). If you use a different tileset, make sure to update the 32s above, to account for the possibly different width/height of each tile.

![](https://i.imgur.com/HBx2iKs.png)

Then, there's 2 ways of defining a tileset: an arrays of arrays, and a single continuous array.

### Arrays of arrays
Define your level in `server.js` as follows:
```
varley.on('start', () => {
  varley.pub.level = [
    [4, 4, 4, 4, 4, 4],
    [4, 4, 3, 4, 7, 4],
    [8, 4, 4, 4, 4, 3],
    [4, 4, 4, 4, 4, 4],
    [4, 4, 4, 3, 4, 4],
    [6, 4, 4, 4, 4, 4]
  ]
})
```

Then, to draw the array of arrays, use drawAA in client.js:
```
function update() {
  tileset.drawAA(pub.level)
}
```

The advantage of this method is that it's generally easier to edit levels in code, and to index tiles without complicated multiplications.

You can also pass a x and y position to draw the tiles at: `tileset.drawAA(pub.level, 384, 512)`

### Single array
To use the single array method, you must define the level differently:
```
varley.on('start', () => {
  varley.pub.level = Array(6 * 6).fill(4)
  varley.pub.level[8] = 3
  varley.pub.level[10] = 7
  varley.pub.level[12] = 8
  varley.pub.level[17] = 3
  varley.pub.level[27] = 3
  varley.pub.level[30] = 6
}
```

Then, use drawA to draw the single array, in `client.js`:
```
function update() {
  tileset.drawA(pub.level, 6)
}
```

Both methods will render the same tilemap.

As with the arrays of arrays call, you can specify the x and y position: `tileset.drawA(pub.level, 6, 384, 512)`

## Spritesheets

Varley also lets you quickly use spritesheets!

You use them exactly as with tilesets, first defining the spritesheet in `shared.js`:
```
let spritesheet = Sheet('spritesheet.png', 32, 32)
```

Then, in `client.js` simply call `spritesheet.draw(0)`. This will draw the first frame of the spritesheet. Frames increase left to the right first, and then from the top to the bottom.