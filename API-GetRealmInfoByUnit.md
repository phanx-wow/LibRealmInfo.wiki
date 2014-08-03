## GetRealmInfoByUnit

:exclamation: This method only works in WoW 6.x (Warlords of Draenor).

     realmID, name, apiName, rules, locale, battlegroup, region, timezone, connected, latinName = LibStub("LibRealmInfo"):GetRealmInfoByUnit(unit)

### Arguments

1. `unit` - string: a valid unit identifier (eg. "player" or "raid14")

### Returns

1. `realmID` - number: the realm ID
2. `name` - string: the realm name
3. `apiName` - string: the realm name without spaces, suitable for use with WoW API functions (eg. "BootyBay" vs "Booty Bay")
4. `rules` - string: one of "PVE", "PVP", "RP" or "RPPVP"
5. `language` - string: the official realm language, corresponds with [GetLocale](http://wowpedia.org/API_GetLocale)() values
6. `battlegroup` - string: the battlegroup to which the realm belongs
7. `region` - string: one of "US", "EU", "CN" or "TW" (Korean realms not yet supported)
8. `timezone` - string/nil: for enUS realms, one of "PST", "MST", "CST", "EST" or "AEST"
9. `connected` - table/nil: for connected realms, a table containing a list of realm IDs (includes the queried realm ID)
10. `latinName` - string/nil: for ruRU realms, the Latin-alphabet version of the realm name (eg. "Azuregos" vs "Азурегос")