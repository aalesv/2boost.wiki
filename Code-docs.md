## General information

The code works as follows - it intercepts ROM table calculate functions, determines state of cruise or Si-Drive switches (CFG_GLOBAL_MAP_SWITCH_SOURCE variable controls what is used for map switching). Based on this state, it selects which 2Boost table to use instead of original table and then calls ROM table calc function.

Address substitution is used to intercept the function. It is done manually via ROM editor. Setting Boost Target Hack (and other '... Hacks') to Enable changes calling address of ROM calc table function to address of hooked functions defined in `calc_hooked.c` file.

Lookup table is used to simplify the code.

## Table of contents

[Project layout](./Project-layout)

[Build process](./Build-process)