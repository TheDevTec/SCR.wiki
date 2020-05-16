First, you need to have plugins on the server: Some plugin for permissions, like ([PermissionsEx ](https://dev.bukkit.org/projects/permissionsex), [LuckPerms](https://luckperms.net/), [UltraPermissions](https://www.spigotmc.org/resources/ultra-permissions.42678/?__cf_chl_jschl_tk__=aeec27f4d50178252906b33a3bad69708f465f42-1589637012-0-AZJt0YPiLM5ey5hyyXnowfWfTWxvSxdmQa_03LhlJO7zlX0DW2p6KuOYswaKRA-0j_eYXVpSIEnam4DB_Kgm3rFqXgCJG-7mCj_U3-tAn2aRmjLmhwxafJd7MNIYUCe8STbAr79cJw4OtNX4MD0VDCvZCdFUfeg0ZclqAw6LqaHgZqT90dvSkCFuLnRgIYNWzFZEQZXFc-4Ri2Acg6rnIpXmLb_cSIh6Fc74LW22EDgV8aMVv07LLxq6CV1ANnvizfwBpzi_mJH786lMtGO2GJ1mPdrVP4iFnJJjCRT83wtmdsNWRbVPwNuxE27KIH15gg), etc..), [ServerControlReloaded and TheAPI](https://github.com/TheDevTec/ServerControlReloaded/wiki/How-to-instal-ServerControlReloaded) )

This tutorial will be done in the manner of the [LuckPerms](https://luckperms.net/) plugin ...

1. You need to **create a group** in your permissions plugin, ```/lp creategroup <groupname>```, _example: /lp creategroup owner_
2. Then in the SCR plugin, you **create a tab format** ```/tab create <groupname> ```, the group you are creating must match the group you created in your permissions plugin.
3. Now you can setup **prefix** or **suffix**
4. The **prefix** appears before the name in the tab and above the player: ```/tab prefix <groupname> <value>```. _For example: /tab prefix owner Owner_
5. The **suffix** appears behind the name in the tab and above the player: ```/tab suffix <groupname> <value>```. _For example: /tab prefix owner BestOwner_
6. Now you need to set the groups **priority** in the tab: ```/tab priorite <groupname> <value>```. Priority can be from A to Z and from a to z ('A' is the highest priority, 'z' is the lowest priority). _For example: /tab priorite owner A_

_All available commands: ```/tab```_