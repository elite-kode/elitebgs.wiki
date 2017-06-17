# Welcome to the EliteBGS wiki!

## Querying ##

For the public endpoints, the preferred method of querying is to use the query parameters. This section lists all the query parameters for all the public endpoints that are available.

All endpoints support compound querying, i.e. you can put as many parameters as you want in an `AND` logic.

**Warning: The parameters may change, deleted or more parameters may get added until a stable version of this API is released. Please make sure to check this area.**

### http://elitebgs.kodeblox.com/api/bodies ###

|Query Parameter|Description|
|---|---|
|ringtype|Ring type id|
|system|System id|
|bodygroup|Body group id|
|distancearrival|Distance to arrival in ls|
|landable|Boolean whether landable|

Search by name using the following endpoint:

`http://elitebgs.kodeblox.com/api/bodies/name/<name>`

### http://elitebgs.kodeblox.com/api/commodities ###

There are no query parameters yet but you can search by commodity id using the following endpoint:

`http://elitebgs.kodeblox.com/api/commodities/id/<commodity id>`

### http://elitebgs.kodeblox.com/api/factions ###

|Query Parameter|Description|
|---|---|
|allegiance|Allegiance id|
|government|Government id|
|state|State id|
|playerfaction|Boolean whether player faction|
|homesystem|Home system id|

Search by name using the following endpoint:

`http://elitebgs.kodeblox.com/api/factions/name/<name>`

### http://elitebgs.kodeblox.com/api/populatedsystems ###

|Query Parameter|Description|
|---|---|
|allegiance|Allegiance id|
|government|Government id|
|state|State id|
|primaryeconomy|Primary Economy id|
|permit|Boolean whether permit is required|
|security|Security id|

Search by name using the following endpoint:

`http://elitebgs.kodeblox.com/api/populatedsystems/name/<name>`

### http://elitebgs.kodeblox.com/api/stations ###

|Query Parameter|Description|
|---|---|
|controllingfaction|Controlling faction id|
|allegiance|Allegiance id|
|government|Government id|
|planetary|Boolean whether planetary|

Search by name using the following endpoint:

`http://elitebgs.kodeblox.com/api/stations/name/<name>`

### http://elitebgs.kodeblox.com/api/systems ###

|Query Parameter|Description|
|---|---|
|allegiance|Allegiance id|
|government|Government id|
|state|State id|
|primaryeconomy|Primary Economy id|
|permit|Boolean whether permit is required|
|security|Security id|

Search by name using the following endpoint:

`http://elitebgs.kodeblox.com/api/systems/name/<name>`