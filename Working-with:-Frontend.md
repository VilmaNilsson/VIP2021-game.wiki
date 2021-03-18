This document contains an overview of working with the Frontend. The [API documentation](https://github.com/VilmaNilsson/VIP2021-game/wiki/API) contains all function and object definitions.

## Table of Contents

- [The Client-Side](#the-client-side)
  - [Views](#views)
    - [Listening to WebSocket Events](#listening-to-websocket-events)
    - [Sending data to our WebSocket server](#sending-data-to-our-websocket-server)
  - [Components](#components)
    - [Navigation](#navigation)
    - [Working with the application state](#working-with-the-application-state)
  - [Event Handlers](#event-handlers)
  - [Styles](#styles)
 

## The Client-Side

All of the code related to the client-side is placed within the folder `src/`.

The client-side can be divided into four parts:

1. **Views:** these are all of the main pages of the application, such as the home page, the login page, an active game, etc.
2. **Components:** these are smaller parts contained within a page (ie. a View), such as the navigation, stations, a token, etc.
3. **Events:** these are the event handlers for websocket and custom events.
4. **Styles:** these are all of the CSS files used within the project, these are separated into different files **but** all imported within `src/styles/index.css`.

*Views will consist of one or more Components.*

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

All Views needs to be imported within `src/views/index.js`:

``` js
import homePage from './homepage.js';

export default {
  homePage,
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

Components share many similarities with Views but with a couple of exceptions. Components are also functions but they **must** receive an HTML element as the first argument. What you do with this element (listen to events, send data to our WebSocket server, etc.) is up to you. This function should also return the (modified) element.

Since Components are parts of a View the example below will contain both.

**Component**

``` js
// NOTE: The first argument is an HTML element
function DemoBox(el) {

  el.innerHTML = `
    <p>This will be filled with data from our server</p>
    <button id="send-hello">Click me!</button>
  `;

  const button = el.querySelector('#send-hello');

  // When someone presses our button we'll send a message to our server
  button.addEventListener('click', () => {
    const payload = { message: 'Hi everybody!' };
    // NOTE: this sends a message to our WebSocket server
    button.send('game:hello', payload);
  });

  const p = el.querySelector('p');

  // We'll listen to the same event that our button sends
  p.subscribe('game:hello', (event) => {
    const payload = event.detail;
    // And update our <p> with that message
    p.innerHTML = `Received a message: ${payload.message}`;
  });   

  return el;
}

// Components are directly exported (don't forget "default")
export default DemoBox;
```

All Components needs to be imported into `src/components/index.js`:

``` js
import DemoBox from './demobox';

export {
  DemoBox,
};
```

**View** (that uses `DemoBox`)

``` js
// Lets import our DemoBox Component
import { DemoBox } from '../components';

function GamePage() {
  const el = document.createElement('div');
  el.id = 'game-page';

  el.innerHTML = `
    <h1>Welcome to the Game Page!</h1>
    <div id="demo-box"></div>
  `;
  
  // We send the <div id="demo-box"> to our Component,
  // this makes our Component reusable across multiple Views.
  DemoBox(el.querySelector('#demo-box'));

  return el;
}

// Export our View
export default {
  path: '/game',
  view: GamePage,
};
```

#### Navigation

All HTML elements has the function `navigate` in order to navigate the user from one View to another. This function takes one argument: the path (eg. '/game', '/home', etc.). This function can be used within a View or Component.

``` js
function DemoBox(el) {

  el.innerHTML = `
    <button id="to-home">Lets go Home!</button>
  `;

  const button = el.querySelector('#to-home');

  // When someone presses our button we'll send a message to our server
  button.addEventListener('click', () => {
    // NOTE: this navigates the user to the View connected to the path "/home"
    button.navigate('/home');
  });

  return el;
}

export default DemoBox;
```

#### Working with the application state

Working with the application state is done by importing the module `context`, which is an object containing (for now) two functions that operate on the application state (`getState` and `setState`).

``` js
import Context from '../context';

function HomePage() {
  const el = document.createElement('div');

  // ...

  // Get the current state
  // =====================

  // This fetches the current state
  const state = Context.getState();
  // Let's imagine we had the username stored within it,
  // we could then use this within our HTML elements
  const { username } = state;

  // Update the current state
  // ========================

  // Let's imagine the player changed their username
  const someNewData = { username: 'Jane' };
  // We can pass `setState` an object, the properties of this object
  // will be merged with the current state
  Context.setState(someNewData);

  // Or we'll get the current state, add to it, and then update it
  const state = context.getState();
  state.players = [...state.players, 'Jackie'];
  context.setState(state);

  // ...

  return el;
}

export default {
  path: '/',
  view: HomePage,
};
```

### Event Handlers

The frontend has a folder called `events` where we'll store our websocket event handlers (just like the backend does).

For example we could have a function that listens to whenever we receive the event `chat:message` inside `src/events/chat.js`:

``` js
function chatMessage(context, payload) {
  // Do something
}

export default {
  'chat:message': chatMessage,
};
```

These event handlers receive (just like the backend) two arguments; the context (working with state and sending messages) and the payload (the data we received). Check the API documentation for further information on what functions the `context` object has.

All handlers will also have to be exported within `src/events/index.js`:

``` js
import chat from './chat';

export default {
  chat,
};
```

### Styles

Whenever you're working on a View or a Component it's recommended to create a smaller CSS file for that View or Component. These would then have to be imported within `src/styles/index.css`.

**NOTE:** it's important that you choose proper names in your CSS files for *classes*, *ids*, etc. Prefer having some prefix attached to each class or id (eg. `.navigation-item`, `.token-name`, `.station-name`, etc.).