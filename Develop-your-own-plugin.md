The Discord Bot API runs with [babel-node](https://babeljs.io/docs/usage/cli/#babel-node), so writing in ES6 is possible.

**Create a JavaScript file in the [_plugins](https://github.com/simonknittel/discord-bot-api/tree/master/_plugins) directory.**

**Fill it with (read the comments):**
```javascript
// Import the Discord Bot API
// You may have to edit the path if your plugin does have a nested file structure
import configModule from '../_modules/config'; // Access the config.json by 'configModule.get()'
import bot from '../_modules/bot'; // This will contain the initialized discord instance from discord.io (https://github.com/izy521/discord.io)
import api from '../_modules/api'; // This will contain all endpoints of the Discord Bot API like 'api.isOperator()'

function yourCommand(user, userID, channelID, message, rawEvent) {
    if (!api.isOperator(userID, 'your-plugin:yourCommand')) { // Ask the bot if the user has the permission 'your-plugin:yourCommand'
        return false;
    }
    
    bot.sendMessage({
        to: channelID,
        message: 'global command prefix:' + configModule.get().globalCommandPrefix, // Access the config.json by 'configModule.get()'
    });
}

let plugin = {
    name: 'your-plugin', // The bot will look for this name in the config.json
    defaultCommandPrefix: 'prefix', // Give your plugin a custom command prefix which will be lead by the global command prefix
    commands: { // Define your commands here
        your: { // This key defines the keyword this command listens to
            fn: yourCommand, // Bind the function of your command here
            description: 'Returns the global command prefix', // The description will be displayed by the general '!commands' command
        },
    },
};

export default plugin;
```

**Enable the plugin by adding the following to the top of the [plugins.js](https://github.com/simonknittel/discord-bot-api/blob/master/_modules/plugins.js):**
```javascript
import yourPlugin from '../_plugins/your-plugin';
plugins.yourPlugin = yourPlugin;
```

Examples
---

Visit the [music bot plugin](https://github.com/simonknittel/discord-bot-api/tree/master/_plugins/music-bot) which comes included in the download of the Discord Bot API.

Need help?
---
Join my Discord server: https://discord.gg/0jV29zKlvdJbDx3f