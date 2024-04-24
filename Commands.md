# Format
/command_name [required argument] [...repeated argument] \<optional argument:default value\> (option1 | option2 | option3)

# Where to input
Message user named "AlphaServer" (in friends) <br/>
**It is important to not make mistakes (like inputting non number values or not providing all required arguments) or server might crash**

# List of commands

## /give
    **/give [item id] \<count:1\>**

    Gives item

## /take
    **/take [item id] \<count:1\>**

    Takes item

## /givel
    **/givel [lightcone id] \<level:1\> \<rank:1\> \<promotion:0\>**

    Gives lightcone

## /givea
    **/givea [avatar id] \<rank:6\> \<eidolon:0\> \<level:80\>**

    Gives avatar

## /giver
    **/giver [relic id] \<level:15\> \<main affix id:1\>**

    Gives relic (for more advanced see /relicbuilder)

## /skilltree
    **/skilltree [avatar id] ([short tree id] [value] | none | max)**

    Sets avatar skill tree values

## /relicbuilder
    **/relicbuilder**

    Starts relic builder

## /importtools
    **/importtools**

    Imports data from freesr-data.json (see [freesr tools](https://freesr-tools.pages.dev/))<br/>
    Put freesr-data.json in `%appdata%\hkrpg-gameserver\`

## /giveall
    **/giveall \<count:1\>**

    Gives almost all items

## /lineup
    **/lineup [...character id]**

    Edits lineup (can put above 4 characters and multiple of the same character)

## /scene
    **/scene [entry id] <teleport id>**

    Teleports to specific scene

## /tpx
    **/tpx [value]**

    Sets player's x axis

## /tpy
    **/tpx [value]**

    Sets player's y axis

## /tpz
    **/tpz [value]**

    Sets player's z axis

## /pos
    **/pos**

    Gets current player's position and entry id

## /resetestate
    **/resetestate**

    Resets all entity states. Scene reload is required