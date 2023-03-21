## 2Boost flowchart

```mermaid
flowchart TD
 %% Regular chart
 ROMstart[ROM] --Calc 2D/3D table function call--> calc_hooked.c
 calc_hooked.c <--Get map number--> map_switch.c
 %%map_switch.c <-. Get RAM variables .-> RAM
 calc_hooked.c --> ROMend

 %% Mass airflow + Speed Density chart
 ROMstart --> Calc_MAF[ROM Calculate mass airflow function]
 Calc_MAF --> speed_density.c
 %%speed_density.c <-. Get RAM variables .-> RAM
 speed_density.c --> ROMend[ROM]
```

## Source files

[calc_hooked.c](./calc_hooked.c)

[global_vars.c](./global_vars.c)

[map_switch.c](./map_switch.c)