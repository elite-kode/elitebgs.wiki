# Welcome to the EliteBGS wiki!

## Querying ##

For the public endpoints, the preferred method of querying is to use the query parameters. This section lists all the query parameters for all the public endpoints that are available.

All endpoints support compound querying, i.e. you can put as many parameters as you want in an `AND` logic.

### http://elitebgs.kodeblox.com/api/bodies ###

|Query Parameter|Description|Options|
|---|---|---|
|name|Body name|nil|
|materials|Comma separated material names|nil|
|systemname|System name|nil|
|reservetypename|Reserve Name|nil|
|ispopulated|Boolean whether system is populated|`true`/`false`|
|power|Name of power in influence|nil|
|ringtypename|Ring type name|nil|
|bodygroupname|Comma separated body group name|nil|
|hasrings|Boolean whether body has rings|`true`/`false`|
|bodytypename|Comma separated body type name|nil|
|distancearrival|Distance to arrival in ls|nil|
|ismainstar|Boolean whether the body is the main star|`true`/`false`|
|specclass|Comma separated spectral class value|nil|
|lumoclass|Comma separated luminosity class value|nil|
|landable|Boolean whether landable|`true`/`false`|

Search by name using the following endpoint:

`http://elitebgs.kodeblox.com/api/bodies/name/<name>`

### http://elitebgs.kodeblox.com/api/commodities ###

There are no query parameters yet but you can search by commodity id using the following endpoint:

`http://elitebgs.kodeblox.com/api/commodities/id/<commodity id>`

### http://elitebgs.kodeblox.com/api/factions ###

|Query Parameter|Description|Options|
|---|---|---|
|name|Faction name|nil|
|allegiancename|Allegiance name|nil|
|governmentname|Government name|nil|
|statename|State name|nil|
|playerfaction|Boolean whether player faction|`true`/`false`|
|homesystemname|Home system name|nil|
|power|Name of power in influence|nil|

Search by name using the following endpoint:

`http://elitebgs.kodeblox.com/api/factions/name/<name>`

### http://elitebgs.kodeblox.com/api/populatedsystems ###

|Query Parameter|Description|Options|
|---|---|---|
|name|System name|nil|
|allegiancename|Allegiance name|nil|
|governmentname|Government name|nil|
|statename|State name|nil|
|primaryeconomyname|Primary Economy name|nil|
|power|Comma separated name of power|nil|
|powerstatename|Comma separated state of power|nil|
|permit|Boolean whether permit is required|`true`/`false`|
|securityname|Security name|nil|
|factioname|Name of faction in system|nil|
|presencetype|Presence type of faction|Optional but does not have any effect if used by itself|

Search by name using the following endpoint:

`http://elitebgs.kodeblox.com/api/populatedsystems/name/<name>`

### http://elitebgs.kodeblox.com/api/stations ###

|Query Parameter|Description|Options|
|---|---|---|
|name|Station name|nil|
|ships|Comma separated ship names|nil|
|moduleid|Comma separated module ids|[Module Id reference](https://eddb.io/archive/v5/modules.json)
|factionname|Name of faction in control|nil|
|allegiancename|Allegiance name|nil|
|governmentname|Government name|nil|
|minlandingpad|Minimum landing pad present|`l`/`m`/`s`|
|distancestar|Maximum distance to arrival in ls|nil|
|facilities|Comma separated names of facilities|`blackmarket`/`market`/`refuel`/`repair`/`restock`/`outfitting`/`shipyard`|
|commodities|Comma separated commodity ids|[Commodity Id reference](https://eddb.io/archive/v5/commodities.json)
|stationtypename|Comma separated station types|nil|
|planetary|Boolean whether planetary|`true`/`false`|
|economyname|Economy name|nil|
|permit|Boolean whether permit is required|`true`/`false`|
|power|Comma separated name of power|nil|
|powerstatename|Comma separated state of power|nil|

Search by name using the following endpoint:

`http://elitebgs.kodeblox.com/api/stations/name/<name>`

### http://elitebgs.kodeblox.com/api/systems ###

|Query Parameter|Description|Options|
|---|---|---|
|name|System name|nil|
|allegiancename|Allegiance name|nil|
|governmentname|Government name|nil|
|statename|State name|nil|
|primaryeconomyname|Primary Economy name|nil|
|power|Comma separated name of power|nil|
|powerstatename|Comma separated state of power|nil|
|permit|Boolean whether permit is required|`true`/`false`|
|securityname|Security name|nil|

Search by name using the following endpoint:

`http://elitebgs.kodeblox.com/api/systems/name/<name>`