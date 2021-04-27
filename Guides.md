This document contains guides for working with both the backend and frontend.

## Table of Contents

- [Debugging](#debugging)
- [Game testing](#game-testing)

## Debugging

In the browser console you have access to the object `DEBUG` which contains references to `PubSub`, `Router` and `Context`. This makes it easy to both inspect them and call their functions. The server has a special event called `debug:state` that returns the whole server state.

For example, within the browser console you could run:

``` js
// Manually publish an event (for the frontend)
DEBUG.PubSub.publish('event:name', { payload });

// Get the server state (by sending a message)
DEBUG.PubSub.send('debug:state');

// Clear the server state
DEBUG.PubSub.send('debug:state:clear');

// Manually navigate to a view
DEBUG.Router.navigate('/game');

// Get all of the client state
DEBUG.Context.getState();
```

## Game testing

``` js
// Login (ie. give yourself a username)
DEBUG.PubSub.send('player:login', { username: 'Jane01' });

// Create a new game
DEBUG.PubSub.send('game:create', {
  name: 'My Game',
  nrOfTeams: 4,
  nrOfStations: 6,
  planDuration: 30,
  playDuration: 5 * 60,
});

// Join a game you didn't create
DEBUG.PubSub.send('game:join', { name: 'My Game' });

// Remember teams is an array (0 is the first team)
DEBUG.PubSub.send('team:join', { team: 0 });

// Start a new game (can only do this if you created it)
DEBUG.PubSub.send('game:start', {});

// The plan phase will first be broadcasted, during this phase you can select actions
DEBUG.PubSub.send('player:action:select', { event: 'action:station:lock' });

// Or deselect already selected actions
DEBUG.PubSub.send('player:action:deselect', { event: 'action:station:lock' });

// When the game is actually started you can do stuff like logging into a station
// Remember stations is an array (0 is the first station)
DEBUG.PubSub.send('station:login', { station: 0 });

// Or play an action (index = incase the player has multiple actions of the same one)
DEBUG.PubSub.send('play:action', { event: 'action:station:lock', station: 0, index: 1 });

// Swapping tokens:
// ================
// We have the keys `from` and `to` which we'll use to decide from where
// and to where a token should be placed, eg. from slot 2 to my cargo.
// Both `from` and `to` can have the same values:
//  1. 'cargo' (the players regular cargo)
//  2. 'secret-cargo' (the secret cargo, if its been activated)
//  3. A number: 0, 1, 2, ..., this is the index of the slot in the rack of your team

// From slot 2 (index based) to my pocket
DEBUG.PubSub.send('token:swap', { from: 1, to: 'cargo' });

// From my pocket to slot 4
DEBUG.PubSub.send('token:swap', { from: 'secret-cargo', to: 3' });
```