# Event Files
Events are ran by the name you pass into the file, but you cannot have duplicated events (that will throw an error).
Also, subdirectories aren't supported in events.

Parameters are also inside an object
```js
module.exports = {
    // As the paramaters we support all the params in our Event Paramaters Section
    event: "ban",

    execute({client, channel, username}) {
        // Now we will write a simple message out saying who was banned!
        client.say(channel, `${username} Was Banned!`)
    }
    // Congrats you just made a event
}
```