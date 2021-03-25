This document contains an overview of the state of an active game.

## Table of Contents

- [Entities](#entities)
  - [Game](#game)
  - [Station](#station)
  - [Team](#team)
  - [Player](#player)
  - [Example: Game state](#example-game-state)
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
      // 0 = game lobby, 1 = plan, 2 = play, 3 = game over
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
    loginTime: 5,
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
    // Array of spells (this will be added later)
    spells: [],
  },
  // Modified values
  properties: {},
};
```

### Example: Game state

Here's an example of a small active game of three teams:

``` js
const Game = {
  id: 'r84i-kg94-d7g6',
  name: 'The Game',
  intervalId: 147,
  callbacks: [],
  defaults: {
    planPhaseDuration: 30,
    playPhaseDuration: 60 * 5,
    nrOfSalaries: 10,
    phase: {
      type: 0,
      start: 0,
    }
  },
  properties: {
    planPhaseDuration: 30,
    playPhaseDuration: 300, // 300 seconds = 5 minutes
    nrOfSalaries: 10,
    phase: {
      type: 2,
      start: 127594719239,
    }
  },
  // Available tokens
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
  // Stations 
  stations: [
    {
      name: 'Station 1',
      defaults: {
        locked: false,
        loginTime: 5,
        loginMultiplier: 1,
        salaryMultiplier: 1,
      },
      properties: {
        // This station happens to be locked
        locked: true,
        loginTime: 5,
        loginMultiplier: 1,
        salaryMultiplier: 1,
      },
      // NOTE: These are in the same order as the teams
      racks: [
         {
          slots: [
            { token: 0 },
            { token: 1 },
            { token: 2 },
            { token: 0 },
            { token: 4 },
            { token: 6 },
            { token: -1 },
            { token: 7 },
          ]
        },
        {
          slots: [
            { token: 0 },
            { token: 1 },
            { token: 2 },
            { token: 0 },
            { token: 4 },
            { token: 6 },
            { token: -1 },
            { token: 7 },
          ]
        },
        {
          slots: [
            { token: 0 },
            { token: 1 },
            { token: 2 },
            { token: 0 },
            { token: 4 },
            { token: 6 },
            { token: -1 },
            { token: 7 },
          ]
        },
      ],
    },
    {
      name: 'Station 2',
      defaults: {
        locked: false,
        loginTime: 5,
        loginMultiplier: 1,
        salaryMultiplier: 1,
      },
      properties: {
        locked: false,
        loginTime: 5,
        loginMultiplier: 1,
        // Every team gets 50% more salary from this station
        salaryMultiplier: 1.5,
      },
      // NOTE: These are in the same order as the teams
      racks: [
         {
          slots: [
            { token: 0 },
            { token: 1 },
            { token: 2 },
            { token: 0 },
            { token: 4 },
            { token: 6 },
            { token: -1 },
            { token: 7 },
          ]
        },
        {
          slots: [
            { token: 0 },
            { token: 1 },
            { token: 2 },
            { token: 0 },
            { token: 4 },
            { token: 6 },
            { token: -1 },
            { token: 7 },
          ]
        },
        {
          slots: [
            { token: 0 },
            { token: 1 },
            { token: 2 },
            { token: 0 },
            { token: 4 },
            { token: 6 },
            { token: -1 },
            { token: 7 },
          ]
        },
      ],
    },
    {
      name: 'Station 3',
      defaults: {
        locked: false,
        loginTime: 5,
        loginMultiplier: 1,
        salaryMultiplier: 1,
      },
      properties: {
        locked: false,
        loginTime: 5,
        loginMultiplier: 1,
        salaryMultiplier: 1,
      },
      // NOTE: These are in the same order as the teams
      racks: [
         {
          slots: [
            { token: 0 },
            { token: 1 },
            { token: 2 },
            { token: 0 },
            { token: 4 },
            { token: 6 },
            { token: -1 },
            { token: 7 },
          ]
        },
        {
          slots: [
            { token: 0 },
            { token: 1 },
            { token: 2 },
            { token: 0 },
            { token: 4 },
            { token: 6 },
            { token: -1 },
            { token: 7 },
          ]
        },
        {
          slots: [
            { token: 0 },
            { token: 1 },
            { token: 2 },
            { token: 0 },
            { token: 4 },
            { token: 6 },
            { token: -1 },
            { token: 7 },
          ]
        },
      ],
    },
  ],
  // Teams
  teams: [
    {
      name: 'Team 1',
      crew: 2,
      defaults: {
        score: 0,
        locked: false,
        loginMultiplier: 1,
        salaryMultiplier: 1,
      },
      properties: {
        score: 25,
        locked: false,
        loginMultiplier: 1,
        salaryMultiplier: 1,
      },
    },
    {
      name: 'Team 2',
      crew: 4,
      defaults: {
        score: 0,
        locked: false,
        loginMultiplier: 1,
        salaryMultiplier: 1,
      },
      properties: {
        score: 19,
        locked: false,
        loginMultiplier: 1,
        salaryMultiplier: 1,
      },
    },
    {
      name: 'Team 3',
      crew: 0,
      defaults: {
        score: 0,
        locked: false,
        loginMultiplier: 1,
        salaryMultiplier: 1,
      },
      properties: {
        score: 10,
        locked: false,
        loginMultiplier: 1,
        salaryMultiplier: 1,
      },
    },
  ],
  // Players will be an object of { 'player-id': { playerObject } }
  players: {
    'd9ei-kf7d-1d6e': {
      // This player is in Team 1
      team: 0,
      defaults: {
        locked: false,
        immune: false,
        silenced: false,
        loginTimeMultiplier: 1,
        inStation: null,
        pocket: -1,
        pocketLocked: false,
        temporaryPocket: -1,
        temporaryPocketLocked: true,
        spells: [],
      },
      properties: {
        locked: false,
        immune: false,
        silenced: false,
        loginTimeMultiplier: 1,
        // This player is inside the third station
        inStation: {
          station: 2,
          start: 1275892344,
          loginTime: 7, // They had 7 seconds login time
        },
        // And has a "D" token in their pocket
        pocket: 3,
        pocketLocked: false,
        temporaryPocket: -1,
        temporaryPocketLocked: true,
        spells: [],
      },
    },
    '7fjk-4dd7-v4s5': {
      // This player is in Team 2
      team: 1,
      defaults: {
        locked: false,
        immune: false,
        silenced: false,
        loginTimeMultiplier: 1,
        inStation: null,
        pocket: -1,
        pocketLocked: false,
        temporaryPocket: -1,
        temporaryPocketLocked: true,
        spells: [],
      },
      properties: {
        // This player is currently locked (could be an Annoy spell)
        locked: true,
        immune: false,
        silenced: false,
        loginTimeMultiplier: 1,
        // This player is inside the first station
        inStation: {
          station: 0,
          start: 1238763455123, // When the logged in (timestamp)
          loginTime: 5, // What login time they had when they logged in
        },
        pocket: -1,
        pocketLocked: false,
        temporaryPocket: -1,
        temporaryPocketLocked: true,
        spells: [],
      },
    },
    'k77d-5dt4-q4we': {
      // This player is in Team 3
      team: 2,
      defaults: {
        locked: false,
        immune: false,
        silenced: false,
        loginTimeMultiplier: 1,
        inStation: null,
        pocket: -1,
        pocketLocked: false,
        temporaryPocket: -1,
        temporaryPocketLocked: true,
        spells: [],
      },
      properties: {
        locked: false,
        immune: false,
        silenced: false,
        loginTimeMultiplier: 1,
        // Hasn't logged into any station yet
        inStation: null,
        // This player has an "A" in the pocket
        pocket: 0,
        pocketLocked: false,
        // This player has an "A" in their temporary pocket
        temporaryPocket: 0,
        // Which they've unlocked
        temporaryPocketLocked: false,
        spells: [],
      },
    },
  },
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
