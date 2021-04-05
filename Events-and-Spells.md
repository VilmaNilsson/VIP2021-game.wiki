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
- 


## Spells