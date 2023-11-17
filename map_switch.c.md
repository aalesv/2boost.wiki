## map_switch.c

All functions related to map selection located here.

### `uint8 globalMapSwitch(void)`

If [`P_SI_DRVIE_STATE`](./CALID.h#p_cruise_state) symbol is undefined

| Return value | Meaning |
|---|---|
| 0 | ROM map |
| 1 | 2Boost map 1 |
| 2 | 2Boost map 2 |
| 3 | 2Boost Overtake map |

If [`P_SI_DRVIE_STATE`](./CALID.h#p_cruise_state) symbol is defined

| Return value | Meaning |
|---|---|
| 0 | ROM map |
| 1 | 2Boost Intelligent map |
| 2 | 2Boost Sport map |
| 3 | 2Boost Sport Sharp map |
| 4 | 2Boost Overtake map |

This function returns an 8-bit unsigned integer value representing the current state of the global map switch. It first calls the [`overtakeMapSwitch()`](./map_switch.c#uint8-overtakemapswitchvoid) function to obtain the current state of the overtake map switch. If the return value is greater than zero, the function exits and returns this value. If the return value is zero, the function then determines the source of the global map switch by calling the [`globalMapSwitchSource()`](./map_switch.c#uint8-globalmapswitchsource-void) function. Depending on the source, the function sets the return value accordingly:

* If source equals [`MAP_SWITCH_SOURCE_NONE`](./types.h#map_switch_source), return value sets to `0` (do not switch maps)

* If source equals [`MAP_SWITCH_SOURCE_CRUISE`](./types.h#map_switch_source), cruise on/off state used. Return value sets to [`cruiseStateEnabled() + 1`](./map_switch.c#uint8-cruisestateenabled-void)

* If source equals [`MAP_SWITCH_SOURCE_SI_DRIVE`](./types.h#map_switch_source), Si-Drive switch state used. Return value sets to [`siDriveState()`](./map_switch.c#uint8-sidrivestate-void)

* In any other case it is considered as misconfiguration and return value sets to `0` (do not switch maps)

Finally, the function sets the global map switch state in RAM and returns the calculated value. **This function is used as array index and can produce array overrun.**

### `uint8 overtakeMapConditionsMet(void)`

| Accelerator pedal \ Cruise Cansel switch | Off | On |
|---|---|---|
| **<= 25%** | 0 | 0 |
| **> 25%** | 0 | Result of [`overtakeMapNumber()`](./map_switch.c#uint8-overtakemapnumbervoid) function call |

If the cruise cancel switch is pressed and the accelerator pedal value is above a certain threshold, overtake conditions are met and this function returns 1. otherwise it return 0.

### `uint8 overtakeMapNumber(void)`

This function returns [`LUT_OVERTAKE_MAP_COLUMN_NUMBER`](./macros.h#lut_overtake_map_column_number) constant representing number of map that is an Overtake map.

### `uint8 overtakeMapSwitch(void)`

This function returns an 8-bit unsigned integer value representing the current state of the overtake map switch. It determines the source of the overtake map switch by checking the value of the [`CFG_OVERTAKE_BUTTON_SWITCH_SOURCE`](./global_vars.c#volatile-const-uint8-cfg_overtake_button_switch_source) constant. Depending on the source, the function may call the [`overtakeMapConditionsMet()`](./map_switch.c#uint8-overtakemapconditionsmetvoid) function to determine if overtake conditions are met. If the conditions are met, the function calls [`overtakeMapNumber()`](./map_switch.c#uint8-overtakemapnumbervoid) and returns a predefined column number. Otherwise, it returns zero.  **This function is used as array index and can produce array overrun.**

### `uint8 cruiseCancelPressed(void)`

This function returns an 8-bit unsigned integer value representing whether the cruise cancel switch is pressed. It checks the value of the [`P_CRUISE_CANCEL_SWITCH`](./CALID.h#p_cruise_cancel_switch) variable and returns 1 if the switch is on, and 0 otherwise.

### `uint8 brakePedalPressed(void)`

This function returns an 8-bit unsigned integer value representing whether the brake pedal is pressed. It checks the value of the [`P_BRAKE_PEDAL_SWITCH`](./CALID.h#p_brake_pedal_switch) variable and returns 1 if the pedal is pressed, and 0 otherwise.

### `uint8 cruiseStateEnabled (void)`

##### Later ROMs, [`P_CRUISE_STATE_MASK_CRUISE_ENABLED`](./CALID.h#p_cruise_state_mask_cruise_enabled) symbol is defined

This function returns an 8-bit unsigned integer value representing whether the cruise state is enabled. It checks the value of the [`P_CRUISE_STATE_MASK_CRUISE_ENABLED`](./CALID.h#p_cruise_state_mask_cruise_enabled) constant and determines if the cruise control is active by performing a bitwise AND operation with the [`P_CRUISE_STATE`](./CALID.h#p_cruise_state) variable. If the result is equal to [`P_CRUISE_STATE_MASK_CRUISE_ENABLED`](./CALID.h#p_cruise_state_mask_cruise_enabled), the function returns 1, indicating that the cruise control is enabled. If the result is 0, the function returns 0, indicating that the cruise control is not enabled. If the result is neither [`P_CRUISE_STATE_MASK_CRUISE_ENABLED`](./CALID.h#p_cruise_state_mask_cruise_enabled) nor 0, the function returns 0.

##### Earlier ROMs, [`P_CRUISE_STATE_MASK_CRUISE_DISABLED`](./CALID.h#p_cruise_state_mask_cruise_disabled) symbol is defined

This function returns an 8-bit unsigned integer value representing whether the cruise state is enabled. It checks the value of the [`P_CRUISE_STATE_MASK_CRUISE_DISABLED`](./CALID.h#p_cruise_state_mask_cruise_disabled) constant and determines if the cruise control is disabled by performing a bitwise AND operation with the [`P_CRUISE_STATE`](./CALID.h#p_cruise_state) variable. If the result is equal to [`P_CRUISE_STATE_MASK_CRUISE_DISABLED`](./CALID.h#p_cruise_state_mask_cruise_disabled), the function returns 0, indicating that the cruise control is disabled. If the result is 0, the function returns 1, indicating that the cruise control is enabled. If the result is neither [`P_CRUISE_STATE_MASK_CRUISE_DISABLED`](./CALID.h#p_cruise_state_mask_cruise_disabled) nor 0, the function returns 0.

### `uint8 siDriveState (void)`

| ROM Si-Drive State | Return value |
|---|---|
| 1 | SI_DRIVE_STATE_SPORT |
| 2 | SI_DRIVE_STATE_SPORT_SHARP |
| 3 | SI_DRIVE_STATE_INTELLIGENT |
| 8 | SI_DRIVE_STATE_SPORT_SHARP |
| 16 | SI_DRIVE_STATE_INTELLIGENT |
| Other | SI_DRIVE_STATE_NONE |

This function returns an 8-bit unsigned integer value representing the current state of the Si-Drive switch. It checks the value of the [`P_SI_DRVIE_STATE`](./CALID.h#p_cruise_state) variable and returns a predefined value depending on the state. If the value is `3` or `16`, the function returns [`SI_DRIVE_STATE_INTELLIGENT`](./types.h#si_drive_state). If the value is `1`, the function returns [`SI_DRIVE_STATE_SPORT`](./types.h#si_drive_state)(./types.h#si_drive_state). If the value is `2` or `8`, the function returns [`SI_DRIVE_STATE_SPORT_SHARP`](./types.h#si_drive_state). Otherwise, the function returns [`SI_DRIVE_STATE_NONE`](./types.h#si_drive_state).  **This function is used as array index and can produce array overrun.**

### `uint8 globalMapSwitchSource (void)`

This function returns [`CFG_OVERTAKE_BUTTON_SWITCH_SOURCE`](./global_vars.c#volatile-const-uint8-cfg_overtake_button_switch_source) constant representing how map switching is controlled. Currently Cruise Control switch and Si-Drive switch are supported.

<p align="right">
<sub><sup><font size="1">This page was created with help of ChatGPT</font></sup></sub>
</p>