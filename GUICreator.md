## GUICreator supports:
1. **Colors** `("&<color>", "#HexColor", Rainbow color > "&u", Gradient -> "!#HexColor1TexT!#HexColor2")`
* 1.1 `"#HexColor"` and `Gradient -> "!#HexColor1TexT!#HexColor2"` only for 1.16+
2. ***Placeholders from [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)***
* 2.1 only for ``item name``, ``lore``, ``headUrl`` and ``material``
### You can create a GUI in GUIcreator.yml
## Structure of GUI
```
Commands:
  <name>:
    gui: <open_gui>
    aliases: [list of aliases for command]
    permission: <permission for command - blank for no permission>

GUI:
  <gui_name>:
    title: <title of GUI>
    size: <size of GUI - 9,18,27,36,45,54>
    update: <amount of ticks> # for update placeholders (and raindow color)
    perplayer: <true\false> # shows per player stats
    items:
      <slot/s>:
        name: <display name of item>
        type: <material type of item>
        data: <material data of item>
        customModel: <model of item - 0 for none>
        headURL: <url of head> * type must be SKULL_ITEM or PLAYER_HEAD on 1.13+
        takeMoney: <true/false>
        cost: <cost of item - vault economy> * require "takeMoney" field
        lore: [lore of item]
        permission: "my.very.cool.perm"
        # <any/left/right/sleft/sright/middle> <cmd/msg/close/open> [cmd - player/console]<value>
        action: [list of actions on click on item]
        noPermission: [list of actions on click on item]
        noMoney: [list of actions on click on item if you doesn't have enought money]
```
## Example GUI
```
Commands:
  vip:
    gui: "vipGui"
    aliases:
    - "vips"
    permission: ""
GUI:
  vipGui:
    title: "&5&lVIP Menu"
    size: 54
    cost: 0.0
    items:
      0,1,2,3,4,5,6,7,8,53,52,51,50,48,47,46,45:
         name: "&7"
         type: "black_stained_glass_pane"
      49:
        name: "&cClose"
        type: "red_stained_glass_pane"
        action:
         - "any close"
```