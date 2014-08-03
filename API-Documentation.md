    lib = LibStub("LibRealmInfo")

The following methods are provided:


## GetRealmInfo

    name, apiName, rules, locale, battlegroup, region, timezone, connected, latinName = lib:GetRealmInfo(realmID)

#### Arguments

1. `realmID` - number/string: the ID for the realm to query (strings will be converted to numbers)

#### Returns

1. `name` - string: the realm name
2. `apiName` - string: the realm name without spaces, suitable for use with WoW API functions (eg. "BootyBay" vs "Booty Bay")
3. `rules` - string: one of "PVE", "PVP", "RP" or "RPPVP"
4. `language` - string: the official realm language, corresponds with [GetLocale](http://wowpedia.org/API_GetLocale)() values
5. `battlegroup` - string: the battlegroup to which the realm belongs
6. `region` - string: one of "US", "EU", "CN" or "TW" (Korean realms not yet supported)
7. `timezone` - string/nil: for enUS realms, one of "PST", "MST", "CST", "EST" or "AEST"
8. `connected` - table/nil: for connected realms, a table containing a list of realm IDs (includes the queried realm ID)
9. `latinName` - string/nil: for ruRU realms, the Latin-alphabet version of the realm name (eg. "Azuregos" vs "Азурегос")


## GetRealmInfoByName

    realmID, name, apiName, rules, locale, battlegroup, region, timezone, connected, latinName = lib:GetRealmInfoByName(name, region)

#### Arguments

1. `name` - string: the name for the realm to query (case-sensitive, but whitespace-insensitive)
2. `region` - string: one of "US", "EU", "CN" or "TW" (if not specified, the player's current region will be used if possible)

#### Returns

Same as for `GetRealmInfo` but with the addition of the `realmID` (number) in the first position.


## GetRealmInfoByUnit

:exclamation: This method only works in WoW 6.x (Warlords of Draenor).

     realmID, name, apiName, rules, locale, battlegroup, region, timezone, connected, latinName = lib:GetRealmInfoByUnit(unit)

#### Arguments

1. `unit` - string: a valid unit identifier (eg. "player" or "raid14")

#### Returns

Same as for `GetRealmInfo` but with the addition of the `realmID` (number) in the first position.