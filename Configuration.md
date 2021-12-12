# File configuration

This page will give a detailed explanation on how to use the configuration file. The file is is located in plugins > EcoRanks > config.yml

## Initial state

Upon first running your server with the plugin installed, it will automatically create a config.yml file with some pre-made ranks. These will not be immediately fully functional, because the ranks in the config file will not exist on your server, but if you create the ranks and then give yourself the amount of money needed to trigger them then the plugin will give you the ranks, and trigger the functionality implemented in the config.

## Generic Values

Some parts of the config file can be set to apply to all values. These are **rankup_message**, **global_broadcast**, and **action_bar**.

* **rankup_message** is the message put in the chat when the player achieves a new rank.
* **global_broadcast** can be true or false, if set true then every player on the server will see the message, if false then only the player who has ranked up will see it.
* **action_bar** applies only when **global_broadcast** is set to false, is **action_bar** is set true then the message appears on the players action bar.

![Generic Values](https://imgur.com/w9lqppm)