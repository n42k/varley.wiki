Let's create a simple Varley demonstration! First, you must setup the engine. To do this, simply create a new directory, `mkdir hellovarley`, go inside of it with `cd hellovarley`, then run `npm init -f` and `npm install varley`. This will create your project and install the Varley engine into it.

Afterwards, create 3 files: `server.js`, `client.js` and `shared.js`. The first 2 files handle the server and the client, respectively, while the 3rd one is shared between them (as if it were copy pasted into both at the very beginning). This allows sharing constants and code with the server and client.

## First steps
Let's begin with getting a square drawn on the screen for each player.

Add the following to `server.js`:
```
const varley = require('varley')(this);

varley.on('connect', player => {
  player.x = 0, player.y = 0
})

varley.run()
```

The first line imports varley into the server, letting you use its functions. This line will have to be included into every Varley project, as the first line.

After that, we have the first event handler: `varley.on('connect', => { ... })`. This tells Varley to do what's inside the {} when a player connects, thus the name `connect`.

Then, we fill in the `...`, by initializing the player's x and y position.

At the end of the file, we tell Varley to start with `varley.run()`

Then, in `client.js`, we have to draw the current position of every player:
```
const SIZE = [1000, 700]
const PAGE_BG = '#FFFFFF'
const CANVAS_BG = 'green'

function update() {
  for(let player of players)
    drawRect(player.x, player.y, 32, 32, 'red')
}
```

The first 3 lines, with `const` at the beginning of them, define some constants that will be used by Varley to draw the game window: it will be 1000 pixels by 700 pixels, the background of the page will be white (#FFFFFF), and the background of our game will be green.

After that, we have the most important function: **update**. This function is called every time there's an update to the information relative to the world.

In our case, we want to draw a rectangle for each player, so we loop through each player, and draw a 32x32 red square at his position.

You can leave `shared.js` empty, as it will not be used for now.

If you run `node server.js` now, and go to http://localhost:8080, you should be able to see a green scene, with a red square in the top left corner!

Previous: [Setting up the environment](https://github.com/n42k/varley/wiki/Setting-up-the-environment)

Next: [Movement](https://github.com/n42k/varley/wiki/Movement)