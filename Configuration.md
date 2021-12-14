# File configuration

This page will give a detailed explanation on how to use the configuration file. The file is is located in plugins > EcoRanks > config.yml



## Initial state

Upon first running your server with the plugin installed, it will automatically create a config.yml file with some pre-made ranks. These will not be immediately fully functional, because the ranks in the config file will not exist on your server, but if you create the ranks and then give yourself the amount of money needed to trigger them then the plugin will give you the ranks, and trigger the functionality implemented in the config.



## Default Values

Default values can be set, where if a value is not specified within a rank then it will default to one of these values. The currently available default values are displayed below.

* **rankup_message** is the message put in the chat when the player achieves a new rank.
* **global_broadcast** can be true or false, if set true then every player on the server will see the message, if false then only the player who has ranked up will see it.
* **action_bar** applies only when **global_broadcast** is set to false, if **action_bar** is set true then the message appears on the players action bar.

[[https://github.com/PineyPiney/Images/blob/main/EcoRanks/Screenshot%202021-12-12%20155717.png]]




## Ranks

All ranks are placed within the `ranks:` section of the config file. Each rank has 7 properties:
* value
* name
* server_commands
* player_commands
* rankup_message
* global_broadcast
* action_bar

The most important of these is `value`. Without a declaration of value, it will default to 4e38, which is probably useless for you. A simple rank can be made with just this value, defaulting to default values for all it's functionality. The example rank below will give any player the rank **a_rank** upon gaining 150 or more in currency.

[[https://github.com/PineyPiney/Images/blob/main/EcoRanks/Screenshot%202021-12-12%20163628.png]]


The `name` variable isn't neccasarily needed, as if a name isn't explicitly stated within the rank then the name will default to the name the rank is referred to by within the file. For example, the plugin with the below config file will attempt to give the player a rank called my_rank. The name My Rank has no effect on the program, but is simply used to help the user navigate the file if they prefer organising the ranks by different names

[[https://github.com/PineyPiney/Images/blob/main/EcoRanks/Screenshot%202021-12-12%20164608.png]]


The variables `server_commands` and `player_commands` are executed from the server and player perspective respectively, and do not require a '/' before them. They are both considered lists, so each command must be on a new line and preceded by a '-'. In the image shown below, the server will give the player a diamond and an iron sword, and the player will say Hello! in the server chat

[[https://github.com/PineyPiney/Images/blob/main/EcoRanks/Screenshot%202021-12-12%20165428.png]]


The last three variables are identical to the Default Values, and they will override the default values for only this rank



## Removing Ranks

If you would like to remove a player's rank when their balance falls below the required value then this can be setup in an identical way to adding the rank. First of all, in the config file the parameter `removable` should be set to true. This can be set as a default value outside of ranks, and it can also be set individually for each rank. All of the rank's parameters except `name` and `value` have counterparts for when the rank is lost, named the same as their counterparts but with an underscore `_` at the end. For example, if you want the player to receive the message 'You lost your rank' when they lose a rank, the value `rankup_message_` should be set to 'You lost your rank'. `rankup_message_`, `global_broadcast_` and `action_bar_` can all have default values set as well.


## Place Holders

There are many special phrases that can be used to inject variables into messages and commands in the config files, such as players names, the rank they just reached, etc.

All these phrases follow the same format: **${&lt;variable&gt;}**

For example, if your rankup_message was `${player_display} just reached rank ${rank_display}!` then the message would display the player's and rank's display name, with formatting (Colouring, Bold, Italic etc.)

As a general rule, in commands ${player} and ${rank} will be used, whereas in phrases you want to be shown to players ${player_display} and ${rank_display} will be used.

This is a comprehensive list of all Place Holders:

* ${player} - The Player's name, unformatted
* ${player_display} - The Player's name, formatted
* ${rank} - The Rank's name, unformatted
* ${rank_display} - The Rank's name, formatted. If this rank has not been defined within LuckPerms, or a display name has not been defined, it will default to the unformatted name
* ${rank_prefix} - The Rank's prefix. If there is no available prefix, it will be left blank
* ${rank_suffix} - The Rank's suffix. If there is no available suffix, it will be left blank
* ${world} - The world the player is int (overworld, nether, end)
* ${location} - The location of the player formatted as `<x> <y> <z>`, where all numbers are decimal
* ${LOCATION} - The same as `${location}` but all values are rounded down to integers, useful for placing blocks with commands
* ${x} / ${y} / ${z} - Get's the decimal value for the corresponding co-ordinate of the player
* ${X} / ${Y} / ${Z} - Same as above, but rounded down to integers

The co-ordinate-getters can all have simple mathematical expressions (+-*/) performed on them. There should be no spaces between any characters within the curly brackets. For example, to get the block beneath the player would be `${X} ${Y-1} ${Z}`. If both getter and the number are integer values then the returned value will be an integer, otherwise it will be a decimal. This means that if the player's X co-ordinate is 31, then `${X/2}` will return 15 rather than 15.5. 

Additionally, the `&` symbol can be used for formatting text, as [documented by Bukkit](https://dev.bukkit.org/projects/color-chat).