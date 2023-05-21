# What settings are available and why are some disabled?
All available settings for MK3 can be found [here](https://help.prusa3d.com/article/lcd-menu-original-prusa-i3_142322).

To avoid the problem of a member changing a crucial setting that is then not reverted for the next booking,
only basic settings should be available to members:
- Print from SD
- Load
- Unload
- Preheat
- Sheet type

whereas all settings are available a privileged user.

# Toggle between locked/unlocked
The idea is that a hidden switch can be used to toggle between modes.
Only board members, previous board members and members that have been given approval to use these settings
may use this switch.

GPIO PH7 that is part of the expansion connector P1 is unused and may be used for this purpose.

[[/docs/images/exp_headers_einsy_rambo.png|Expansion connector]]
[[/docs/images/exp_headers_2_einsy_rambo.png|Connector layout]]

# MK3 logic board
- [Einsy RAMBo](https://help.prusa3d.com/article/einsy-rambo-electronics-wiring-mk3-mk3s-mk3s_2107#electronics-wiring)
- [Einsy RAMBo Schematic v1.1](https://github.com/ultimachine/Einsy-Rambo/blob/1.1a/board/Project%20Outputs/Schematic%20Prints_Einsy%20Rambo_1.1a.PDF)
