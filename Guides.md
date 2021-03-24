This document contains guides for working with both the backend and frontend.

## Table of Contents

- [A chatroom application]()
  - [Creating a View]()
  - [Creating reusable Components]()
  - [Sending and receiving messages]()
  - [Working with the server and client State]()
- [Debugging](#debugging)

## A chatroom application

This guide is based on the example application found on the [A Chatroom Application](https://github.com/VilmaNilsson/VIP2021-game/tree/a-chatroom-application) branch.

### Creating a View

### Creating reusable Components

### Sending and receiving messages

### Working with the server and client State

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