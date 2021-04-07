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
DEBUG.PubSub.send('game:create', { name: 'My Game', nrOfTeams: 4, nrOfStations: 6 });

// Remember teams is an array (0 is the first team)
DEBUG.PubSub.send('team:join', { team: 0 });

// Join someone else's game
DEBUG.PubSub.send('game:join', { name: 'My Game' });

// Start a new game (can only do this if you created it),
// you are also able to set the phase durations here
DEBUG.PubSub.send('game:start', { planDuration: 10, playDuration: 120 });

// Remember stations is an array (0 is the first station)
DEBUG.PubSub.send('station:login', { station: 0 });

// We have the keys `from` and `to` which we'll use to decide from where
// and to where a token should be placed, eg. from slot 2 to my pocket.
// Both `from` and `to` can have the same values:
//  1. 'pocket' (the players regular pocket)
//  2. 'temporary-pocket' (the temporary pocket, if its been activated)
//  3. A number (1, 2, 3, ...), this is equal to one of the slots in the
//     station that the user is logged in to
DEBUG.PubSub.send('token:swap', { from: 1, to: 'pocket' });
```