# Current known issues
- https://github.com/montlikadani/TabList/issues
- Problems with fake players
  - By enabling **tablist objects**, everyone, including these fake players, will be shown a score next to the player to show some useful information. But because the objects are implemented so that they appear for each _EntityPlayer_, it may not be possible to remove them on a per-player basis. This causes the created fake players to be displayed each time with a score that is 0 as the default. Related issue [#316](https://github.com/montlikadani/TabList/issues/316)
- Tablist objectives of ping and custom sometimes does not displays.
- Sometimes the groups ordering works, sometimes not. This is a very rare behaviour, less reproducible.
