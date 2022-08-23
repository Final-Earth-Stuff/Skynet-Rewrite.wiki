# Map commands
## /totals
Lists total income, capped countries, unit count, and facilities for both teams.
## /prox [center country] [range in minutes]
By default lists all countries within the specified number of minutes from the center country

### Optional fields
**Team**

Optional field to show only countries in the range that have units of the selected team

**Points**

Optional field to specify number of travel points. Zero by default.

**Paratroopers**

Optional field to indicate if paratrooper tech was researched. False by default.


## /dis [origin] [destination] 
By default give the distance and time between origin and destination countries with 0 travel points and no paratroopers.

### Optional fields
**Points**

Optional field to specify number of travel points. Zero by default.

**Paratroopers**

Optional field to indicate if paratrooper tech was researched. False by default.


## /factories
Shows factory income breakdown by team.

## /spawns [hours]
Displays change in factory count in each teams spawns over the specified number of hours.

## /mines
Shows mine income breakdown by team.

## /nuke [origin] [destination] 
By default gives the distance and time between origin and destination countries for nukes launched with the SRBMs technology.

### Optional fields
**Tech**

Optional field to specify nuke tech level researched. Nukes I by default.

## /region [region name]
Shows both team's units, income and facilities for specified region by default.

### Optional fields
**Team**

Optional field to show info for only one team.

## /rigs
Shows rig income breakdown by team.


# Notification Commands
## /start [api key]
Stores api with the bot. This is need for notification features and personal stats command.
## /settings
Toggle which notifications you'd like to receive.
## /delete
Delete all your data. This is irreversible.

# Miscellaneous Commands
## /personalstats
Shows some personal stats for the user who used the command. Api key must be stored with bot in order to use this command. Command cannot be used to get stats for any player other than yourself. 

## /remind [minutes]
Bot will ping you a reminder after the entered number of minutes

### Optional fields
**Message**
Optional field to include a message with the reminder.

## /verify
Verifies the user using the command. Also updates team role, nickname and rank.

# Admin Commands
## /verify-all
Verifies all users in the server.

## /role
### /role add
Configure axis/allies/spectator roles for the server. Required for `/verify` to function.
### /role remove
### /role info

## /channel
### /channel add
Configure which channels the bot should use for verification, commands, admin logs, troop movement and land and facilities changes.
### /channel remove
### /channel info