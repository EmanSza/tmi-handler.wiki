## Channels Parameter
``channels`` - The channels that the bot will connect to. This can be changed later using `client.join()`

```js

const tmiHandler = require('tmi-handler');

const tmiHandlerHandler = new tmiHandler ({
    channels : ["Array", "Of", "Channel", "Names"]
})
```
## Debug Parameter
``debug`` -  Enables or disables tmi.js debugging

```js

const tmiHandler = require('tmi-handler');

const tmiHandlerHandler = new tmiHandler ({
    debug: true
})
```
## Prefix Parameter
``prefix`` -  Prefix for your bot commands

```js

const tmiHandler = require('tmi-handler');

const tmiHandlerHandler = new tmiHandler ({
    prefix: "?"
})
```
## Content Creator Parameter
``contentCreator`` -  Enables or disables sensitive information (Username and Password) in debugging

```js

const tmiHandler = require('tmi-handler');

const tmiHandlerHandler = new tmiHandler ({
    contentCreator: true
})
```

## Global Cooldown Parameter
``globalCooldown`` - Global cooldown for all commands, in milliseconds

```js

const tmiHandler = require('tmi-handler');

const tmiHandlerHandler = new tmiHandler ({
    gloabalCooldown: 1000 // 1 seconds cooldown
})
```

## Reconnect Paramater
``reconnect`` -  Enables or disables tmi.js reconnect

```js

const tmiHandler = require('tmi-handler');

const tmiHandlerHandler = new tmiHandler ({
    reconnect: true
})
```

## Username Parameter
``username`` - The username of your bot

```js

const tmiHandler = require('tmi-handler');

const tmiHandlerHandler = new tmiHandler ({
    username: 'your username'
})
```
## Password Parameter
``password`` - The password (token) of your bot

```js

const tmiHandler = require('tmi-handler');

const tmiHandlerHandler = new tmiHandler ({
    password: 'oauth:398b49348fdsk423'
})
```
## Self Detection Parameter
``selfDetection`` -  Whether the bot should ignore it's own messages

```js

const tmiHandler = require('tmi-handler');

const tmiHandlerHandler = new tmiHandler ({
    selfDetection: true
})
```
## TypeScript Parameter
``typeScript`` - Whether your code is written in TypeScript instead of JavaScript

```js

const tmiHandler = require('tmi-handler');

const tmiHandlerHandler = new tmiHandler ({
    typeScript: true
})
```