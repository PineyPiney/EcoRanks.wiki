# File configuration

This page will give a detailed explanation on how to use the configuration file. The file is is located in plugins > EcoRanks > config.yml

## Initial state

Upon first running your server with the plugin installed, it will automatically create a config.yml file with some pre-made ranks. These will not be immediately fully functional, because the ranks in the config file will not exist on your server, but if you create the ranks and then give yourself the amount of money needed to trigger them then the plugin will give you the ranks, and trigger the functionality implemented in the config.

## Generic Values

Some parts of the config file can be set to apply to all values. These are **rankup_message**, **global_broadcast**, and **action_bar**.

* **rankup_message** is the message put in the chat when the player achieves a new rank.
* **global_broadcast** can be true or false, if set true then every player on the server will see the message, if false then only the player who has ranked up will see it.
* **action_bar** applies only when **global_broadcast** is set to false, is **action_bar** is set true then the message appears on the players action bar.

[Example image](https://imgur.com/iEZpO41)

## Ranks

All ranks are placed within the `ranks:` section of the config file. Each rank has 7 properties:
* name
* value
* server+commands



Each rank can be referred to within the file by whatever name you wish, however if a name isn't explicitly stated within the rank then the name will default to by its base name within the file

## Place Holders

There are many special phrases that can be used to inject variables into messages and commands in the config files, such as players names, the rank they just reached, etc.

All these phrases follow the same format: **${&lt;variable&gt;}**

For example, if your rankup_message was `${player_display} just reached rank ${rank_display}!` then the message would display the player's and rank's display name, with formatting (Colouring, Bold, Italic etc.)