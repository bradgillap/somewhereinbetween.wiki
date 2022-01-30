# Following WJ Documentation.

This is just some recorded steps as I go. I won't be highlighting obvious details like creating file structures.

## Wabbajack First Run Setup 
- Delete skyrim from steam.
- Delete leftover skyrim files from steam common file folder.
- Delete skyrim from %USERPROFILE%/documents/mygames.
- Install skyrimse from steam.
- backup unmodified fresh install via steam backup to save time later.
- Use archive version from github for MO2. I grabbed [Mod.Organizer-2.4.4.7z](https://github.com/ModOrganizer2/modorganizer/releases/tag/v2.4.4).
- Extract mo2 and open for the first time as a portable installation.
- Add MO2 7z to the meta file and run a first compile build in Wabbajack


## Wabbajack gotchas
Whitelist in WJ is a bastard and also direct download isn't available from enbdev without headers. Here's the bloody meta.

### Meta example for enb

`[General]`

`directURLHeaders=Referer:http://enbdev.com/download_mod_tesskyrimse.htm`

`directURL=http://enbdev.com/enbseries_skyrimse_v0466.zip`

### Meta example for vector plexus

`[General]`

`ips4Site=Vector Plexus`

`ips4Mod=283`

`ips4File=High_Poly_Head_v1.4_(SE).zip`