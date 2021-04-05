This document contains a short introduction to how Spells are created.

## Table of Contents

- [Spells]()

## Spells

Spells are the same as our regular *Event Handlers* but instead operate on an active Game (which could be setting a station to being locked or giving a team less salary). Spells are placed inside of the `spells/` folder (instead of *events*). Spells can either be permanent, last for X seconds or be active up until the next salary.

Here's an example of the "lock station" spell which would last for 30 seconds:

``` js
// Inside of spells/station.js
function lockStationSpell(context, payload) {
  // First we'll get the game state
  const game = context.getGameState();
  // In this spell we'll receive the station index (the one to be locked)
  const stationIndex = payload.station;
  // We'll extract the station
  const station = game.stations[stationIndex];
  // We always use the `properties` key for changing values
  station.properties.locked = true;
  // Then we'll insert the station once it has been modified
  game.stations[stationIndex] = station;
  // Save our changes
  context.updateGameState(game);
  // And broadcast it to all players
  context.broadcastToGame('station:locked', { station: stationIndex });

  // Now: we want to make this spell only last 30 seconds, which means
  // in 30 seconds we want to reset whatever we just did
  setTimeout(() => {
    // We'll just do the reverse for resetting
    const game = context.getGameState();
    const stationIndex = payload.station;
    const station = game.stations[stationIndex];
    station.properties.locked = false;
    game.stations[stationIndex] = station;
    context.updateGameState(game);
    context.broadcastToGame('station:unlocked', { station: stationIndex });
  }, 30 * 1000); // Times are in milliseconds
}

module.exports = {
  'spell:lock:station': lockStationSpell,
};
```

If we instead wanted our lock spell to last up until the next salary we would call `context.onNextGameTick(callback)`, which takes a callback (just like setTimeout) but calls this callback on the next salary (only once).

``` js
function lockStationSpell(context, payload) {
  // ... lock the station ...

  // Pass a function that will be called on the next salary
  context.onNextGameTick(() => {
    // ... unlock the station ...
  });
}

// ...
```