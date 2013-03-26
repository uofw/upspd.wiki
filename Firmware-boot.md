= Overview =

There's two ways of booting the firmware: running the IPL, or using reboot.bin (TODO: describe more). The sysmem.prx and then the loadcore.prx modules are started by reboot.bin (/the IPL?).

= Loadcore =

Loadcore starts all the main PSP modules, including init.prx.

= Init =

Init.prx starts the VSH / game modules.