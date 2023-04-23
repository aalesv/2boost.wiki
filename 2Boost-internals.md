## 2Boost flowchart

```mermaid
flowchart TB

 ROMstart[ROM] --Calc 2D/3D table function call--> EntryPoint
 ROMstart --> Calc_ROM_MAF[ROM Calculate mass airflow function]
 Calc_ROM_MAF --> EntryPoint

 subgraph 2Boost
  %%direction TB
  map_switch.c <--Get map number--> SelMap
  subgraph 2boost.c
   %%direction TB
   EntryPoint[EntryPoint]
  end
  2boost.c --> calc_hooked.c
  2boost.c --> speed_density.c
  subgraph calc_hooked.c
   %%direction TB
   LUT[Do table lookup] --> SelMap[Select map]
   SelMap --> Calc[Calculate map value]
  end
  subgraph speed_density.c
   %%direction TB
   CalcMAF[Calculate mass airflow]
  end
 end

 Calc --> ROMend[ROM]
 CalcMAF --> ROMend[ROM]
```

## General information

The code works as follows - it intercepts ROM table calculate functions, determines state of cruise or Si-Drive switches ([`CFG_GLOBAL_MAP_SWITCH_SOURCE`](./global_vars.c#volatile-const-uint8-cfg_global_map_switch_source) variable controls what is used for map switching). Based on this state, it selects which 2Boost table to use instead of original table and then calls ROM table calc function.

Since [`calc_2d_uint_to_float_hooked`](./calc_hooked.c#float-calc_2d_uint_to_float_hookedconst-float-x-const-table_2d_uint_t-tablepointer) and [`calc_3d_uint_to_float_hooked`](./calc_hooked.c#float-calc_3d_uint_to_float_hookedconst-float-x-const-float-y-const-table_3d_uint_t-tablepointer) functions are actually a main loop, you need to define at least one 2D/3D table for it to work correctly.

Airflow calculation routine is intercepted separately and substituted to Speed Density algorithm.

Address substitution is used to intercept ROM functions. It is done manually via ROM editor. Setting Boost Target Hack (and other '... Hacks' including Speed Density) to Enable changes calling address of ROM calc table function to address of hooked functions defined in [`calc_hooked.c`](./calc_hooked.c) file ([`speed_density.c`](./speed_density.c) in case of airflow function).

Lookup table is used to simplify the code.

## Table of contents

[Project layout](./Project-layout)

[Build process](./Build-process)

[Source code documentation](./Source-code-documentation)