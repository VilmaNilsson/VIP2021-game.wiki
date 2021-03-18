This document contains an overview of working with the Backend. The [API documentation](https://github.com/VilmaNilsson/VIP2021-game/wiki/API) contains all function and object definitions.

## Table of Contents

- [Working with HTTP](#working-with-http)
- [Working with WebSockets](#working-with-websockets)
  - [Event Handler](#event-handler)
    - [Sending messages](#sending-messages)
    - [Operating on the application state](#operating-on-the-application-state)

## Working with HTTP

The HTTP routing is done via [Express](https://expressjs.com). All routes are placed within the folder `routes/`.

Adding a new route is done by creating a new file, eg. `routes/players.js`, and then importing it in `routes/index.js`. For example:

**players.js**

``` js
const express = require('express');
// Create a new router
const router = express.Router();

// This would then be accessed via "/players"
router.get('/', (req, res) => {
  res.send('This is the base path');
});

// This would then be accessed via "/players/123", "/players/456", etc.
router.get('/:id', (req, res) => {
  const id = req.params.id;
  res.send(`This is a route with a parameter: ${id}`);
});

// You have to export the router
module.exports = router;
```

Add your newly created route to `routes/index.js`.

``` js
// Include our router for the player endpoint
const player = require('./player');

// This is where the base path gets defined
module.exports = {
  '/player': player
};
```

All routes will be included within `routes/index.js`, so this is a very brief example.

## Working with WebSockets

All communication through the WebSocket server is handled via *Events* and *Event Handlers*. An *Event* is a simple string in the format of `"player:connect"`, `"game:create"`, etc. An *Event Handler* is a function that receives data (from the client-side) and then sends some data to either one or more connected clients.

These *Events* and *Event Handlers* are all placed inside the folder `events/`. Adding a new handler is done by creating a new file within this directory and then importing it inside `events/index.js`. Lets say we want to add a handler for events related to a player. We would then start by creating `events/player.js`:

``` js
// Event Handler
function playerLogin() {
  // Do something
}

// When exporting this module we'll assign each Event an Event Handler
module.exports = {
  // Event + Event Handler
  'player:login': playerLogin
};
```

Then we would import this within `events/index.js`:

``` js
const player = require('./player');

module.exports = {
  player,
};
```

### Event Handler

All *Event Handlers* receive 2 arguments called `context` and `payload`:

1. The `context` argument is an object containing functions for operating on the state of our application, such as modifying the player state, creating a new game, etc. This object also has functions for sending or broadcasting messages to the connected clients.
2. The `payload` is the data sent from the client-side, such as a username for loggin in or playing a spell in an active game.

If we were to extend the code example above (`events/player.js`) with these it could look like this:

``` js
// Handles player login
function playerLogin(context, payload) {
  // Let's say a player logs in by sending their username to our server
  const { username } = payload;
  
  // This would update the currently connected player state
  context.updatePlayerState({ username });

  // We could then broadcast this to everybody else
  context.broadcast('player:login', { username });
  // Or within a game: context.broadcastToGame(...);
}

// Event + Event Handlers
module.exports = {
  'player:login': playerLogin
};
```

The *Context* object (the first argument to all Event Handlers) contains a bunch of functions related to the application state and sending messages to one or more clients.

#### Sending messages

``` js
// Event Handler
function eventHandlerName(context, payload) {
 
  // The currently connected WebSocket ID
  const myID = context.id();

  // Sends a message to the connected client
  context.send('event:name', { data });

  // Sends a message to a client by an ID
  context.sendTo('jack-1234-id', 'event:name', { data });

  // Broadcasts a message to all clients (including yourself)
  context.broadcast('event:name', { data });
  // We can exclude ourself
  context.broadcast('event:name', { data }, true);

  // Broadcasts a message to an array of client IDs
  const ids = ['jack-1234-id', 'jane-f89dz-id'];
  context.broadcastTo(ids, 'event:name', { data });

  // Broadcasts a message to everyone within the current game
  context.broadcastToGame('event:name', { payload });
}

// Event + Event Handlers
module.exports = {
  'event:name': eventHandlerName
};
```

#### Operating on the application state

``` js
// Event Handler
function eventHandlerName(context, payload) {

  // Gets the current player state of the connected client
  const me = context.getPlayerState();

  // Gets the player state of a client by ID
  const someone = context.getPlayerState('jack-1234-id');

  // Gets a player by a property
  const someoneElse = context.getPlayerState({ username: 'Jackie' });

  // Updates the current player state of the connected client
  context.updatePlayerState({ username: 'JaneDoe' });

  // Updates the player state of a client by ID
  context.updatePlayerState({ username: 'Jackie' }, 'jack-1234-id');

  // Gets the current game state if the current player is connected to one
  const myGame = context.getGameState();

  // Gets the game state by ID
  const someGame = context.getGameState('some-game-ID-1234');

  // Gets a game by a property
  const anotherGame = context.getGameState({ name: 'Someones cool game' });

  // Updates the current game state if the current player is connected to one
  context.updateGameState({ /* Some new game state */ });

  // Updates the game state by ID
  context.updateGameState({ /* some new game state */ }, 'some-game-id-1234');
}

// Event + Event Handlers
module.exports = {
  'event:name': eventHandlerName
};
```