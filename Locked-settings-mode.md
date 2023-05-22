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
The idea is that a hidden switch can be used to toggle between modes.
Only board members, previous board members and members that have been given approval to use these settings
may use this switch.

# Toggle between locked/unlocked details

PJ5 is unused when no logical analyzer is connected to the device. Here we can instead connect a switch that can be used to decide when to run in locked mode.

[[/images/exp_headers_pins.png|Expansion connector]]

# MK3 logic board
- [Einsy RAMBo 1.0a](https://help.prusa3d.com/article/einsy-rambo-electronics-wiring-mk3-mk3s-mk3s_2107#electronics-wiring)
- [Einsy RAMBo 1.0a Schematic](https://github.com/ultimachine/Einsy-Rambo/blob/1.0a/board/Project%20Outputs/Schematic%20Prints_Einsy%20Rambo_1.0a.PDF)
- [Atmega 2650](https://www.microchip.com/en-us/product/ATmega2560)
