This document contains a short introduction to how Spells are created.

## Spells

Spells are the same as our regular *Event Handlers* but instead operate on an active Game (which could be setting a station to being locked or giving a team less salary). Spells are placed inside of the `spells/` folder (instead of *events*). Spells can either be permanent or last for *X* seconds. Temporary spells need to invoke `context.setTimeout` (works the same as the regular `setTimeout`) and pass a callback that will reset what the spell did at first.

Here's an example of the "lock station" spell which would last for 30 seconds:

``` js
// Inside of actions/station-lock.js
function stationLockAction(context, payload) {
  // First we'll get the game state
  const game = context.getGameState();

  // Don't forget to do some error checking, for now we can fail with errorCodes 0, 1, 2, etc.
  if (!game) {
    context.send('action:station:lock:fail', { errorCode: 0 });
    return false;
  }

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
  context.broadcastToGame('action:station:locked', { station: stationIndex });

  // Now: we want to make this spell only last 30 seconds, which means
  // in 30 seconds we want to reset whatever we just did
  context.setTimeout(() => {
    // We'll just do the reverse for resetting
    const game = context.getGameState();
    const stationIndex = payload.station;
    const station = game.stations[stationIndex];
    station.properties.locked = false;
    game.stations[stationIndex] = station;
    context.updateGameState(game);
    context.broadcastToGame('action:station:unlocked', { station: stationIndex });
  }, 30 * 1000); // Times are in milliseconds

  // NOTE: this is crucial, this determines wether the use of the action worked or not
  return true;
}

module.exports = {
  'action:station:lock': stationLockAction,
};
```