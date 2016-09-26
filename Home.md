LibRealmInfo is a World of Warcraft addon library to provide information about realms. Use it through LibStub:

     lib = LibStub("LibRealmInfo")

See also:

* [How to embed LibRealmInfo in your addon](https://github.com/Phanx/LibRealmInfo/wiki/Embedding)

The following API methods are available:

* [GetRealmInfo](https://github.com/Phanx/LibRealmInfo/wiki/API#getrealminfo)
* [GetRealmInfoByID](https://github.com/Phanx/LibRealmInfo/wiki/API#getrealminfobyid)
* [GetRealmInfoByGUID](https://github.com/Phanx/LibRealmInfo/wiki/API#getrealminfobyguid)
* [GetRealmInfoByUnit](https://github.com/Phanx/LibRealmInfo/wiki/API#getrealminfobyunit)

## Finding realm IDs in WoW 6.x

In WoW 6.x (Warlords of Draenor) realm IDs can be obtained directly from GUIDs for all player units:

    _, realmID = strsplit(":", UnitGUID("player"))

Note that in 6.x the GUID format will change depending on the unit type; the above example will only work for player units. See [this WoWI thread](http://www.wowinterface.com/forums/showthread.php?t=49503) for more information.