This document contains an overview of all *Events* and *Spells*.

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
  - Broadcasts: `game:phase`
  - Broadcasts: `game:salary`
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

## Spells

- `spell:activate:temporary-pocket`
  - Sends: `player:activated:temporary-pocket`
  - Sends: `player:locked:temporary-pocket`
- `spell:stations:double-salary`
  - Broadcasts (game): `stations:double-salary`
  - Broadcasts (game): `stations:double-salary:faded`
- `spell:station:double-salary`
  - Broadcasts (game): `station:double-salary`
  - Broadcasts (game): `station:double-salary:faded`
- `spell:stations:half-salary`
  - Broadcasts (game): `stations:half-salary`
  - Broadcasts (game): `stations:half-salary:faded`
- `spell:station:half-salary`
  - Broadcasts (game): `station:half-salary`
  - Broadcasts (game): `station:half-salary:faded`

