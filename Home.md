LibRealmInfo is a World of Warcraft addon library to provide information about realms. Use it through LibStub:

     lib = LibStub("LibRealmInfo")

The following API methods are available:

* [GetRealmInfo](https://github.com/Phanx/LibRealmInfo/wiki/API-GetRealmInfo)
* [GetRealmInfoByName](https://github.com/Phanx/LibRealmInfo/wiki/API-GetRealmInfoByName)
* [GetRealmInfoByUnit](https://github.com/Phanx/LibRealmInfo/wiki/API-GetRealmInfoByUnit) (WoW 6.x/Warlords of Draenor only)


## Finding realm IDs in WoW 5.x

On current 5.x live servers, realm IDs can be obtained for the player and the player's Battle.net friends using [BNGetToonInfo](http://wowpedia.org/API_BNGetToonInfo):

    _, _, _, _, realmID = BNGetToonInfo(presenceID or toonID)

or [BNGetFriendToonInfo](http://wowpedia.org/API_BNGetToonInfo):

    _, _, _, _, realmID = BNGetFriendToonInfo(friendIndex, toonIndex)

The player's own `presenceID` can be obtained using [BNGetInfo](http://wowpedia.org/API_BNGetInfo):

    presenceID = BNGetInfo()

These methods are only available while connected to Battle.net, and return no data on trial accounts, or on accounts for which Battle.net social features have been disabled via parental controls.


## Finding realm IDs in WoW 6.x

In WoW 6.x (Warlords of Draenor) realm IDs can be obtained directly from GUIDs for all player units:

    _, realmID = strsplit(":", UnitGUID("player"))

Note that in 6.x the GUID format will change depending on the unit type; the above example will only work for player units. See [this WoWI thread](http://www.wowinterface.com/forums/showthread.php?t=49503) for more information.