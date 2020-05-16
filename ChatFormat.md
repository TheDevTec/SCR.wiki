As every Minecraft server must have a nicely set up chat, only on the chat will the player find out how the server is set up. Therefore, today I will show you how to set up a perfect chat with the help of ServerControlRealoaded!

First, you need to have plugins on the server: Some plugin for permissions, like ([PermissionsEx ](https://dev.bukkit.org/projects/permissionsex), [LuckPerms](https://luckperms.net/), [UltraPermissions](https://www.spigotmc.org/resources/ultra-permissions.42678/?__cf_chl_jschl_tk__=aeec27f4d50178252906b33a3bad69708f465f42-1589637012-0-AZJt0YPiLM5ey5hyyXnowfWfTWxvSxdmQa_03LhlJO7zlX0DW2p6KuOYswaKRA-0j_eYXVpSIEnam4DB_Kgm3rFqXgCJG-7mCj_U3-tAn2aRmjLmhwxafJd7MNIYUCe8STbAr79cJw4OtNX4MD0VDCvZCdFUfeg0ZclqAw6LqaHgZqT90dvSkCFuLnRgIYNWzFZEQZXFc-4Ri2Acg6rnIpXmLb_cSIh6Fc74LW22EDgV8aMVv07LLxq6CV1ANnvizfwBpzi_mJH786lMtGO2GJ1mPdrVP4iFnJJjCRT83wtmdsNWRbVPwNuxE27KIH15gg), etc..), [ServerControlReloaded and TheAPI](https://github.com/TheDevTec/ServerControlReloaded/wiki/How-to-instal-ServerControlReloaded).

This tutorial will be done in the manner of the [LuckPerms](https://luckperms.net/) plugin ...

1. You need to **create a group** in your permissions plugin, ```/lp creategroup <groupname>```, _example: /lp creategroup owner_
2. Then in the SCR plugin, you **create a chat format** ```/chatformat create <groupname> ```, the group you creating in chat format must match the group you created in your permissions plugin
3. As you create a chat format for your group, you can choose what to do next, either **NAME** or **CHAT**
4. We‘ll show you how to set up **NAME** chat format, ```/chatformat set <groupname> name <prefix>``` , _for example: /chatformat set owner name [Owner] %player%_
5. Then all you have to do is create a chat format on **CHAT**, you can create it like this: ```/chatformat set <groupname> chat <format>```, _for example: /chatformat set owner %player% >> %message%_
6. Your chat is set up, so you just want to set it up for each group on your server. Good luck!

_All available commands: ```/chatformat```_