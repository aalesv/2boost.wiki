This file contains entry points for 2Boost mod. This is done for better compatibility between 2Boost versions and between compiler vesrions.

#### float calc_3d_uint_to_float_entry_point (const float x, const float y, const table_3d_uint_t *tablePointer)

This is the entry point for Calc 3D routine. The only thing it does is to call [`calc_3d_uint_to_float_hooked`](./calc_hooked.c#float-calc_3d_uint_to_float_hookedconst-float-x-const-float-y-const-table_3d_uint_t-tablepointer) function.

#### float calc_2d_uint_to_float_entry_point (const float x, const table_2d_uint_t *tablePointer)

This is the entry point for Calc 2D routine. The only thing it does is to call [`calc_2d_uint_to_float_hooked`](./calc_hooked.c#float-calc_2d_uint_to_float_hookedconst-float-x-const-table_2d_uint_t-tablepointer) function.

#### float massAirflow_entry_point (float mafVoltage, const table_2d_noconv_t *tablePointerMAF)

This is the entry point for Mass Airflow calculate routine. The only thing it does is to call [`massAirflow_hooked`](./speed_density.c#float-massairflow_hookedfloat-mafvoltage-const-table_2d_noconv_t-tablepointermaf) function.

#### `void celFlash_outer_entry_point (void)`

This is the entry point for CEL flash routine. The only thing it does is to call [`celTrigger_hooked`](./cel_flash.c#void-celtrigger_hookedvoid) function.