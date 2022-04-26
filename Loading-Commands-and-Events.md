# Loading Command and Events

## loadCommands() method
``loadCommands(path?)`` - Loads all commands in specified directory, or `/commands` if none is specified

Examples:

```js

const tmiHandler = require('tmi-handler');

const handler = new tmiHandler ()
    .loadCommands("/src/commands");
```
```js

const tmiHandler = require('tmi-handler');

const handler = new tmiHandler ()
    .loadCommands(); // will load files in /commands
```
## load Events method
``loadEvents(path?)`` - Loads all events in specified directory, or `/events` if none is specified

Examples:

```js

const tmiHandler = require('tmi-handler');

const handler = new tmiHandler ()
    .loadEvents("/src/events")
```
```js

const tmiHandler = require('tmi-handler');

const handler = new tmiHandler ()
    .loadEvents(); // will load files in /events
```