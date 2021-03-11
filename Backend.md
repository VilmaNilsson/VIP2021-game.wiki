## Working with HTTP

The HTTP routing is done via [Express](https://expressjs.com). All routes are placed within the folder `routes/`.

Adding a new route is done by creating a new file, eg. `routes/players.js`, and then importing it in `routes/index.js`. For example:

**players.js**

``` js
const express = require('express');
// Create a new router
const router = express.Router();

// This would then be accessed via "/players"
router.get('/', (req, res) => {
  res.send('This is the base path');
});

// This would then be accessed via "/players/123", "/players/456", etc.
router.get('/:id', (req, res) => {
  const id = req.params.id;
  res.send(`This is a route with a parameter: ${id}`);
});

// You have to export the router
module.exports = router;
```

Add your newly created route to `routes/index.js`.

``` js
// Include our router for the player endpoint
const player = require('./player');

// This is where the base path gets defined
module.exports = {
  '/player': player
};
```

All routes will be included within `routes/index.js`, so this is a very brief example.

## Working with WebSockets