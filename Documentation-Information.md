# Documentation

##### Class Constructor Options

|    Options    |      Value     |  Required    |
| ------------- | ------------- |------------- |
|    username   |   String       |    true     |
|   password    |   String        |   true     |
|  channels     | Array of Strings | true
|     prefix    |   String         |  false, Defaults to !          |
|     debug     |   Boolean       |   false, Defaults to false      |
| globalCooldown | Number | false, Defaults to null
| contentCreator|   Boolean        |  false, Defaults to false      |
|   reconnect   |   Boolean        |  false, Defaults to false      |
| selfDetection |   Boolean       | false, Defaults to true       |

##### Class Constructor Functions
|    Name       |      Return      |     description    | 
| ------------- | ------------- | ------------- |
|  loadCommands |      `Promise<this>`     |  Loads Commands (Path starts in node directory)    |
|  loadEvents   |      `Promise<this>`     |  Loads Events (Path starts in node directory)      |
| loadCommandsSync | `this` | Same as `loadCommands()` but synchronous |
| loadEventsSync | `this` | Same as `loadEvents()` but synchronous |