Now let's delve onto one of the more interesting features of the Varley engine: the public object!

You can create, on the server, in event handlers, data that will be shared with the client as such:
```
varley.on('start', () => varley.pub.playerCount = 0)
varley.on('connect', player => ++varley.pub.playerCount)
varley.on('disconnect', player => --varley.pub.playerCount)
```

Every time playerCount is changed, it will be broadcast to the client, and can be used like:
```
function update() {
  drawText(pub.playerCount, 10, 20)
}
```

This will draw the current number of players on the top left of the screen of every player.

As a final note, you can assign **anything** to the public object, including arrays and other objects. Examples:
```
varley.pub.barrel = {x: 5, y: 10}
varley.pub.world = Array(1000).fill(0)
```
And the best part is that you don't have to worry about networking! Only changes to your data will be broadcast, so you can store anything, no matter its size!

Previous: [Movement](https://github.com/n42k/varley/wiki/Movement)