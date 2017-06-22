# Welcome to the EliteBGS wiki!

## Querying ##

For the public endpoints, the preferred method of querying is to use the query parameters. This section lists all the query parameters for all the public endpoints that are available.

All endpoints support compound querying, i.e. you can put as many parameters as you want in an `AND` logic.

**Warning: The parameters may change, deleted or more parameters may get added until a stable version of this API is released. Please make sure to check this area.**

### http://elitebgs.kodeblox.com/api/bodies ###

|Query Parameter|Description|
|---|---|
|name|Body name|
|ringtypename|Ring type name|
|systemname|System name|
|reservetypename|Reserve Name|
|ispopulated|Boolean whether system is populated|
|power|Name of power in influence|
|bodygroupname|Body group name|
|bodytypename|Body type name|
|distancearrival|Distance to arrival in ls|
|ismainstar|Boolean whether the body is the main star|
|landable|Boolean whether landable|

Search by name using the following endpoint:

`http://elitebgs.kodeblox.com/api/bodies/name/<name>`

### http://elitebgs.kodeblox.com/api/commodities ###

There are no query parameters yet but you can search by commodity id using the following endpoint:

`http://elitebgs.kodeblox.com/api/commodities/id/<commodity id>`

### http://elitebgs.kodeblox.com/api/factions ###

|Query Parameter|Description|
|---|---|
|name|Faction name|
|allegiancename|Allegiance name|
|governmentname|Government name|
|statename|State name|
|playerfaction|Boolean whether player faction|
|homesystemname|Home system name|
|power|Name of power in influence|

Search by name using the following endpoint:

`http://elitebgs.kodeblox.com/api/factions/name/<name>`

### http://elitebgs.kodeblox.com/api/populatedsystems ###

|Query Parameter|Description|
|---|---|
|name|System name|
|allegiancename|Allegiance name|
|governmentname|Government name|
|statename|State name|
|primaryeconomyname|Primary Economy name|
|power|Name of power in influence|
|powerstatename|State of power in influence|
|permit|Boolean whether permit is required|
|securityname|Security name|

Search by name using the following endpoint:

`http://elitebgs.kodeblox.com/api/populatedsystems/name/<name>`

### http://elitebgs.kodeblox.com/api/stations ###

|Query Parameter|Description|
|---|---|
|name|Station name|
|allegiancename|Allegiance name|
|governmentname|Government name|
|planetary|Boolean whether planetary|

Search by name using the following endpoint:

`http://elitebgs.kodeblox.com/api/stations/name/<name>`

### http://elitebgs.kodeblox.com/api/systems ###

|Query Parameter|Description|
|---|---|
|name|System name|
|allegiancename|Allegiance name|
|governmentname|Government name|
|statename|State name|
|primaryeconomyname|Primary Economy name|
|power|Name of power in influence|
|powerstatename|State of power in influence|
|permit|Boolean whether permit is required|
|securityname|Security name|

Search by name using the following endpoint:

`http://elitebgs.kodeblox.com/api/systems/name/<name>`