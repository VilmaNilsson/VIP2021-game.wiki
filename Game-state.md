This document contains an overview of the state of an active game.

## Table of Contents

- [Entities](#entities)
  - [Game](#game)
  - [Station](#station)
  - [Tokens](#tokens)
  - [Team](#team)
  - [Player](#player)
- [Game life cycle](#game-life-cycle)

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
  // Queued spells are stored inside of an array so all can be canceled when the game ends
  timeouts: [],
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
      // 0 = game lobby, 1 = plan, 2 = play, 3 = game over
      type: 0,
      // Timestamp of when the phase started
      start: 0,
      // Duration of the phase in seconds
      duration: 0,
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

A station has the following attributes:

``` js
const Station = {
  // Name of the station
  name: '',
  // Default values
  defaults: {
    // Wether the station is locked or not
    locked: false,
    // Login time in seconds
    loginTime: 7,
    // Login multiplier (eg. 50% more login time would be 1.5)
    loginMultiplier: 1,
    // Salary multiplier (eg. 10% more salary would be 1.1)
    salaryMultiplier: 1,
  },
  // Modified values of `defaults`
  properties: {},
  // These are the token racks for each team (see below)
  racks: [],
};
```

## Tokens

The `racks` attribute of a station will be based on the number of teams (each team has their own rack of tokens).

Lets say we have a game of three teams, that would mean each station would have three racks, where each rack consists of slots equal to the number of tokens (and each slot contains one token).

``` js
const Station = {
  // ...
  racks: [
    {
      slots: [
        { token: 0 }, // The token value is an index (from the array of tokens, see blow)
        { token: 1 },
        { token: 2 },
        { token: 0 },
        { token: 4 },
        { token: 6 },
        { token: -1 }, // -1 = means the slot is empty
        { token: 7 },
      ]
    },
    // etc.
  ],
};
```

These `tokens` arrays are the token slots and each slot contains an index of the token (which is stored within a game). These arrays are what we'll use to determine what team has the most tokens (in order to calculate their salary).

``` js
const Game = {
  // ...
  tokens: [
    { name: 'A' },
    { name: 'B' },
    { name: 'C' },
    { name: 'D' },
    { name: 'E' },
    { name: 'F' },
    { name: 'G' },
    { name: 'H' },
  ],
};
```

Do note that the tokens will most likely contain paths to icon files in the future.

### Team

A team has the following attributes:

``` js
const Team = {
  // Name of the team (might be automatically generated)
  name: '',
  // Index of what Crew the team has chosen (this will be stored somewhere else)
  crew: -1,
  // Default values
  defaults: {
    // The team score (from salaries)
    score: 0,
    // Wether the whole team is locked or not
    locked: false,
    // If the player is immune to spells
    immune: false,
    // If the player is unable to cast spells
    silenced: false,
    // The team could have longer login times
    loginMultiplier: 1,
    // The team could get more or less salary
    salaryMultiplier: 1,
  },
  // Modified values
  properties: {},
};
```

### Player

A player has the following attributes:

``` js
const Player = {
  // Array index of what team the player has joined (-1 = none)
  team: -1,
  // Default values
  defaults: {
    // If the player is able to do anything
    locked: false,
    // If the player is immune to spells
    immune: false,
    // If the player is unable to cast spells
    silenced: false,
    // The player might have longer login times
    loginTimeMultiplier: 1,

    // The user isn't logged into any station
    inStation: null,
    // However when they are it will look like this:
    inStation: {
      station: 1, // The station index
      start: 12489755367, // Timestamp of when they started to log in
      loginTime: 5, // The login time when they started to log in
    },

    // Index of the current token in the pocket (-1 = none)
    pocket: -1,
    // If the temporary pocket is locked
    pocketLocked: false,
    // Index of the current token in the temporary pocket (-1 = none)
    temporaryPocket: -1,
    // If the temporary pocket is locked
    temporaryPocketLocked: true,
    // Array of selected spells (this controls what spells the
    // player can actually play)
    spells: [],
  },
  // Modified values
  properties: {},
};
```

## Game life cycle

Creating a new game (for now) is done by sending the `game:create` event, coupled with this you can send a payload containing `{ name, nrOfTeams, nrOfStations }` (defaults to 4 teams and 6 stations).

In the browser console you would do it by:

``` js
DEBUG.PubSub.send('game:create', { name: 'My game', nrOfTeams: 2, nrOfStations: 4 });
```

This creates the game **but** it does **not** start the game. Starting the game is done by sending the event `game:start`. I've added (for testing purposes) two keys to the payload `{ planDuration, playDuration }` which are the duration of our phases *in seconds*. If these are not sent we'll use our default values for these (30 seconds and 5 minutes respectively).

``` js
DEBUG.PubSub.send('game:start', { planDuration: 10, playDuration: 50 });
```

When a game is started it will first broadcast a `game:phase` event containing `{ type, start }`, *type* is what phase we're in (1 = plan, 2 = play) and *start* is a timestamp of when it was started. After the planning phase is done it will broadcast the start of the play phase. For the duration of our play phase the server will broadcast the event `game:salary` for each tick (ie. salary), without any payload (for now).

When the game is over the server will broadcast the final `game:phase` event (3 = game over).

### Spell example: Lock Station

I've added the spell "Lock Station" which locks a station until the next salary. You can try this out by sending:

``` js
DEBUG.PubSub.send('spell:lock:station', { station: 0 }); // 0 is the station index
```
