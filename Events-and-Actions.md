This document contains an overview of all *Events* and *Actions*.

## Events

- `player:disconnect`
  - Broadcasts: `player:disconnect`
- `debug:state`
  - Sends: `debug:state`
- `debug:state:clear`
  - Sends: `debug:state`
- `game:create`
  - Sends: `game:created`
- `game:start`
  - Broadcasts (game): `game:phase`
  - Broadcasts (game): `game:score`
  - Broadcasts (game): `game:salary`
- `game:leave`
  - Broadcasts (game): `player:left`
- `game:join`
  - Broadcasts (game): `player:joined`
  - Sends: `game:joined`
  - Sends: `player:you`
- `player:login`
  - Broadcasts: `player:login`
  - Sends: `player:you`
- `station:login`
  - Sends: `station:login:wait`
  - Sends: `station:login:done`
- `team:join`
  - Broadcasts: `team:joined`
  - Sends: `team:yours`
- `team:leave`
  - Broadcasts: `team:left`
  - Sends: `team:yours`

## Actions

All actions are cast via the `player:action` event, with the event (name) of the action and the index (incase the player has more of the same action).

- `action:player:secret-cargo`
  - Sends: `action:player:secret-cargo`
  - Sends: `action:player:secret-cargo:faded`
  - Sends: `action:player:secret-cargo:fail`
- `action:station:lock`
  - Broadcasts (game): `action:station:locked`
  - Broadcasts (game): `action:station:locked:faded`
  - Sends: `action:station:lock:fail`

