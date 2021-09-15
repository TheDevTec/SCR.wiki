**TabList supports:**
1. **Colors** `("&<color>", "#HexColor", Rainbow color > "&u", Gradient -> "!#HexColor1TexT!#HexColor2")`
* 1.1  `"#HexColor"` and `Gradient -> "!#HexColor1TexT!#HexColor2"` only for 1.16+
2. **Placeholders from [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)**

## How can I disable TabList?
* _TabList can be fully disabled in file “TabList.yml” by set “Enabled” to “false”._
```yml
Options:
  # Enable tablist
  Enabled: true
```

## Per World TabList

**Per World TabList see players in specified world, ignoring global TabList.**
```yml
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
## Per Player TabList

**Per Player TabList see specified player, ignoring Per World and global TabList.**
```yml
PerPlayerTabList:
  Straikerina:
    Header:
    - '&4Welcome back %playername% !'
    - '&7--------------------------------'
    Footer:
    - '&7--------------------------------'
    - '&6Money: &a%money%$   &6Rank: &a%group%'
```
## Global TabList

**This TabList see all players.**
```yml
Header:
- '&bWelcome back &a%playername%&b!'
- '&bTPS: &a%tps%   &bFree Ram: &a%ram_free_percentage%'
- '&bMoney: &9%money%$   &bPing: &9%ping%'
- '&7--------------------------------'
Footer:
- '&7--------------------------------'
- '&bTime: &a%time%   &bOnline: &a%online% &0/ &a%max_players%'
```
## FAQ (frequently asked questions)
### Tablist "Header", "Footer" and "NameTag"
1. How can i disable modifing of header in TabList

* You can disable modifing of header in TabList in file “TabList.yml” by set “Header” to “false”

2. How can i disable modifing of footer in TabList

* You can disable modifing of footer in TabList in file “TabList.yml” by set “Footer” to “false”

3. How can I disable modifing of Nametag

* You can disable this feature in file “TabList.yml” by set “NameTags” to “false”
```yml
  Modify:
    # Modify header in tablist
    Header: true 
    # Modify footer in tablist
    Footer: true 
    # Modify text above player
    NameTags: true
    
    # Modify name of player in tablist
    TabListName: true
```
### Tablist update time
1. How can i change TabList update time?

* TabList update (reflesh) time can be edited in file “TabList.yml”, section “RerfeshTick”.

2. How can i change Nametag update time?

* Nametag update (reflesh) time can be edited in file “TabList.yml”, section “NameTag”.
```yml
  RefleshTick:
    # Time to update tablist header, footer & playername
    # 20 ticks = 1s
    Tablist: '20'

    # Time to update text above player
    # 20 ticks = 1s
    NameTag: '20'
```yml
### Tablist sorting
1. How can I disable sorting of TabList

* You can disable this feature in file “TabList.yml” by set “Sorting” to “false”
```yml
  Sorting: true
  Sorting-Groups:
  - "owner"
  - "admin"
  - "helper"
  - "builder"
  - "vip"
  - "default"
```