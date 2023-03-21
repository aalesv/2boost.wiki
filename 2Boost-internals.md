## General information

The code works as follows - it intercepts ROM table calculate functions, determines state of cruise or Si-Drive switches ([`CFG_GLOBAL_MAP_SWITCH_SOURCE`](./global_vars.c#volatile-const-uint8-cfg_global_map_switch_source) variable controls what is used for map switching). Based on this state, it selects which 2Boost table to use instead of original table and then calls ROM table calc function.

Airflow calculation routine is intercepted separately and substituted to Speed Density algorithm.

Address substitution is used to intercept ROM functions. It is done manually via ROM editor. Setting Boost Target Hack (and other '... Hacks' including Speed Density) to Enable changes calling address of ROM calc table function to address of hooked functions defined in [`calc_hooked.c`](./calc_hooked.c) file ([`speed_density.c`](./speed_density.c) in case of airflow function).

Lookup table is used to simplify the code.

## Table of contents

[Project layout](./Project-layout)

[Build process](./Build-process)

[Source code documentation](./Source-code-documentation)