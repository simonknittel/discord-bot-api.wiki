```json
{
    "credentials": {
        "name": "",
        "email": "",
        "password": ""
    },
    "ownerID": "",
    "mentionRequired": false,
    "globalCommandPrefix": "!",
    "serverID": "",
    "operators": [
        {
            "id": "",
            "permissions": [
                "music-bot:enter"
            ]
        }
    ],
    "plugins": {
        "music-bot": {
            "commandPrefix": "custom-command-prefix"
        }
    },
    "commandCooldown": 1000
}
```

**credentials.name:** You can give your bot here a new name and it will change when he joins your server (optional).  
**credentials.email:** The email address of your bot. It is recommend to create a seperate account for your bot.  
**credentials.password:** The password of your bot.  

**ownerID:** The ID of your main account. This will give you the permission for some commands only the owner should be able to use.  
**mentionRequired:** If set to true, you have to mention the bot directly  
**commandPrefix:** Set here the prefix for all your commands (optional). It defaults to `!`  
**serverID:** The ID of the server the bot should join.  

**operators:** You can give other users specific permissions by adding them here (optional).
**operators.id:** The user ID of the operator.  
**operators.permissions:** The permissions of the operator.  

**plugins:** Here can you configure you installed plugins.  
**plugins.commandPrefix:** Here you can customize the command prefix of this plugin.  

**commandCooldown:** You can set a time in milliseconds which the user has to wait until a new command from him will be executed.

Need help?
---
Join my Discord server: https://discord.gg/0jV29zKlvdJbDx3f