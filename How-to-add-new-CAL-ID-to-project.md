### Introduction

There are two major types of ROMs for SH7055/SH7058 based ECUs that differs significantly - earlier (found on Forester S11 and Legacy B13) and later (found on Forester S13, Legacy B14, Impreza G12/G22). One of the differences is the way that ROM stores and processes cruise state variable. In earlier ROMs a bit in variable is set when cruise control is disabled and cleared when enabled. In later ROMs variable equals 1 when cruise enabled and 0 when it's disabled. That's why different code should be used for these ROMs. This is controlled by defining corresponding symbols different for earlier and later ROMs.

### Creating header file for earlier ROM

Create .h file in `include\` dir and name it by ROM CAL ID, for example `include\A8DH100P.h`

Define CAL ID symbol, it's needed by version string, for example:

`#define CALID "AZ1G900P"`