This handler is all built into a class, so we need to initialize it!
```js

const tmiHandler = require('tmi-handler');

// Now Let us input the options into the class
const handler = new tmiHandler ({
    // All Options besides tmiHandler are inputed within a object
            // More information will be within the documentation below
            channels: ['test'],
            username: 'test',
            password: 'test',
            debug: true,

            // If you are a content creator and dont want senseitive information showing in the console turn this to true
            contentCreator: false,

            reconnect: true   
});
    // Now we Run the functions to load commands and events
    // You can load both synchronously or asynchronously
    handler.loadCommandsSync("/commands");
    handler.loadEventsSync("/commands");
```