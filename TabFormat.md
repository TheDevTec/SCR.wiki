**First, you need to have plugins on the server: Some plugin for permissions, like ([PermissionsEx](https://dev.bukkit.org/projects/permissionsex) , [LuckPerms](https://luckperms.net/), [UltraPermissions](https://www.spigotmc.org/resources/ultra-permissions.42678/), etc..),** 
**[ServerControlReloaded](https://www.spigotmc.org/resources/71147/) and [TheAPI](https://www.spigotmc.org/resources/✅-theapi-✅-1-7-10-latest.72679/).**

## This tutorial will be done in the manner of the LuckPerms plugin ...
### setup via /tab - not work, because tab command isn't finished 
1. You need to create a group in your permissions plugin, ``/lp creategroup <groupname>``, example: ``/lp creategroup owner``
2. Then in the SCR plugin, you create a tab format ``/tab create <groupname>`` , the group you are creating must match the group you created in your permissions plugin.
3. Now you can setup prefix or suffix
4. The prefix appears before the name in the tab and above the player: ``/tab prefix <groupname> <value>``. For example: ``/tab prefix owner Owner``
5. The suffix appears behind the name in the tab and above the player: ``/tab suffix <groupname> <value>``. For example: ``/tab prefix owner BestOwner``
6. Now you need to set the groups priority in the tab: ``/tab priorite <groupname> <value>``. Priority can be from A to Z and from a to z ('A' is the highest priority, 'z' is the lowest priority). For example: ``/tab priorite owner A``
### All available commands: /tab
## Setup via ``Tablist.yml``
```
Groups:
  default: # Group name 
    NameTag:
      Prefix: "&7&lDefault"
      Suffix: ""
    TabList:
      Prefix: "&7&lDefault"
      Suffix: "%afk%"
      Format: "%tab_prefix%%customname%%tab_suffix%"
  vip:
    NameTag:
      Prefix: "&6&lVIP"
      Suffix: ""
    TabList:
      Prefix: "&6&lVIP"
      Suffix: "%afk%"
      Format: "%tab_prefix%%customname%%tab_suffix%"
```