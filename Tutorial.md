# Overview

Before we go into the setup, it is important to understand that there are 3 possible ways for collecting taxes.
1) Collect from all players (`collectall`)
2) Collect based on rank (`collectrank`)
3) Collect based on balance (`collectbal`)

The plugin is compatible with any vault-based economy plugin and also comes with additional support for [**GriefPrevention**](https://www.spigotmc.org/resources/griefprevention.1884/) for those who are looking to include property taxes. Note that support for other forms of land claim plugins is currently not supported. If you require help with scheduling tax collections, you may also refer to [Example Schedules](https://github.com/tjtanjin/QuickTax/wiki/Example-Schedules) that may aid your understanding in the configuration of the plugin.

# Initial Setup

The initial setup of the plugin is very simple. By default, there are no tax schedule collections enabled so it is safe to just load the plugin without fearing any economical damage. Simply **[download the JAR file from spigot](https://www.spigotmc.org/resources/quicktax.96495/)**, drop it into your server and do a quick restart!

# General Configurations

General options are found at the very top of `config.yml` under the **General Configurations** section and the fields are as listed below:
```
storage-type: None
host: 127.0.0.1
port: 3306  
user: survtop  
password: password  
database-name: survtop  
table-name: survtop
lang-file: en.yml
enable-sound: true
play-sound: ENTITY_PLAYER_LEVELUP
```
While storage is optional for collecting taxes using this plugin, it is required if you wish to track player stats as well as have a leaderboard. Note that the following three options are available for `storage-type`:
- None
- YAML
- MySQL

By default, `storage-type` is set to None and you can ignore this entire section. If set to MySQL, you will need some knowledge on setting up a MySQL server for storing the leaderboard data (assumed knowledge). If set to YAML, then the creation of the YAML files are automatically done for you so there is no additional work required of you.

The plugin comes default with the English language. However, you can easily create a file in another language, drop it within the `lang` folder of the plugin and then update the `lang-file` field above in your `config.yml` to use the new file.

Finally, you may optionally play a sound to players during tax collection via the `enable-sound` field. If enabled, then the sound chosen via the `play-sound` field will be played to players during tax collections.

# Leaderboard Configurations

The leaderboard section can be found within the **Leaderboard Configuration** section. The fields provided are as listed below:
```
update-interval: 3600
update-on-start: false  
```
By default, the `update-interval` is 3600 seconds which means the leaderboard updates every 1 hour. The `update-on-start` option also defaults to false which means the leaderboard will not perform an initial update on server start. 

# Grief Prevention Integration

If you have grief prevention installed and wish to include it as a form of property tax, then this section is for you and contains the following one field:
```
tax-claims: false
```
By default, `tax-claims` is set to false. You will need to set it to true in order to collect taxes by claims.
```

# Commands & Permissions

The plugin comes with the following permissions and their associated commands/actions:

**Permission Nodes Recommended for Players:**
- `survtop.help`
  - Command: /st help
  - Description: list all commands
  
- `survtop.stats.self`
  - Command: /st stats
  - Description: view your own wealth stats

- `survtop.gui.details.self`
  - Command: None
  - Description: allow viewing of block/spawner/container/inventory breakdown in GUI for self

- `survtop.top`
  - Command: /st top
  - Description: view wealth leaderboard

- `survtop.iteminfo`
  - Command: /st iteminfo
  - Description: view balance, block, spawner, container and inventory item values info

**Permission Nodes Recommended for Admins:**
- `survtop.stats.others`
  - Command: /st stats <name>
  - Description: view wealth stats of others

- `survtop.gui.details.others`
  - Command: None
  - Description: allow viewing of block/spawner/container/inventory breakdown in GUI for others
  
- `survtop.update`
  - Command: /st update
  - Description: trigger an update for the leaderboard

- `survtop.reload`
  - Command: /st reload
  - Description: reload the plugin (existing calculations will be terminated)

- `survtop.dump`
  - Command: /st dump
  - Description: dump logs for debugging

- `survtop.sign.add`
  - Command: None
  - Description: allow adding of leaderboard signs

- `survtop.sign.remove`
  - Command: None
  - Description: allow removing of leaderboard signs

# Leaderboard Signs Setup

<p align="center">
  <img src="https://imgur.com/TaZOhsV.gif" />
</p>

-   Place a wall sign and type the following:
    -   1st line of sign:  `survivaltop`
    -   2nd line of sign: `<rank>`
 
-   Note that the  **<rank>**  above refers to the leaderboard rank that you wish to set the sign for. So for example, here is what you will type exactly for a leaderboard rank 1 sign:
    -   1st line of sign: `survivaltop`
    -   2nd line of sign:  `1`
-   The 3rd and 4th line will be automatically updated with information about the player at that particular position.
-   Player heads are optional and should you wish to include them, you may place  **any player head**  **one block directly above the sign**  or  **one block above the block on which the wall sign is being placed on**.
-   The leaderboard signs and heads will then automatically update themselves on every leaderboard update.

# GUI Customisation

All GUI menus found in the plugin are completely customisable. There are 2 types of GUI (1 for item info and 1 for stats) and each of them comes with a main page and several subpages. The settings for the GUI may be found inside their respective `info.yml` and `stats.yml` file contained inside the `menu` folder. Both files share a similar configuration structure and comments have been written above each setting to guide users (the approach for customising both GUI are the same). You will find the following settings for customizing the main page:
- main-page-title
- main-page-size
- main-page-buttons
- main-page-background

As the `main-page-title` setting imply, this is used to set the title of the main page. Naturally, `main-page-size` decides the size of the menu. Note that sizes have to be in multiples of 9 (other values will be rounded up to the nearest multiple). Under `main-page-buttons`, settings for the buttons that appear on the main page are set. However, only block, spawner, container and inventory buttons are clickable (i.e. able to access subpages) since these come with more detailed breakdowns while others do not. Within each button, you will also find a list of fields which are `slot`, `name`, `lore`, `material` and `enchanted`. These are self-explanatory fields for setting the position and details of the items to use for the buttons. Finally, `main-page-background` is used to set the slot and material to use for the main page background.

For the subpages, we have the following settings:
- sub-page-block-title
- sub-page-spawner-title
- sub-page-container-title
- sub-page-inventory-title
- sub-page-size
- sub-page-buttons
- sub-page-items
- sub-page-background

The `title`, `size`, `buttons` and `background` settings above are similar to their counterpart settings for the main page. However, for the subpages, the buttons are for returning to main menu or navigating the pages. There is also a unique setting here with no counterpart on the main page, that is `sub-page-items`. Within this, you will find a list of fields which are `name`, `lore` and `slots`. These are also self-explanatory fields for setting the positions and details of the items in subpages that are set in `blocks.yml`, `spawners.yml`, `containers.yml` and `inventories.yml`.

Finally, it is also possible to add your own buttons (although unclickable) for the PAPI values that you have included in your wealth calculations. Adding to GUI is slightly more complicated than adding to chat but is still relatively straightforward. Note that the instructions here applies to both item info and stats menu (in case you want to add your PAPI category to both). More specifically, to add to the stats GUI, you would open up the `stats.yml` file and under `main-page-buttons`, add a new button with the key being the name of your PAPI category. For example, to add the `tax-paid` category into your stats GUI, the new entry would look as such:
```
tax-paid:
    slot: 17
    name: "&bTax Paid Wealth"
    lore:
      - "&eValue: &a%value%"
    material: GOLD_INGOT
    enchanted: false
```

Ensure that the key used here is exactly the same as your PAPI category in order for the values to show up correctly in your GUI!

# PAPI Placeholders

The plugin also provides its own [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) support. Note that {} brackets indicate variable names e.g. {position} represents leaderboard position and {name} represents entity name  

You may find **leaderboard placeholders** below.  
- `%survtop_top_name_{position}%`: name of entity at specified leaderboard position, default is "None"
- `%survtop_top_wealth_{position}%`: wealth of entity at specified leaderboard position, default is "0"

You may find **entity stats placeholders** below. Note that if {name} is omitted e.g. `%survtop_entity_position%`, then the name of the sender is used instead (i.e. stats retrieved are those of the sender).
- `%survtop_entity_position_{name}%`: position of entity for its given name, default is "None"  
- `%survtop_entity_total_wealth_{name}%`: total wealth of entity as last calculated in leaderboard update, default is "0"  
- `%survtop_entity_bal_wealth_{name}%`: balance wealth of entity as last calculated in leaderboard update, default is "0"
- `%survtop_entity_land_wealth_{name}%`: land wealth of entity as last calculated in leaderboard update, default is "0"
- `%survtop_entity_block_wealth_{name}%`: block wealth of entity as last calculated in leaderboard update, default is "0"
- `%survtop_entity_spawner_wealth_{name}%`: spawner wealth of entity as last calculated in leaderboard update, default is "0"
- `%survtop_entity_container_wealth_{name}%`: container wealth of entity as last calculated in leaderboard update, default is "0"
- `%survtop_entity_inv_wealth_{name}%`: inventory wealth of entity as last calculated in leaderboard update, default is "0"