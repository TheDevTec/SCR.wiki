**For permissions, you need to instal some permission plugin. (For eg.: [PermissionsEx ](https://dev.bukkit.org/projects/permissionsex), [LuckPerms](https://luckperms.net/), ..)**

## Permissions list
### BanSystem
| Permission | Description |
| --- | --- |
| servercontrol.ban| Allows you to use ```/ban <player> <reason>``` |
| servercontrol.banIP| Allows you to use ```/banip <player\IP> <reason>``` |
| servercontrol.tempBan| Allows you to use ```/tempban <player> <time> <reason>``` |
| servercontrol.tempBanIP| Allows you to use ```/tempbanip <player> <time> <reason>``` |
| servercontrol.unban| Allows you to use ```/unban <player>``` |
| servercontrol.unBanIP| Allows you to use ```/unbaniú <IP\Player>``` |
| servercontrol.mute| Allows you to use ```/mute <player> <reason>``` |
| servercontrol.tempmute| Allows you to use ```/tempmute <player> <time> <reason>``` |
| servercontrol.unmute| Allows you to use ```/unmute <player>``` |
| servercontrol.jail| Allows you to use ```/jail <player>``` |
| servercontrol.setjail| Allows you to use ```/setjail <name>``` |
| servercontrol.tempjail| Allows you to use ```/tempjail <player> <time> <reason>``` |
| servercontrol.deljail| Allows you to use ```/deljail <name>``` |
| servercontrol.unjail| Allows you to use ```/unjail <player>``` |
| servercontrol.kick| Allows you to use ```/kick <player> <reason>``` |
| servercontrol.warn| Allows you to use ```/warn <player> <reason>``` |
| servercontrol.unwarn| Allows you to use ```/unwarn <player>``` |
| servercontrol.immune| Allows you to use ```/immune``` |

### Economy
| Permission | Description |
| --- | --- |
| servercontrol.balance| Allows you to use ```/balance``` |
| servercontrol.balance.other| Allows you to use ```/balance <player>``` |
| servercontrol.balancetop| Allows you to use ```/baltop``` |
| servercontrol.economy.give| Allows you to use ```/eco give <player> <amount_of_money>``` |
| servercontrol.economy.take| Allows you to use ```/eco take <player> <amount_of_money>``` |
| servercontrol.economy.reset| Allows you to use ```/eco reset <player> ``` |
| servercontrol.economy.set| Allows you to use ```/eco set<player> <amount_of_money>``` |
| servercontrol.pay| Allows you to use ```/pay <player> <amount_of_money>``` |
| servercontrol.multieconomy| Allows you all commands for MultiEconomy ```/multieco``` |

### Teleportation
| Permission | Description |
| --- | --- |
| servercontrol.tp| Allows you to use ```/tp <player>``` |
| servercontrol.tp.blocked| Allows you to Teleport on player to the player who has blocked teleportation |
| servercontrol.tp.location| Allows you to use ```/tp <Player\X Y Z>``` |
| servercontrol.tpa| Allows you to use ```/tpa <player>``` and ```/tpaccept , /tpdeny```|
| servercontrol.tpahere| Allows you to use ```/tpahere <player>``` and ```/tpaccept , /tpdeny``` |
| servercontrol.tpblock| Allows you to block teleportation ```/tpablock ``` |
| servercontrol.tpall| Allows you to use ```/tpall``` |
| servercontrol.tpaall| Allows you to use ```/tpaall``` |
| servercontrol.tphere| Allows you to use```/tphere <player>``` |
| servercontrol.tphere.blocked| Allows you to teleport the player who has blocked teleportation on your location |
| servercontrol.tpaccept| Allows you to use```/tpaccept``` **For older versions of plugin!** |
| servercontrol.tpdeny| Allows you to use```/tpdeny``` **For older versions of plugin!** |
| servercontrol.tpcancel| Allows you to use```/tpcancel``` **For older versions of plugin!** |

### Other Types Of Teleportation
| Permission | Description |
| --- | --- |
| servercontrol.home| Allows you to use ```/home``` and ```/homes``` |
| servercontrol.sethome| Allows you to use ```/sethome``` and ```/sethome <name>``` |
| servercontrol.delhome| Allows you to use ```/delhome``` and ```/delhom <name>``` |
| servercontrol.home.other| Allows you to use ```/homes <player>```|
| servercontrol.homeother| Allows you to use ```/homeother <player> <home>``` This command will teleport you to player's home|
| servercontrol.warp| Allows you to use ```/warp <name>``` and ```/warps```|
| servercontrol.setwarp| Allows you to use ```/setwarp <name>```. If you execute command ```/setwarp <name> yes``` you will create warp with special permission ServerControl.Warp.<warp_name> |
| servercontrol.delwarp| Allows you to use ```/delwarp <name>```|
| servercontrol.warp.<warp_name>| Allows you to teleport on warp with special permission|
| servercontrol.spawn|  Allows you to use ```/spawn```|
| servercontrol.setspawn|  Allows you to use ```/setspawn```|
| servercontrol.spawn.other|  Allows you to use ```/spawn <player>```|

### MultiWorlds

| Permission | Description |
| --- | --- |
| servercontrol.multiworld.create| Allows you to use ```/mw``` and create new world|
| servercontrol.multiworld.delete| Allows you to use ```/mw``` and delete a world|
| servercontrol.multiworld.setspawn| Allows you to use ```/mw``` and set world spawn to your location|
| servercontrol.multiworld.load| Allows you to use ```/mw``` and load world|
| servercontrol.multiworld.unload| Allows you to use ```/mw``` and unload world|
| servercontrol.multiworld.set| Allows you to use ```/mw``` and edit world settings|
| servercontrol.multiworld.tp| Allows you to use ```/mw``` and teleport to world|
| servercontrol.multiworld.list| Allows you to use ```/mw``` and see the list of worlds|


### Mix of permissions for administrators

| Permission | Description |
| --- | --- |
| servercontrol.gamemode| Allows you to use ```/gamemode```|
| servercontrol.gamemode.survival| Allows you to use ```/gamemode s```|
| servercontrol.gamemode.creative| Allows you to use ```/gamemode c```|
| servercontrol.gamemode.adventure| Allows you to use ```/gamemode a```|
| servercontrol.gamemode.spectator| Allows you to use ```/gamemode sp```|
| servercontrol.maintenance| Allows you to use ```/maintenance```|
| servercontrol.tps| Allows you to use ```/tps```|
| servercontrol.ram| Allows you to use ```/ram```|
| servercontrol.vanish| Allows you to use ```/vanish```|
| servercontrol.whois| Allows you to use ```/whois```|

### Heal/Feed/God/Kill

| Permission | Description |
| --- | --- |
| servercontrol.feed| Allows you to use ```/feed```|
| servercontrol.feed.other| Allows you to use ```/feed <player>```|
| servercontrol.god| Allows you to use ```/god```|
| servercontrol.god.other| Allows you to use ```/god <player>```|
| servercontrol.heal| Allows you to use ```/heal```|
| servercontrol.heal.other| Allows you to use ```/heal <player>```|
| servercontrol.kill| Allows you to use ```/kill <player>```|
| servercontrol.killall| Allows you to use ```/killall```|

_working on it_