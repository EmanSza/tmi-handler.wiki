# Command Files
Command Files are designed to be flexible on your side

All parameters as inside objects, so you can remove/add them as you need
```js
// Inside your command folder create a command file called whatever
module.exports = {
    // Name is what ur command name will be called by, so here !ping will call this command
    name : "ping",
    // If the command can be used by only moderators or not
    modOnly : false,

    cooldown: 3000, // set 3 seconds cooldown

    // Now we will write the bit that will actually execute the code
    execute({client, channel, userstate, message, self, args}) {
        // Now we will simply tell the bot to send a message
        client.say(channel, "Pong!");
    }
    // Congrats you just made a command!
}
```

# Multiple commands per file
You can also make more than one command per command file by exporting an array of commands!

```js
module.exports = [
    {
        name: "ping",

        modOnly: false,

        execute({client, channel}){
            client.say(channel, "Pong!");
        }
    },
    {
        name: "say",

        modOnly: true,

        execute({client, channel, args}){
            client.say(channel, args.join(" "));
        }
    }
]

```
