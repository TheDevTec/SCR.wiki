## ***You can create a GUI in GUIcreator.yml***
## GUICreator supports
1. **Colors** `("&<color>", "#HexColor", Rainbow color > "&u", Gradient -> "!#HexColor1TexT!#HexColor2")`
* 1.1 `"#HexColor"` and `Gradient -> "!#HexColor1TexT!#HexColor2"` only for 1.16+
2. ***Placeholders from [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)***
* 2.1 only for ``item name``, ``lore``, ``headUrl`` and ``material``
## Command structutre
```yml
Commands:
  <name>:
    gui: <open_gui>
    aliases: [list of aliases for command]
    permission: <permission for command - blank for no permission>
```
# Simple GUI
## Structure
* ***[Old structure of GUI](https://github.com/TheDevTec/ServerControlReloaded/wiki/GUICreator/5a1b8a022a83ad3fd0e9c613b636d71847dadfcb)***
```yml
GUI:
  <gui_name>:
    title: <title of GUI>
    size: <size of GUI - 9,18,27,36,45,54>
    layout:
    - "<item_ids>" # size 9
    update: <amount of ticks> # for update placeholders (and raindow color)
    perplayer: <true\false> # shows per player stats
    items:
      <item_id>:
        name: <display name of item> 
        type: <material type of item> # with item data (example "STONE:2")
        customModel: <model of item - 0 for none>
        headURL: <url of head> * type must be SKULL_ITEM or PLAYER_HEAD on 1.13+
        takeMoney: <true/false>
        cost: <cost of item - vault economy> * require "takeMoney" field
        lore: [lore of item]
        permission: "my.very.cool.perm"
        # <any/left/right/shift_left/shift_right/middle> <cmd/msg/close/open> [cmd - player/console]<value>
        # <any/left/right/shift_left/shift_right/middle> <wait> [long time]
        action: [list of actions on click on item]
        noPermission: [list of actions on click on item]
        noMoney: [list of actions on click on item if you doesn't have enought money]
```
* <item_ids> - alphanumeric 
## Example
```yml
GUI:
  test:
    title: "&eSome title here"
    size: 54
    layout:
    - "XXXXXXXXX"
    - "X       X"
    - "X I   D X"
    - "X       X"
    - "X       X"
    - "XXXXOXXXX"
    items:
      X:
        name: "&c"
        type: "BLACK_STAINED_GLASS_PANE"
      
      I:
        name: "&6Aha? What do you think?"
        type: "YELLOW_STAINED_GLASS_PANE"
        permission: "my.gui.item.perm"
        noPermission:
        - "any msg &cYou don't have perms, noob."
        action:
        - "any msg &aStraiker is king"
        - "any wait 20"
        - "any msg &6Bye"
      
      D:
        name: "&eTry me"
        type: "RED_STAINED_GLASS_PANE"
        permission: "my.gui.item.perm2"
        noPermission:
        - "any msg &cYou don't have perms, noob."
        action:
        - "any msg &aPerms perms perms!!"
      
      O:
        name: "&cClose"
        type: "RED_STAINED_GLASS_PANE"
        action: "any close"
```
# Animated GUI
## Structure
```yml
GUI:
  <gui_name>:
    size: <size of GUI - 9,18,27,36,45,54>
    animations:
      0: #0
        title: "<text>"
        layout:
        - "<item_ids>"
      <numbers>:
        title: "<text>"
        layout:
        - "<item_ids>"
    update: <amount of ticks> # for update placeholders (and raindow color)
    perplayer: <true\false> # shows per player stats
    animation: <amount of ticks> # to switch to next animation 
    items:
      <item_id>:
        name: <display name of item>
        type: <material type of item> # with item data (example "STONE:2")
        customModel: <model of item - 0 for none>
        headURL: <url of head> * type must be SKULL_ITEM or PLAYER_HEAD on 1.13+
        takeMoney: <true/false>
        cost: <cost of item - vault economy> * require "takeMoney" field
        lore: [lore of item]
        permission: "my.very.cool.perm"
        # <any/left/right/shift_left/shift_right/middle> <cmd/msg/close/open> [cmd - player/console]<value>
        # <any/left/right/shift_left/shift_right/middle> <wait> [long time]
        action: [list of actions on click on item]
        noPermission: [list of actions on click on item]
        noMoney: [list of actions on click on item if you doesn't have enought money]
```
## Example
```yml
GUI:
  animated:
    size: 54
    animations:
      0:
        title: "&cOMG"
        layout:
        - "XXXXXXXXX"
        - "X       X"
        - "X     D X"
        - "X       X"
        - "X       X"
        - "XXXXOXXXX"
      1:
        title: "&4CHANGING TITLE"
        layout:
        - "XXXXXXXXX"
        - "X       X"
        - "X I     X"
        - "X       X"
        - "X       X"
        - "XXXXOXXXX"
      2:
        title: "&6&lHOW???"
        layout:
        - "XXXXXXXXX"
        - "X       X"
        - "X I   I X"
        - "X   D   X"
        - "X       X"
        - "XXXXOXXXX"
    animation: 20
    items:
      X:
        name: "&c"
        type: "BLACK_STAINED_GLASS_PANE"
      
      I:
        name: "&6Aha? What do you think?"
        type: "YELLOW_STAINED_GLASS_PANE"
        permission: "my.gui.item.perm"
        noPermission:
        - "any msg &cYou don't have perms, noob."
        action:
        - "any msg &aStraiker is king"
        - "any wait 20"
        - "any msg &6Bye"
      
      D:
        name: "&eTry me"
        type: "RED_STAINED_GLASS_PANE"
        permission: "my.gui.item.perm2"
        noPermission:
        - "any msg &cYou don't have perms, noob."
        action:
        - "any msg &aPerms perms perms!!"
      
      O:
        name: "&cClose"
        type: "RED_STAINED_GLASS_PANE"
        action: "any close"
```
# Gui with conditions
## Structure
```yml
GUI:
  <gui_name>:
    size: <size of GUI - 9,18,27,36,45,54>
    animations:
      0: #0
        title: "<text>"
        layout:
        - "<item_ids>"
      <numbers>:
        title: "<text>"
        layout:
        - "<item_ids>"
    update: <amount of ticks> # for update placeholders (and raindow color)
    perplayer: <true\false> # shows per player stats
    animation: <amount of ticks> # to switch to next animation 
    items:
      <item_id>:
        condition: <placeholder>
        conditions:
          "< > != = === == !== XXX <= >= <value>" # "> 1 XXX < 10" 
            name: <display name of item>
            type: <material type of item> # with item data (example "STONE:2")
            customModel: <model of item - 0 for none>
            headURL: <url of head> * type must be SKULL_ITEM or PLAYER_HEAD on 1.13+
            takeMoney: <true/false>
            cost: <cost of item - vault economy> * require "takeMoney" field
            lore: [lore of item]
            permission: "my.very.cool.perm"
            # <any/left/right/shift_left/shift_right/middle> <cmd/msg/close/open> [cmd - player/console]<value>
            # <any/left/right/shift_left/shift_right/middle> <wait> [long time]
            action: [list of actions on click on item]
            noPermission: [list of actions on click on item]
            noMoney: [list of actions on click on item if you doesn't have enought money]
```
## Example
```yml
GUI:
  test:
    title: "&eSome title here"
    size: 54
    perplayer: true
    layout:
    - "XXXXXXXXX"
    - "X       X"
    - "X I   D X"
    - "X       X"
    - "X       X"
    - "XXXXOXXXX"
    items:
      D:
        condition: %votes%
        conditions:
          "> 200":
            name: "&aYou are great voter!"
            type: "GREEN_STAINED_GLASS_PANE"
            action:
            - "any msg &2Big thank to big voter!"
          "< 200":
            name: "&eAre you voter?"
            lore: ["&cNo, you're not"]
            type: "RED_STAINED_GLASS_PANE"
            action:
            - "any msg &cBooo, vote for server! &4/Vote"
```
# Other
```yml
Commands:
 ...# Command structure

GUI:
 ...# GUI structure

# Cooldown message example
Cooldowns: "&b▪&8| &bGUI &8› &7Please wait &e%time%s &7before using this command" (
```