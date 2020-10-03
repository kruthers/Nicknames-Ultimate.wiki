Within Nicknames Ultimate there is an extensive configuration file. This config gives you a range of options from storage methods, banned words and prefixes.
Default config: https://github.com/kruthers/Nicknames-Ultimate/blob/master/src/main/resources/config.yml
_This page only relates to the config after 1.2.0, any config prior to that is unsupported and undocumented_

# Options

## Storage Options `storage`
In this section it contains all the details about the way it stores the nicknames and adds support for bungee cord
* type - `file` | `mysql` default: `file` - Use to define which way it stores peoples nicknames and reads from them
* autosave_data - `true` | `false` default: `true` - when using json storage this will update the json file on a regular bases to keep the file up-to-date
* ~~save_usernames - `true` | `false` default: `false` - If true the plugin will save all known names using the storage type provided. When false and `nickname_settings.check_if_user` is true it will search the local servers player data file todo the checks.~~
### database
This section contains details about connection to the database for mysql
* host - host for the database
* port - port of where the database is hosted
* database - database name
* username - username to connect with
* password - password to connect with

## Nickname Settings `nickname_settings`
Contains all rules and settings for nicknames and how they look
* prefix - Character that you want to display in front of any nicknames
* max_length - The max length of which the nickname can be
* min_length - Sets what the minimum length of a nickname can be
* fuzzy_check - between`100`-`60` default: `100` - a value in which usernames and block words are check against with a fuzzy filter
* check_duplicate - `true` | `false` default: `true`  - If true it will block people from setting there nickname the same as someones else
* check_if_user - `true` | `false` default: `true` - If true it will check if there nickname is similar to another users, username
* block_formatting - `true` | `false`default: `false` - If true formatting will be blocked for anyone that does not bypass checks
* blocked_words - `list` - A list of words that are directly blocked
* check_on_join - `true` | `false` default: `true`- If true it will redo checks on the nickname when they join to make sure it is still valid

## Display Name Settings `display_name`
This handles the manipulation for the players nametag
* set_player_list - `true` | `false` default: `true`- If true it will set the plugin handle their tab display name
* player_list_format - default: `{display_name}` - If `set_player_list` is true this will handle the format of player names in tab
* ~~set_nametag - `true` | `false` default: `true`- If true it will set the plugin handle their name tab above there name~~
* ~~nametag_format - default: `{display_name}` - If `set_nametag` is true this will specify the format used for their nametag~~ Option will be added in a future update

## Messages `messages`
This section handles most of the messages the plugin gives
* unknown_error - The message when an unknown error occurs
* no_permission - The message when the player tries to-do something they don't have permissions for
### nickname
Error messages for when a nickname is invalid
* too_short - When the nickname is shorter then `nickname_setting.min_length`
* too_long - When the nickname is longer then `nickname_setting.max_length`
* taken - When `nickname_setting.check_duplicate` is true this will return if they try to use a taken nickname
* illegal_formatting - Is thrown when a user tries to use chat formatting when blocked
* banned_word - Is thrown when they use a word that has been blocked
* username - When `nickname_setting.check_if_user` this is thrown if they try setting there nickname to a username

# Extra Details
* **Placeholders** This plugin supports a few internal placeholders and external ones provided by [Vault](https://dev.bukkit.org/projects/vault) and [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/). Read more about internal placeholders [here]
* **Bungee cord** When using bungee cord you will need to set the storage type to either `mysql` or `mariabd`
* Strikethough text is a config settings that have been removed recently or are being considered for addition in a future update
