**TabList**
TabList supports colors (&<color>) and placeholders from PlaceholderAPI

> *How can I disable TabList*

TabList can be fully disabled in file "TabList.yml" by set "Tab-Enabled" to "false".

> *Per World TabList*

Per World TabList see players in specified world, ignoring global TabList.

```java
PerWorldTabList:
  world:
    Header:
    - '&2TabList in world %world%'
    - '&6Health: &a%hp%$   &6Food: &a%food%'
    - '&7--------------------------------'
    Footer:
    - '&7--------------------------------'
    - '&6Online: &a%online%$   &6Rank: &a%group%'
```

> *Per Player TabList*

Per Player TabList see specified player, ignoring Per World and global TabList.

```java
PerPlayerTabList:
  Straikerina:
    Header:
    - '&4Welcome back %playername% !'
    - '&7--------------------------------'
    Footer:
    - '&7--------------------------------'
    - '&6Money: &a%money%$   &6Rank: &a%group%'
```

> *Global TabList*

This TabList see all players.

````java
Header:
- '&bWelcome back &a%playername%&b!'
- '&bTPS: &a%tps%   &bFree Ram: &a%ram_free_percentage%'
- '&bMoney: &9%money%$   &bPing: &9%ping%'
- '&7--------------------------------'
Footer:
- '&7--------------------------------'
- '&bTime: &a%time%   &bOnline: &a%online% &0/ &a%max_players%'
```

> *How can i remove colors from ping (Like ping 1500+ is red., ping 20 is green..)*

You can disable this feature in file "TabList.yml" by set "Colored-Ping" to "false"

> *How can i disable modifing of header in TabList*

You can disable modifing of header in TabList in file "TabList.yml" by set "Header-Enabled" to "false"

> *How can i disable modifing of footer in TabList*

You can disable modifing of footer in TabList in file "TabList.yml" by set "Footer-Enabled" to "false"

> *How can i change TabList update time*

TabList update (reflesh) time can be edited in file "TabList.yml", section "RefleshTick".

> *How can i change Nametag update time*

Nametag update (reflesh) time can be edited in file "TabList.yml", section "NameTag-RefleshTick".

> *How can I disable sorting of TabList*

You can disable this feature in file "TabList.yml" by set "SortTabList" to "false"

> *How can I disable modifing of Nametag*

You can disable this feature in file "TabList.yml" by set "ModifyNameTags" to "false"