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

# Event Paramaters
 - There are so many paramaters so for a better visual visit [here](https://github.com/tmijs/docs/blob/gh-pages/_posts/v1.4.2/2019-03-03-Events.md)
    - channel
    - userstate
    - client
    - self
    - username
    - reason
    - message
    - deletedMessage
    - msgid
    - messageCloned
    - address
    - port
    - enabled
    - sets
    - obj
    - sender
    - viewers
    - autohost
    - mods
    - latency
    - streakMonths
    - methods
    - state
    - length
    - recipent
    - numOfSubs
    - duration
    - vips
    - from