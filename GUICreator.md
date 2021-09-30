## How create gui file
1. *go to /plugins/ServerControlReloaded/Guis*
2. *create and edit yml file*
## GUICreator supports
1. **Colors** `("&<color>", "#HexColor", (Rainbow color) "&u", (Gradient) "!#HexColor1TexT!#HexColor2")`
* 1.1 `"#HexColor"` and `Gradient -> "!#HexColor1TexT!#HexColor2"` only for 1.16+
2. ***Placeholders from [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)***
## Action, Click, condition types
### Click
* <any/left/right/shift_left/shift_right/middle> - click types
* 1.1 example: "any close"
### Action
* con:[con-name] [action-name] -> if condition (con-name) is true = activating action (action-name)
* permission [perm] [action] -> if player has (perm) is true = activating action (action-name)
* updateItem [position in gui]
* open [gui]
* close
* cmd [cmd]
* msg [msg]
* connect [bungee-server-name]
### condition
* `<`
* `>`
* `!=` 
* `=`
* `==`  
* `!==` 
* `XXX` (And)
* `<=` 
* `>=`
## Structure
* ***[(v1) Old structure of GUI](https://github.com/TheDevTec/ServerControlReloaded/wiki/GUICreator/5a1b8a022a83ad3fd0e9c613b636d71847dadfcb)***
* ***[(v2) Old structure of GUI](https://github.com/TheDevTec/ServerControlReloaded/wiki/GUICreator/a1f4681a652e5d7d4b7ce980b2697c8593db583f)***

```yml
title: "<text>"

dynamic: (true/false)

command:
- "<cmd>"

permission: "<perm>"

layout:
- "<item char>"

items:
  "<char>":
    display:
      name: <display name of item> 
      material: "<item_id>"
#      customModel: <model of item - 0 for none>
#      head: (hdb:id, https:/URL.png, playerName, VALUES...)
      amount: <number> or "<number>"
#      durability: <number> or "<number>"
#      enchants:
#      - "<enchant>"
#      itemflags:
#      - "<item flag>" # "HIDE_ENCHANTS" and etc
#      lore:
#      - "<some text>"

      # if material is WRITTEN_BOOK
#      book:
#        author: <text>
        # ORIGINAL, TATTERED, COPY_OF_COPY, COPY_OF_ORIGINAL
#        generation: ORIGINAL
#        lines:
#        - "<some text>"

      # if material is POTION
#      potionEffects:
#      - "<effect>"
   actions: 
     default: # default action list
     - "<click type> <action>"
     <custom action list>:
     - "<click type> <action>"
    action-conditions:
      reqMon:
        # value: PLACEHOLDER
        value: "%PLACEHOLDER%"
        positive:
        # list of values that determine whether the condition is "true"
        - "<condition type><value>" # <value> = placeholder, text, char and number 
```
## Example
```yml
title: "&eAre you sure to buy this item?"

dynamic: true

layout:
- " yyy nnn "
- " yyy nnn "
- " yyy nnn "

items:
  "y":
    display:
      name: '&aCONFIRM'
      amount: "%theapi_user:shop.amount%"
      material: "%theapi_user:shop.item%"
      lore:
      - "&7"
      - "&8&l| &6C&fost: &e%theapi_user:shop.cost%"
      - "&7"
    # middle, left, right, shift_right, shift_left
    actions:
      default:
      # just do one more money check for security..
      - "any con:reqMon noMoney"
      - "any cmd eco take %player% 200"
      - "any cmd give %player% %theapi_user:shop.item% %theapi_user:shop.amount%"
      - "any close"
      noMoney:
      - "any msg You don't have enough money"
      - "any close"
    action-conditions:
      reqMon:
        # value: PLACEHOLDER
        value: "%money%"
        positive:
        # list of values that determine whether the condition is "true"
        - ">=%theapi_user:shop.cost%"
  "n":
    display:
      name: '&cCANCEL'
      amount: "%theapi_user:shop.amount%"
      material: "%theapi_user:shop.item%"
      lore:
      - "&7"
      - "&8&l| &7Return to shop"
      - "&7"
    # middle, left, right, shift_right, shift_left
    actions:
      default:
      - "any cmd theapi user %player% remove shop"
      - "any open shop"
```
### example with display conditions
```yml
items:
  "x":
    conditions:
      hasMoney:
        # value: PLACEHOLDER
        value: "%money%"
        positive:
        # list of values that determine whether the condition is "true"
        - ">=200"
        display:
          name: '&4Perm named "my.own.perm"'
          amount: 1
          material: PLAYER_HEAD
          # hdb:id, https:/URL.png, playerName, VALUES...
          head: "StraikerinaCZ"
          skullType: PLAYER
          lore:
          - "&7"
          - "&8&l| &eClick to buy perm"
          - "&7"
          
        # middle, left, right, shift_right, shift_left
        actions:
          default:
          # just do one more money check for security..
          - "any con:reqMon noMoney"
          - "any cmd eco take %player% 200"
          - "any cmd lp user %player% permission settemp my.own.perm true 7d"
          - "any close"
          noMoney:
          - "any msg You don't have enough money"
          - "any close"
        action-conditions:
          reqMon:
            # value: PLACEHOLDER
            value: "%money%"
            positive:
            # list of values that determine whether the condition is "true"
            - ">=200"
      noMoney:
        # value: PLACEHOLDER
        value: "%money%"
        positive:
        # list of values that determine whether the condition is "true"
        - "<200"
        display:
          name: '&4Perm named "my.own.perm"'
          amount: 1
          material: PLAYER_HEAD
          # hdb:id, https:/URL.png, playerName, VALUES...
          head: "StraikerinaCZ"
          skullType: PLAYER
          lore:
          - "&7"
          - "&8&l| &cYou don't have enough money"
          - "&7"
```