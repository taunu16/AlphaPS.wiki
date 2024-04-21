# Format
/command_name [required argument] \<optional argument:default value\> (option1 | option2 | option3)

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

    Imports data from freesr-data.json (see [freesr tools](https://freesr-tools.pages.dev/))
    Put freesr-data.json in `%appdata%\hkrpg-gameserver\`