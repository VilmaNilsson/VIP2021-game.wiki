This document contains API documentation for the objects used by WebSocket Handlers, Views and Components.

## Table of Contents

- [Object: Context](#object-context-backend) [Backend]
  - [context.id()](#contextid)
  - [context.send(event [, payload])](#contextsendevent--payload)
  - [context.sendTo(id, event [, payload])](#contextsendtoid-event--payload)
  - [context.broadcast(event [, payload [, exclude]])](#contextbroadcastevent--payload--exclude)
  - [context.broadcastTo(ids, event [, payload])](#contextbroadcasttoids-event--payload)
  - [context.broadcastToGame(event [, payload [, id]])](#contextbroadcasttogameevent--payload--id)
  - [context.addPlayer(id [, state])](#contextaddplayerid--state)
  - [context.removePlayer(id)](#contextremoveplayerid)
  - [context.connectToPlayer(id)](#contextconnecttoplayerid)
  - [context.getPlayerState([id])](#contextgetplayerstateid)
  - [context.updatePlayerState(nextState [, id])](#contextupdateplayerstatenextstate--id)
  - [context.addGame(id [, state])](#contextaddgameid--state)
  - [context.removeGame(id)](#contextremovegameid)
  - [context.getGameState([id])](#contextgetgamestateid)
  - [context.updateGameState(nextState [, id])](#contextupdategamestatenextstate--id)
  - [context.getState()](#contextgetstate)
  - [context.clearState()](#contextclearstate)
  - [context.setTimeout(callback, ms)](#contextsettimeoutcallback-ms)
  - [context.clearTimeout(id)](#contextcleartimeoutid)
  - [context.clearTimeouts([id])](#contextcleartimeoutsid)
- [Object: Dispatcher](#object-dispatcher-backend) [Backend]
  - [Event: 'player:connected'](#event-playerconnected)
  - [Event: 'player:disconnected'](#event-playerdisconnected)
  - [Dispatcher.dispatch(event, context [, payload])](#dispatcherdispatchevent-context--payload)
- [Object: PubSub](#object-pubsub-frontend) [Frontend]
  - [Event: 'connection:open'](#event-connectionopen)
  - [Event: 'connection:close'](#event-connectionclose)
  - [PubSub.subscribe(event, listener)](#pubsubsubscribeevent-listener)
  - [PubSub.publish(event [, payload])](#pubsubpublishevent--payload)
  - [PubSub.unsubscribe(event, listener)](#pubsubunsubscribeevent-listener)
  - [PubSub.unsubscribeAll([force])](#pubsubunsubscribeallforce)
  - [PubSub.connect([url])](#pubsubconnecturl)
  - [PubSub.send(event [, payload])](#pubsubsendevent--payload)
  - [PubSub.ping()](#pubsubping)
- [Object: Router](#object-router-frontend) [Frontend]
  - [Router.on(path, handler)](#routeronpath-handler)
  - [Router.navigate(path [, replace])](#routernavigatepath--replace)
  - [Router.resolve([path])](#routerresolvepath)
  - [Router.setRoot(element)](#routersetrootelement)
- [Object: Context](#object-context-frontend) [Frontend]
  - [context.getState()](#contextgetstate-1)
  - [context.setState(nextState)](#contextsetstatenextstate)
  - [context.setCache(key, value)](#contextsetcachekey-value)
  - [context.getCache(key)](#contextgetcachekey)
  - [context.send(event [, payload])](#contextsendevent--payload-1)
  - [context.setTimeout(callback, ms)](#contextsettimeoutcallback-ms-1)
  - [context.setInterval(callback, ms)](#contextsetintervalcallback-ms)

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

### context.setTimeout(callback, ms)

* `callback` {Function} Callback to be called after `ms` milliseconds
* `ms` {Number} The callback delay in milliseconds

Simple wrapper for `window.setTimeout` that stores all timeouts inside of a game so we can clear them. Returns a generated UUID for the timeout.

### context.clearTimeout(id)

* `id` {Number} The ID of the timeout

Simple wrapper for `window.setTimeout` that stores all timeouts inside of a game so we can clear them.

### context.clearTimeouts([id])

* `id` {Number} The game ID. Default: `null`

Clear all (`clearTimeout`) stored timeouts of a game. If no ID is provided it will check if the connected client is within a game.

## Object: Dispatcher (backend)

### Event: 'player:connected'

* `payload` {Object} Contains the key `connectedAt` with a timestamp from `Date.now()`.

Emitted whenever a new WebSocket connection is made.

### Event: 'player:disconnected'

* `payload` {Object} Contains the key `disconnectedAt` with a timestamp from `Date.now()`.

Emitted whenever a WebSocket connection is closed.

### Dispatcher.dispatch(event, context [, payload])

* `event` {String} The event name.
* `context` {Object} See `Object: Context (backend)`.
* `payload` {Object} The message payload. Default `{}`.

## Object: PubSub (frontend)

### Event: 'connection:open'

Emitted whenever a new WebSocket connection is made.

### Event: 'connection:close'

Emitted whenever a WebSocket connection is closed.

### PubSub.subscribe(event, listener)

* `event` {String} The event name.
* `listener` {Function | HTMLElement} The function or element which will receive the event.

Adds a listener to `event`.

### PubSub.publish(event [, payload])

* `event` {String} The event name.
* `payload` {Object} The message payload. Default: `{}`.

Publishes an `event` to all listeners with `payload`.

### PubSub.unsubscribe(event, listener)

* `event` {String} The event name.
* `listener` {Function | HTMLElement} The listener that wants to unsubscribe.

Unsubscribes a `listener` from an `event`.

### PubSub.unsubscribeAll([force])

* `force` {Boolean} Wether we should unsubscribe all listeners or not. Default: `false`.

Unsubscribes all HTMLElement listeners, with `force` all functions will also be unsubscribed.

### PubSub.connect([url])

* `url` {String} WebSocket URL. Default: `null`

Opens a new WebSocket connection. If no URL is specified we'll try the previous one (if it exists).

### PubSub.send(event [, payload])

* `event` {String} The event name.
* `payload` {Object} The message payload. Default: `{}`.

Sends a message to the connected WebSocket server in the format of `{ event, payload }`.

### PubSub.ping()

Sends a *ping* message to the connected WebSocket server in order to keep the connection alive. This is called automatically ever 10 seconds if no message has been sent or received during that time.

## Object: Router (frontend)

### Router.on(path, handler)

* `path` {String} The URL.
* `handler` {Object} The path handler is an object of two keys: `path` and `view`.

Adds a `handler` that will invoke the `view` whenever the browser URL is the same as `path`.

### Router.navigate(path [, replace])

* `path` {String} The URL.
* `replace` {Boolean} Resets the push history. Default: `false`.

Navigate from one URL to another, this is added to the browser push history (unless `replace` is `true`).

### Router.resolve([path])

* `path` {String} The URL. Default: `null`.

Tries to resolve `path` by checking if a `handler` exists and then invoking the `view` function of that `handler`.

### Router.setRoot(element)

* `element` {HTMLElement} The root element.

Sets the root HTMLElement where *Views* will be mounted.

## Object: Context (frontend)

### context.getState()

Returns the current client state.

### context.setState(nextState)

* `nextState` {Object | Function} The new state to be merged with the old.

Merges the current client state with `nextState`. If called with a function this will receive the previous state and should return the `nextState`.

### context.setCache(key, value)

Wrapper function for `window.localStorage.setItem`.

### context.getCache(key)

Wrapper function for `window.localStorage.getItem`.

### context.send(event [, payload])

See `PubSub.send`.

### context.setTimeout(callback, ms)

* `callback` {Function} Callback to be called after `ms` milliseconds
* `ms` {Number} The callback delay in milliseconds

Queues a timer and returns the ID. Timers will be automatically cleared upon view changes and when a game ends.

### context.setInterval(callback, ms)

* `callback` {Function} Callback to be called after `ms` milliseconds as an interval
* `ms` {Number} The callback delay in milliseconds

Queues a timer and returns the ID. Timers will be automatically cleared upon view changes and when a game ends.