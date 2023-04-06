Contains all data types definitions used in 2Boost code except for `uint16` and `uint8` which are defined in `macros.h` as macros.

### Macros

#### generic_lut_t

Macro used to type casting when calling [`performLutLookup`](./calc_hooked.c#static-int-performlutlookupconst-int-lutlut_column_count-int-lutrowcount-int-elementtofind) function. Its primary goal is to eliminate compile time warning.

### Enums

#### `MAF_SD_BLENDING`

Describes whether the values of the mass airflow calculated by MAF sensor and Speed Density are blended or not.

#### `MAP_SWITCH_SOURCE`

Describes how map sets are switched. Currently Cruise on/off button and Si-Drive switch are suppported.

#### `OVERTAKE_BUTTON_SOURCE`

Describes overtake button. Currently Cruise Cancel button is supported

#### `SI_DRIVE_STATE`

Si-Drive state - none (in case of Si-Drive error), Intelligent, Sport, Sport Sharp

### Structs

#### `debug_variables_t`

Used to define a debug variable.

#### `table_2d_uint_t`

Struct that defines pointer structure to 2D table.