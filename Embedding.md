This page will walk you through the steps needed to embed LibRealmInfo in your addon, so other users of your addon don't need to install LibRealmInfo separately.


## If you are using the Curse packager:

**1.** Add LibRealmInfo and LibStub to your addon's [.pkgmeta file](https://legacy.curseforge.com/wiki/projects/pkgmeta-file/):

```
externals:
    Libs/LibStub: svn://svn.wowace.com/wow/libstub/mainline/tags/1.0
    Libs/LibRealmInfo:
        tag: latest
        url: git://git.curseforge.com/wow/librealminfo/mainline.git
```

*Note that the above example uses LibStub's "1.0" tag, rather than automatically using the latest tag. This is intentional (and what I do in all of my own addons) because later tags include a bunch of useless files (mostly testing files for development) but don't actually make any changes to the LibStub library itself, just the Interface number in its TOC file. You are of course free to use any tag you want if you don't mind having these extra files packaged with your addon.*

**2.** Add both libraries to your addon's TOC file. LibStub needs to be loaded before LibRealmInfo, and both need to be loaded before your addon's files:

```
## Interface: 70000
## Title: Your Addon

#@no-lib-strip@
Libs/LibStub/LibStub.lua
Libs/LibRealmInfo/LibRealmInfo.lua
#@end-no-lib-strip@

YourAddon.lua
```

**3.** Your development copy of your addon won't actually contain a copy of LibRealmInfo, so don't forget to install one as a standalone addon!


## If you are not using the Curse packager:

**1.** Copy LibRealmInfo and LibStub into your addon's folder. It's recommended to put libraries into a dedicated subfolder for libraries:

```
YourAddon/
    Libs/
        LibRealmInfo/
            LibRealmInfo.lua
        LibStub/
            LibStub.lua
    YourAddon.lua
    YourAddon.toc
```

**2.** Add both libraries to your addon's TOC file. LibStub needs to be loaded before LibRealmInfo, and both need to be loaded before your addon's files:

```
## Interface: 70000
## Title: Your Addon

#@no-lib-strip@
Libs/LibStub/LibStub.lua
Libs/LibRealmInfo/LibRealmInfo.lua
#@end-no-lib-strip@

YourAddon.lua
```

**3.** Don't forget to periodically check for new version of LibRealmInfo, so your addon isn't working with an outdated copy!