The Discord Bot API runs with [babel-node](https://babeljs.io/docs/usage/cli/#babel-node), so writing in ES6 is possible.

**Create a JavaScript file in the [_plugins](https://github.com/simonknittel/discord-bot-api/tree/master/_plugins) directory.**

**Add the following to the top of your plugin:**
```javascript
import config from '../config';
import {bot, api} from '../../_modules/bot';
```
You may have to edit the path when your plugin does have a nested file structure. The `config` variable will now contain the `config.json`. The `bot` variable will contain the initialized discord instance from [discord.io](https://github.com/izy521/discord.io). The `api` variable will contain all endpoints of the Discord Bot API.

**Register your plugin:**
```javascript
let plugin = api.registerPlugin('name-of-your-plugin', 'default-command-prefix');
```
You can let the user now configure your plugin in the `config.json`. The default command prefix will be used, when the user did not set a custom command prefix for your plugin in the `config.json`.

**Add commands with:**
```javascript
plugin.addCommand('keyword', (user, userID, channelID, message, rawEvent) => {
    // Your code
}, 'Description of your command');
```
The bot will now listen to the keyword and execute your code if it gets triggered. The description will be automatically added to the general `!commands` command. Your command will be prefixed with the `commandPrefix` defined in the `config.json`. The parameters are basically this ones https://github.com/izy521/discord.io/wiki/2.-Events#message except the `message` one. It will contain the message of the user WITHOUT the command keyword itself.

**Check for permissions (operators):**
```javascript
api.isOperator(userID, 'permission');
```
This function will check against the permissions and operators defined in the `config.json`.

**Enable the plugin by adding the following to the top of the [index.js](https://github.com/simonknittel/discord-bot-api/blob/master/index.js):**
```javascript
import './_plugins/name-of-your-plugin';
```

**For examples** look at the [music bot plugin](https://github.com/simonknittel/discord-bot-api/tree/master/_plugins/music-bot) which comes included in the download of the Discord Bot API.

Need help?
---
Join my Discord server: https://discord.gg/0jV29zKlvdJbDx3f