This document contains API documentation for the objects used by WebSocket Handlers, Views and Components.

## Table of Contents

- [Object: Context](#object-context-backend) [Backend]
  - [context.id()](#)
  - [context.send(event [, payload])](#)
  - [context.sendTo(id, event [, payload])](#)
  - [context.broadcast(event [, payload [, exclude]])](#)
  - [context.broadcastTo(ids, event [, payload])](#)
  - [context.broadcastToGame(event [, payload [, id]])](#)
  - [context.addPlayer(id [, state])](#)
  - [context.removePlayer(id)](#)
  - [context.connectToPlayer(id)](#)
  - [context.getPlayerState([id])](#)
  - [context.updatePlayerState(nextState [, id])](#)
  - [context.addGame(id [, state])](#)
  - [context.removeGame(id)](#)
  - [context.getGameState([id])](#)
  - [context.updateGameState(nextState [, id])](#)
  - [context.getState()](#)
  - [context.clearState()](#)
- [Object: Dispatcher](#object-dispatcher-backend) [Backend]
  - [Event: 'player:connected'](#)
  - [Event: 'player:disconnected'](#)
  - [Dispatcher.dispatch(event, context [, payload])](#)
- [Object: PubSub](#object-pubsub-frontend) [Frontend]
  - [Event: 'connection:open'](#)
  - [Event: 'connection:close'](#)
  - [PubSub.subscribe(event, listener)](#)
  - [PubSub.publish(event, payload)](#)
  - [PubSub.unsubscribe(event, listener)](#)
  - [PubSub.unsubscribeAll([force])](#)
  - [PubSub.connect([url])](#)
  - [PubSub.send(event [, payload])](#)
  - [PubSub.ping()](#)
- [Object: Router](#object-router-frontend) [Frontend]
  - [Router.on(path, handler)](#)
  - [Router.navigate(path [, replace])](#)
  - [Router.resolve([path])](#)
  - [Router.setRoot(element)](#)
- [Object: Context](#object-context-frontend) [Frontend]
  - [context.getState()](#)
  - [context.setState(nextState)](#)
  - [context.setCache(key, value)](#)
  - [context.getCache(key)](#)
  - [context.send(event [, payload])](#)

## Object: Context (backend)

### context.id()

Returns the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) for the current WebSocket connection. This is also used as the identifier for players.

### context.send(event [, payload])

* `event` {String} The event name.
* `payload` {Object} The message payload. Default: `{}`.

Sends a message to the connected client in the format of `{ event, payload }`.

### context.sendTo(id, event [, payload])

* `id` {String} The client ID (see `context.id()`).
* `event` {String} The event name.
* `payload` {Object} The message payload. Default: `{}`.

Sends a message to a connected client, by `id`, in the format of `{ event, payload }`.

### context.broadcast(event [, payload [, exclude]])

* `event` {String} The event name.
* `payload` {Object} The message payload. Default: `{}`.
* `exclude` {Boolean} Exclude the connected client from the broadcast. Default: `false`.

Broadcasts a message to all connected clients in the format of `{ event, payload }`. 

### context.broadcastTo(ids, event [, payload])

* `ids` {Array} An array of client IDs.
* `event` {String} The event name.
* `payload` {Object} The message payload. Default: `{}`.

Broadcasts a message to an array of client IDs in the format of `{ event, payload }`.

### context.broadcastToGame(event [, payload [, id]])

* `event` {String} The event name.
* `payload` {Object} The message payload. Default: `{}`.
* `id` {String} The game ID. Default: the connected client´s game ID.

Broadcasts a message to all players within a game in the format of `{ event, payload }`.

### context.addPlayer(id [, state])

* `id` {String} The client ID (see `context.id()`).
* `state` {Object} The initial state of a new player. Default: `{}`.

Adds another player to the server state. **Note** that this is done automatically whenever a new WebSocket connection is made.

### context.removePlayer(id)

* `id` {String} The client ID (see `context.id()`).

Removes a player from the server state.

### context.connectToPlayer(id)

* `id` {String} The client ID (see `context.id()`).

Assigns the current connected client to another client ID. This is useful when reconnecting a player to an old client ID.

### context.getPlayerState([id])

* `id` {String | Object} The client ID (see `context.id()`) or an object of properties to find a player by. Default: `null`

Gets the player state from: the connected client (when `id` is `null`), by `id` or by an object of properties.

### context.updatePlayerState(nextState [, id])

* `nextState` {Object} An object of properties to merge with the existing player state. Default: `{}`.
* `id` {String} The client ID (see `context.id()`).

Merges `nextState` with the player state of the; connected client or a client by `id`.

### context.addGame(id [, state])

* `id` {String} The game ID.
* `state` {Object} The initial state of a new game. Default: `{}`.

Adds another game to the server state.

### context.removeGame(id)

* `id` {String} The game ID.

Removes a game from the server state.

### context.getGameState([id])

* `id` {String | Object} The game ID or an object of properties to find a game by. Default: `null`

Gets the game state from: the connected client (when `id` is `null`), by `id` or by an object of properties.

### context.updateGameState(nextState [, id])

* `nextState` {Object} An object of properties to merge with the existing game state. Default: `{}`.
* `id` {String} The game ID.

Merges `nextState` with the game state of the; connected client or a game by `id`.

### context.getState()

Returns the complete server state.

### context.clearState()

Clears the whole state into `{ players: {}, games: {} }` and then returns this object.

## Object: Dispatcher (backend)

### Event: 'player:connected'

TBD

### Event: 'player:disconnected'

TBD

### Dispatcher.dispatch(event, context [, payload])

TBD

## Object: PubSub (frontend)

### Event: 'connection:open'

TBD

### Event: 'connection:close'

TBD

### PubSub.subscribe(event, listener)

TBD

### PubSub.publish(event, payload)

TBD

### PubSub.unsubscribe(event, listener)

TBD

### PubSub.unsubscribeAll([force])

TBD

### PubSub.connect([url])

TBD

### PubSub.send(event [, payload])

TBD

### PubSub.ping()

TBD

## Object: Router (frontend)

### Router.on(path, handler)

TBD

### Router.navigate(path [, replace])

TBD

### Router.resolve([path])

TBD

### Router.setRoot(element)

TBD

## Object: Context (frontend)

### context.getState()

TBD

### context.setState(nextState)

TBD

### context.setCache(key, value)

TBD

### context.getCache(key)

TBD

### context.send(event [, payload])

TBD