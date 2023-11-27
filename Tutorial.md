# Overview

Before we go into the setup, it is important to understand that there are 5 possible ways for collecting taxes.
1) Collect from all players (`collectall`)
2) Collect directly from a player (`collectname`)
3) Collect based on rank (`collectrank`)
4) Collect based on balance (`collectbal`)
5) Collect based on activity (`collectactivity`)

The plugin is compatible with any vault-based economy plugin (minimally, [**Vault**](https://www.spigotmc.org/resources/vault.34315/) and an economy plugin must be installed). It also comes with additional support for [**GriefPrevention**](https://www.spigotmc.org/resources/griefprevention.1884/) for those who are looking to include property taxes. Note that support for other forms of land claim plugins is currently not supported.

# Initial Setup

The initial setup of the plugin is very simple. By default, there are no tax schedule collections enabled so it is safe to just load the plugin without fearing any economical damage. Simply **[download the JAR file from spigot](https://www.spigotmc.org/resources/quicktax.96495/)**, drop it into your server and do a quick restart!

# General Configurations

General options are found at the very top of `config.yml` under the **General Configurations** section and the fields are as listed below:
```
storage-type: None
host: 127.0.0.1
port: 3306
user: quicktax
password: password
database-name: quicktax
table-name: quicktax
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
By default, the `update-interval` is 3600 seconds which means the leaderboard updates every 1 hour. The `update-on-start` option defaults to true which means the leaderboard will perform an initial update on server start. 

# Storage Configurations

Storage is optional for the functionality of this plugin and for the majority of the users, it is likely that this will be disabled. There is little reason to store the leaderboard unless for example, you have your own website that you wish to show the leaderboard on as well (in which case, storing it in MySQL and pulling the information from it is a viable use case).

Storage options can be found in the Storage Configurations section and comes with the following fields:
```
storage-type: None
host: 127.0.0.1
port: 3306  
user: survtop  
password: password  
database-name: survtop  
table-name: survtop
```
Note that the following three options are available for `storage-type`:
- None
- YAML
- MySQL

By default, `storage-type` is set to None and you can ignore this entire section. If set to MySQL, you will need some knowledge on setting up a MySQL server for storing the leaderboard data. If set to YAML, then the creation of the YAML files are automatically done for you so there is no additional work required of you. 

The remaining options of this section are only relevant if you are using MySQL and knowledge of these options are assumed if you choose to use this option.

# Grief Prevention Integration

If you have grief prevention installed and wish to include it as a form of property tax, then this section is for you and contains the following one field:
```
tax-claims: false
```
By default, `tax-claims` is set to false. You will need to set it to true in order to collect taxes by claims.

# Commands & Permissions

The plugin comes with the following permissions and their associated commands/actions:

**Permission Nodes Recommended for Players:**
- `quicktax.help`
  - Command: /qt help
  - Description: list all commands
  
- `quicktax.pay`
  - Command: /qt pay <amount>
  - Description: pay tax to the server

- `quicktax.top`
  - Command: /qt top
  - Description: view tax payer leaderboard

- `quicktax.stats`
  - Command: /qt stats
  - Description: view your own tax stats

- `quicktax.schedule.view.enabled`
  - Command: /qt schedule view
  - Description: view enabled tax collection schedules

**Permission Nodes Recommended for Admins:**
- `quicktax.stats.others`
  - Command: /qt stats <name>
  - Description: views a specific player's tax stats

- `quicktax.collectall`
  - Command: /qt collectall
  - Description: taxes all players

- `quicktax.collectrank`
  - Command: /qt collectrank
  - Description: taxes players based on rank

- `quicktax.collectbal`
  - Command: /qt collectbal
  - Description: taxes players based on balance

- `quicktax.collectname`
  - Command: /qt collectname <name> <amount>
  - Description: taxes a specific player

- `quicktax.server.stats`
  - Command: /qt server stats
  - Description: views the server total tax stats

- `quicktax.server.withdraw.self`
  - Command: /qt server withdraw <amount>
  - Description: withdraws money to self from server tax balance

- `quicktax.server.withdraw.others`
  - Command: /qt server withdraw <amount> <name>
  - Description: withdraws money to player from server tax balance

- `quicktax.schedule.start`
  - Command: /qt schedule start
  - Description: starts tax collection schedule

- `quicktax.schedule.stop`
  - Command: /qt schedule stop
  - Description: stops tax collection schedule

- `quicktax.schedule.view.*`
  - Command: /qt schedule view
  - Description: views all schedules
  
- `quicktax.update`
  - Command: /qt update
  - Description: trigger an update for the leaderboard

- `quicktax.reload`
  - Command: /qt reload
  - Description: reload the plugin

- `quicktax.sign.add`
  - Command: None
  - Description: allow adding of leaderboard signs

- `quicktax.sign.remove`
  - Command: None
  - Description: allow removing of leaderboard signs

# Leaderboard Signs Setup

<p align="center">
  <img src="https://imgur.com/TaZOhsV.gif" />
</p>

-   Place a wall sign and type the following:
    -   1st line of sign:  `quicktax`
    -   2nd line of sign: `<rank>`
 
-   Note that the  **<rank>**  above refers to the leaderboard rank that you wish to set the sign for. So for example, here is what you will type exactly for a leaderboard rank 1 sign:
    -   1st line of sign: `quicktax`
    -   2nd line of sign:  `1`
-   The 3rd and 4th line will be automatically updated with information about the player at that particular position.
-   Player heads are optional and should you wish to include them, you may place  **any player head**  **one block directly above the sign**  or  **one block above the block on which the wall sign is being placed on**.
-   The leaderboard signs and heads will then automatically update themselves on every leaderboard update.

# PAPI Placeholders

The plugin also provides its own [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) support. Note that {} brackets indicate variable names e.g. {rank} represents leaderboard position and {scheduleName} represents name of schedule

You may find **leaderboard placeholders** below.  
- `%qtax_top_name_{rank}%`: name of entity at specified leaderboard position, default is "None"
- `%qtax_top_tax_{rank}%`: tax paid by entity at specified leaderboard position, default is "0"

More placeholders are also available as shown:
- `%qtax_server_tax_collected%` - total server tax collected
- `%qtax_server_tax_balance%` - total server tax balance
- `%qtax_player_total_paid%` - player's total tax paid
- `%qtax_player_last_paid%` - player's last tax paid
- `%qtax_schedule_type_{scheduleName}%` - get the schedule type
- `%qtax_schedule_freq_{scheduleName}%` - get the schedule frequency (seconds)
- `%qtax_schedule_next_run_{scheduleName}%` - get the time for schedule's next run
- `%qtax_schedule_timezone_{scheduleName}%` - get the schedule timezone
- `%qtax_top_name_{rank}%` - get the player name at specified rank
- `%qtax_top_tax_{rank}%` - get the player total tax paid at specified rank