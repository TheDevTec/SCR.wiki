As every Minecraft server must have a nicely set up chat, only on the chat will the player find out how the server is set up. Therefore, today I will show you how to set up a perfect chat with the help of ServerControlRealoaded!

First, you need to have plugins on the server: Some plugin for permissions, like (LuckPerms, PermissionsEx, UltraPermissions, etc..), ServerControlReloaded and TheAPI.

This tutorial will be done in the manner of the LuckPerms plugin ...

1. You need to **create a group** in your permissions plugin, ```/lp creategroup <groupname>```, _example: /lp creategroup owner_
2. Then in the SCR plugin, you **create a chat format** ```/chatformat create <groupname> ```, the group you creating in chat format must match the group you created in your permissions plugin
3. As you create a chat format for your group, you can choose what to do next, either NAME or CHAT
4. We‘ll show you how to set up **NAME **chat format, ```/chatformat set <groupname> name <prefix>``` , _for example: /chatformat set owner name [Owner] %player%_
5. Then all you have to do is create a chat format on **CHAT**, you can create it like this: ```/chatformat set <groupname> chat <format>```, _for example: /chatformat set owner %player% >> %message%_
6. Your chat is set up, so you just want to set it up for each group on your server. Good luck!