Contains all data types definitions used in 2Boost code except for [`uint16`](./macros.h#uint16) and [`uint8`](./macros.h#uint8) which are defined in [`macros.h`](./macros.h) as macros.

### Macros

#### `generic_lut_t`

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

#### `table_2d_noconv_t`

Struct that defines pointer structure to 2D table. Data will be returned as is by calling [`calc_2d_float_to_float`](./global_vars.c#calc_2d_float_to_float_t-calc_2d_float_to_float), `calc_2d_uint8_to_uint8` (not implemented) or `calc_2d_uint16_to_uint16` (not implemented) functions.

| Struct field | Descripton|
|---|---|
| `uint16 x_len` | X axis elements count |
| `uint16 data_type` | Data type.<br>Must equals to `0` |
| `void *x_axis_ptr` | Pointer to X axis array of float |
| `void *data_ptr` | Pointer to data array of `float`, `uint8` or `uint16` |

#### `table_2d_uint_t`

Struct that defines pointer structure to 2D table. Data will be converted to float at runtime by calling [`calc_2d_uint_to_float`](./global_vars.c#calc_2d_uint_to_float_t-calc_2d_uint_to_float) function.

| Struct field | Descripton|
|---|---|
| `uint16 x_len` | X axis elements count |
| `uint16 data_type` | Data type.<br>`0x800` for `uint16`, `0x400` for `uint8` |
| `void *x_axis_ptr` | Pointer to X axis array of float |
| `void *data_ptr` | Pointer to data array.<br>Array type must correspond to the value of `data_type` field |
| `float multiplier` | Data cell is multiplied by this number and then ... |
| `float offset` | ... added with this number |

#### `table_3d_uint_t`

Struct that defines pointer structure to 3D table. Data will be converted to float at runtime by calling [`calc_3d_uint_to_float`](./global_vars.c#calc_3d_uint_to_float_t-calc_3d_uint_to_float) function.

| Struct field | Descripton|
|---|---|
| `uint16 x_len` | X axis elements count |
| `uint16 y_len` | Y axis elements count |
| `uint16 data_type` | Data type.<br>`0x8000000` for `uint16`, `0x4000000` for `uint8` |
| `void *x_axis_ptr` | Pointer to X axis array of float |
| `void *y_axis_ptr` | Pointer to Y axis array of float |
| `void *data_ptr` | Pointer to data array.<br>Array type must correspond to the value of `data_type` field |
| `float multiplier` | Data cell is multiplied by this number and then ... |
| `float offset` | ... added with this number |

