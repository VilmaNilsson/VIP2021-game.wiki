This document contains an overview of the state of an active game.

## Entities

An active game consists of 4 entities, each of these is something that can be affected by player actions (swapping a token, logging into a station, etc.) or spells (lock a station, longer login durations, etc.). These entities are: Game, Station, Team and Player. The three latter are contained within a Game.

These entities are basic objects and all contain two main attributes: *defaults* and *properties*. The *defaults* are the base values for an entity, such as a station having a login time of 5 seconds or a player not being locked from the start. The *properties* are the modified values (based on *defaults*), such as a station being locked for 30 seconds or a player being unable to cast spells. By having these two groups of attributes we can access the modified and unmodified value of an entity.

### Game

A game has the following attributes:

``` js
const Game = {
  // A generated UUID
  id: '',
  // Name of the game
  name: '',
  // Whenever a game starts we'll start a running interval,
  // this interval will then, for each tick, broadcast salaries
  intervalId: 0,
  // Spells (and others) can queue callbacks that will be invoked
  // on the next salary 'tick'
  callbacks: [],
  // Default values
  defaults: {
    // Plan phase duration (seconds)
    planPhaseDuration: 30,
    // Play phase duration (seconds)
    playPhaseDuration: 60 * 5,
    // Number of salaries (which is the same as number of 'ticks' for our interval)
    nrOfSalaries: 10,
    // The current active phase
    phase: {
      // 0 = no phase, 1 = plan, 2 = play
      type: 0,
      // Timestamp of when the phase started
      start: 0,
    }
  },
  // These will be the same as `defaults`, but might be modified later
  properties: {},
  // Available tokens
  tokens: [],
  // Stations 
  stations: [],
  // Teams
  teams: [],
  // Players will be an object of { 'player-id': { playerObject } }
  players: {},
};
```

### Station

### Team

### Player

## Example: Game state