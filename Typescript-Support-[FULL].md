# TypeScript support
Type definitions and major TypeScript support was added in 1.3!

To run your `.ts` command files, pass the `typeScript` option as true
```js
import tmiHandler from "tmi-handler";

const handler = new tmiHandler({
    typeScript: true,

    // other options
})

// You can await these in case you need

handler.loadCommands("/src/commands");
handler.loadEvents("/src/events"); // these two will look for .ts files
```

## Command files in TypeScript
```js
import { TmiCommand } from "tmi-handler";

// export = is also supported

export default {
    name: "ping",

    modOnly: false,

    execute({client, channel}){
        client.say(channel, "Pong!")
    }
} as TmiCommand
```

## Multiple commands per file in TypeScript
```js
import { TmiCommand } from "tmi-handler";

// export = is also supported

export default [
    {
        name: "ping",

        modOnly: false,

        execute({client, channel}){
            client.say(channel, "Pong!")
        }
    },
    {
        name: "token",

        modOnly: true,

        execute({client, channel}){
            client.say(channel, "omg!")
        }
    }
] as TmiCommand[]
```