This document contains descriptions and examples. The [API documentation](https://github.com/VilmaNilsson/VIP2021-game/wiki/API) contains all function and object definitions.

## The Client-Side

All of the code related to the client-side is placed within the folder `src/`.

The client-side can be divided into three parts:

1. **Views:** these are all of the main pages of the application, such as the home page, the login page, an active game, etc.
2. **Components:** these are smaller parts contained within a page (ie. a View), such as the navigation bar, list of station, a token, etc.
3. **Styles:** these are all of the CSS files used within the project, these are separated into different files **but** all imported within `src/styles/index.css`.

Views will consist of one or more Components.

### Views

### Components

### Styles

Whenever you're working on a View or a Component it's recommended to create a smaller CSS file for that View or Component. These would then have to be imported within `src/styles/index.css`.

**NOTE:** it's important that you choose proper names in your CSS files for *classes*, *ids*, etc. Prefer having some prefix attached to each class or id (eg. `.navigation-item`, `.token-name`, `.station-name`, etc.).