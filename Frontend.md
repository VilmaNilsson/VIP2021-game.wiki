This document contains descriptions and examples. The [API documentation](https://github.com/VilmaNilsson/VIP2021-game/wiki/API) contains all function and object definitions.

## The Client-Side

All of the code related to the client-side is placed within the folder `src/`.

The client-side can be divided into three parts:

1. **Views:** these are all of the main pages of the application, such as the home page, the login page, an active game, etc.
2. **Components:** these are smaller parts contained within a page (ie. a View), such as the navigation bar, list of station, a token, etc.
3. **Styles:** these are all of the CSS files used within the project, these are separated into different files **but** all imported within `src/styles/index.css`.

Views will consist of one or more Components.

### Views

Views are the main pages of our application and stored within the folder `src/views/`. Each View consists of one function which creates all relevant HTML elements (however, some of these elements will later be Components). This function can also add listeners for user events (click, mouseover, etc.) and WebSocket events (player:login, token:move, etc.).

A basic View could look like this:

``` js
function HomePage() {
  const el = document.createElement('div');
  el.id = 'home-page';

  el.innerHTML = `
    <h1>Welcome home!</h1>
    <p>This is our site.</p>
  `;

  // NOTE: it's really important that this function returns the root element
  return el;
}

// We then need to export our component, when exporting we should at least add
// these two properties:
export default {
  path: '/',        // The path is the same as the Browser URL for this View
  view: HomePage,   // The actual function of our View
};
```

#### Listening to WebSocket Events

All HTML elements uses the function `subscribe` in order to listen to events sent from our WebSocket server. This function takes two arguments: the event name and the actual event (with its data).

``` js
function GamePage() {
  const el = document.createElement('div');
  el.id = 'game-page';

  el.innerHTML = `
    <h1>Welcome to the Game Page!</h1>
    <p id="game-intro">This is our site.</p>
  `;

  // NOTE: we're using `el.querySelector` to search within our root element,
  //       not within the whole HTML document (ie. via document.querySelector).
  const gameIntro = el.querySelector('#game-intro');

  gameIntro.subscribe('player:joined', (event) => {
    // NOTE: all data from our WebSocket server gets stored within `event.detail`
    const payload = event.detail;

    // Lets say we received the username of the player that just joined
    gameIntro.innerHTML = `
       Welcome to the game: ${payload.username}!
    `;
  });

  return el;
}

// Export our View
export default {
  path: '/game',
  view: GamePage,
};
```

#### Sending data to our WebSocket server

All HTML elements uses the function `send` in order to send data to our WebSocket server. This function takes two arguments: the event name and the data to be sent.

``` js
function GamePage() {
  const el = document.createElement('div');
  el.id = 'game-page';

  el.innerHTML = `
    <h1>Welcome to the Game Page!</h1>
    <button id="send-hello">Click me!</button>
  `;

  const button = el.querySelector('#send-hello');

  button.addEventListener('click', () => {
    const payload = { message: 'Hi everybody!' };
    // NOTE: this sends a message to our WebSocket server
    button.send('game:hello', payload);
  });

  return el;
}

// Export our View
export default {
  path: '/game',
  view: GamePage,
};
```

### Components

### Styles

Whenever you're working on a View or a Component it's recommended to create a smaller CSS file for that View or Component. These would then have to be imported within `src/styles/index.css`.

**NOTE:** it's important that you choose proper names in your CSS files for *classes*, *ids*, etc. Prefer having some prefix attached to each class or id (eg. `.navigation-item`, `.token-name`, `.station-name`, etc.).