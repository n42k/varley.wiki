## Initial project setup
Before you start any project in Varley, you must setup its environment. To do this, simply create a new directory, `mkdir <project-name>`, go inside of it with `cd <project-name>`, then run `npm init -f` and `npm install varley`. This will create your project and install the Varley engine into it.

Afterwards, create 3 files: `server.js`, `client.js` and `shared.js`. The first 2 files handle the server and the client, respectively, while the 3rd one is shared between them (as if it were copy pasted into both at the very beginning). This allows sharing constants and code with the server and client.

## First steps
Let's begin with getting a square drawn on the screen.

Add the following to `server.js`:
```
const varley = require('varley')(this);

varley.on('start', () => {
  varley.pub.world = Array(WORLD_WIDTH * WORLD_HEIGHT).fill(-1)
  varley.pub.world[0] = 0
})

varley.run()
```

The first line imports varley into the server, letting you use its functions. This line will have to be included into every Varley project, as the first line.

After that, we have the first event handler: `varley.on('start', => { ... })`. This tells Varley to do what's inside the {} when the game starts, thus the name `start`.

Then, we fill in the `...`, by initializing the game world with an array of `WORLD_WIDTH` by `WORLD_HEIGHT` consecutive elements, where each element is -1, and defining the first element of that array as 0, which is the element we intend to draw.

At the end of the file, we tell Varley to start by issuing `varley.run()`

But we're still not done! `WORLD_WIDTH` and `WORLD_HEIGHT ` are not yet defined! Let's define them in `shared.js`:
```
const WORLD_WIDTH = 50
const WORLD_HEIGHT = 35
```

And finally, we have to draw the map in client.js:
```
const SIZE = [1000, 700]
const PAGE_BG = '#FFFFFF'
const CANVAS_BG = 'green'

const BLOCK_SIZE = SIZE[0] / WORLD_WIDTH

const colors = ['#FF0000', '#00FF00', '#0000FF',
                '#FFFF00', '#FF00FF', '#00FFFF']

function update() {
  for(let y = 0; y < WORLD_HEIGHT; ++y)
  for(let x = 0; x < WORLD_WIDTH; ++x) {
    let color = pub.world[x + y * WORLD_WIDTH] % 6
    const BS = BLOCK_SIZE
    drawRect(x * BS, y * BS, BS, BS, colors[number])
  }
}
```

The first 3 lines, with `const` at the beginning of them, define some constants that will be used by Varley to draw the game window: it will be 1000 pixels by 700 pixels, the background of the page will be white (#FFFFFF), and the background of our game will be green.

The 2 lines after that defines the block size, which can be computed by dividing the width of our window by the width of the world, and an array of colors that we will use to draw the players.

After that, we have the most important function: **update**. This function is called every time there's an update to the information relative to the world.

In our case, we want to redraw the scene, so we loop through each row of our world, and for each row, we loop through each column, and we get the color index of the square associated with that row and column. `const BS = BLOCK_SIZE` simply allows us to shorten the next line, by redefining the `BLOCK_SIZE` variable. then, we draw the square, by calling `drawRect` with, in order, the X and Y position, its width and height, and the color to display it as, which we index with the retrieved color index value.

If you run `node server.js` now, and go to http://localhost:8080, you should be able to see a green scene, with a red square in the top left corner!

Previous: [Setting up Varley](https://github.com/n42k/varley/wiki/Setting-up-Varley)

Next: Spritesheets and Animations