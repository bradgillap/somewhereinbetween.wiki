# Following WJ Documentation.

This is just some recorded steps as I go. I won't be highlighting obvious details like creating file structures.

## Wabbajack First Run Setup

Fantastic Wabbajack guide for first time setup with CC Content here.

https://github.com/LivelyDismay/Learn-To-Mod/blob/main/lessons/Setting%20up%20Stock%20Game%20for%20Skyrim%20SE.md


## Tools Folder (This is the way)

It's easier to update modding applications by just installing them as mods within MO2. However, Wabbajack's find and replace for directory paths doesn't seem to work perfectly with it. Recommendation from Wabbajack folks was to create a *"Tools"* directory within the MO2 path and put the apps there. This has resolved all of the pathing conflicts making life easier.

## Wabbajack Meta
Whitelist in WJ is a bastard and also direct download isn't available from enbdev without headers. Here's the bloody meta's for the difficult things so far.

### Meta Example for ENBDEV
```
[General]
directURLHeaders=Referer:http://enbdev.com/download_mod_tesskyrimse.htm
directURL=http://enbdev.com/enbseries_skyrimse_v0469.zip
```

### Meta Example for Vector Plexus High Poly Head
```
[General]
ips4Site=Vector Plexus
ips4Mod=283
ips4File=High_Poly_Head_v1.4_(SE).zip
```

Modding Practices.

LivelyDismay has on Github has a pretty good "How to mod" set of links and resources that are helpful. Worth reading.

https://github.com/LivelyDismay/Learn-To-Mod/wiki
