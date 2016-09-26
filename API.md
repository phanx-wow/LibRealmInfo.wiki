## GetRealmInfo

    id, name, apiName, rules, locale, battlegroup, region, timezone, connected, latinName
    = LibStub("LibRealmInfo"):GetRealmInfo(name, region)

### Arguments

1. `name` - string: The name of the realm to query
2. `realm` - (optional) string: The region to query. If not specified, the player's region will be used.

### Returns

1. `id` - number: the realm ID
2. `name` - string: the realm name
3. `apiName` - string: the realm name as it appears when appended to player names in-game (ie. without spaces)
4. `rules` - string: one of "PVE", "PVP", "RP" or "RPPVP"
5. `language` - string: the official realm language, corresponds with [GetLocale](http://wowpedia.org/API_GetLocale)() values
6. `battlegroup` - string: the battlegroup to which the realm belongs
7. `region` - string: one of "US", "EU", "CN" or "TW" (Korean realms not yet supported)
8. `timezone` - string/nil: for enUS realms, one of "PST", "MST", "CST", "EST" or "AEST"
9. `connectedRealms` - table/nil: for connected realms, a table containing a list of realm IDs (including the queried realm ID)
10. `latinName` - string/nil: for ruRU realms, the Latin-alphabet version of the realm name (eg. "Azuregos" vs "Азурегос")
11. `latinApiName` - string/nil: for ruRU realms, the Latin-alphabet version of the realm's name as it appears when appended to player names in-game

## GetRealmInfoByID

    id, name, apiName, rules, locale, battlegroup, region, timezone, connected, latinName
    = LibStub("LibRealmInfo"):GetRealmInfoByID(id)

### Arguments

1. `id`  - number: The ID for the realm to query (strings will be converted to numbers)

### Returns

Same as [GetRealmInfo](#getrealminfo).

## GetRealmInfoByGUID

    id, name, apiName, rules, locale, battlegroup, region, timezone, connected, latinName
    = LibStub("LibRealmInfo"):GetRealmInfoByID(guid)

### Arguments

1. `guid`  - string: The GUID of the unit whose realm to query.

### Returns

Same as [GetRealmInfo](#getrealminfo).

## GetRealmInfoByUnit

    id, name, apiName, rules, locale, battlegroup, region, timezone, connected, latinName
    = LibStub("LibRealmInfo"):GetRealmInfoByID(unit)

### Arguments

1. `unit`  - string: The unit ID (eg. "target") of the unit whose realm to query.

### Returns

Same as [GetRealmInfo](#getrealminfo).