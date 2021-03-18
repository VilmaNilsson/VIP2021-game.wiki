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
  - [context.updatePlayerState(nextState)](#)
  - [context.addGame(id [, state])](#)
  - [context.removeGame(id)](#)
  - [context.getGameState([id])](#)
  - [context.updateGameState(nextState)](#)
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
* `payload` {Object} The message payload.

Sends a message to the connected client in the format of `{ event, payload }`.

### context.sendTo(id, event [, payload])

* `id` {String} The client ID (see `context.id()`).
* `event` {String} The event name.
* `payload` {Object} The message payload.

Sends a message to a connected client, by `id`, in the format of `{ event, payload }`.

### context.broadcast(event [, payload [, exclude]])

TBD

### context.broadcastTo(ids, event [, payload])

TBD

### context.broadcastToGame(event [, payload [, id]])

TBD

### context.addPlayer(id [, state])

TBD

### context.removePlayer(id)

TBD

### context.connectToPlayer(id)

TBD 

### context.getPlayerState([id])

TBD

### context.updatePlayerState(nextState)

TBD

### context.addGame(id [, state])

TBD

### context.removeGame(id)

TBD 

### context.getGameState([id])

TBD

### context.updateGameState(nextState)

TBD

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