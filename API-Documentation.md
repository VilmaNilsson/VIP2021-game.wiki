This document contains API documentation for the objects used by WebSocket Handlers, Views and Components.

## Table of Contents

- [Object: Context (backend)](#object-context-backend)
  - [context.id](#)
  - [context.send(event [, payload])](#)
  - [context.sendTo(id, event [, payload])](#)
  - [context.broadcast(event [, payload [, exclude]])](#)
  - [context.broadcastTo(ids, event [, payload])](#)
  - [context.broadcastToGame(event [, payload [, id]])](#)
  - [context.getPlayerState([id])](#)
  - [context.updatePlayerState(nextState)](#)
  - [context.getGameState([id])](#)
  - [context.updateGameState(nextState)](#)
  - [context.getState()](#)
- [Object: Dispatcher (backend)](#object-dispatcher-backend)
  - [Dispatcher.dispatch(event, context [, payload])]()
- [Object: PubSub (frontend)](#object-pubsub-frontend)
  - [Event: 'connection:open']()
  - [Event: 'connection:close']()
  - [PubSub.subscribe(event, listener)]()
  - [PubSub.publish(event, payload)]()
  - [PubSub.unsubscribe(event, listener)]()
  - [PubSub.unsubscribeAll([force])]()
  - [PubSub.connect([url])]()
  - [PubSub.send(event [, payload])]()
  - [PubSub.ping()]()
- [Object: Router (frontend)](#object-router-frontend)
  - [Router.on(path, handler)]()
  - [Router.navigate(path [, replace])]()
  - [Router.resolve([path])]()
  - [Router.setRoot(element)]()
- [Object: Context (frontend)](#object-context-frontend)
  - [Context.getState()]()
  - [Context.setState(nextState)]()

## Object: Context (backend)

### context.id

- {String}

A [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) for the current WebSocket connection. This is also used as the identifier for players.

### context.send(event [, payload])

### context.sendTo(id, event [, payload])

### context.broadcast(event [, payload [, exclude]])

### context.broadcastTo(ids, event [, payload])

### context.broadcastToGame(event [, payload [, id]])

### context.getPlayerState([id])

### context.updatePlayerState(nextState)

### context.getGameState([id])

### context.updateGameState(nextState)

### context.getState()

## Object: Dispatcher (backend)

### Dispatcher.dispatch(event, context [, payload])

## Object: PubSub (frontend)

### Event: 'connection:open'

### Event: 'connection:close'

### PubSub.subscribe(event, listener)

### PubSub.publish(event, payload)

### PubSub.unsubscribe(event, listener)

### PubSub.unsubscribeAll([force])

### PubSub.connect([url])

### PubSub.send(event [, payload])

### PubSub.ping()

## Object: Router (frontend)

### Router.on(path, handler)

### Router.navigate(path [, replace])

### Router.resolve([path])

### Router.setRoot(element)

## Object: Context (frontend)

### Context.getState()

### Context.setState(nextState)
