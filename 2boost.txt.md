Linker script common to all Cal IDs.

First, entry point must be set with `ENTRY` directive. Entry point variable equals to the start address of unused space in ROM and is set for every target by specifying `ROM_HOLE` variable in `include\target\CALID.txt` file which is included during build process.

### Sections

Sections are described in order they actually appear. The arrangement of these sections came about historically. All section must be aligned at 0x4.

#### ROM_HOLE_ENTRY_POINTS

All entry point functions must be placed inside this section.

#### ROM_HOLE_DATA

All data must be placed inside this section.

#### ROM_HOLE_CODE

All regular function (and constants) must be placed inside this section. There is some limitations due to the feature of BRZ ROMs:

* This section must begins with the Speed Density calculation function
* This section must be aligned at 0x100 for BRZ ROM

#### ROM_HOLE_EXTERNAL_LIB

This sections is for code imported from service libs. It is shift functions at the moment.

#### ROM_HOLE_TESTS

All tests code and data must be placed inside this section.
