### Introduction

There are two major types of ROMs for SH7055/SH7058 based ECUs that differs significantly - earlier (found on Forester S11 and Legacy B13) and later (found on Forester S13, Legacy B14, Impreza G12/G22). One of the differences is the way that ROM stores and processes cruise state variable. In earlier ROMs a bit in variable is set when cruise control is disabled and cleared when enabled. In later ROMs variable equals 1 when cruise enabled and 0 when it's disabled. That's why different code should be used for these ROMs. This is controlled by defining corresponding symbols different for earlier and later ROMs.

### Preparation

Disassemble ROM. Then mark up ROM, for examle with XmlToIdc.exe

### Creating header file for earlier ROM

Create `include\YOUR-CALID.h`

Define `CALID` symbol, it's needed by version string.

In ROM find `Table_Target_Boost` address, define `ORIG_TABLE_TARGET_BOOST_ADRESS` symbol.

Find address for calc 3D table function and 2Boost entry point address:

* Jump to Table_Target_Boost address

* Jump to xref to Table_Target_Boost address, you should see something like that:

<pre>
ROM:00017D90                 mov.l   #loc_2150, r14            <-- Calc 3D table function address
ROM:00017D92                 bf/s    loc_17DB0
ROM:00017D94                 nop
ROM:00017D96                 fmov    fr14, fr5
ROM:00017D98                 mov.l   #word_84334, r4
ROM:00017D9A                 jsr     @r14 ; loc_2150           <-- Calc 3D table function call
ROM:00017D9C                 fmov    fr15, fr4
ROM:00017D9E                 fmov    fr14, fr5
ROM:00017DA0                 mov.l   #Table_Target_Boost, r4   <b><u><-- You jumped here</u></b>
ROM:00017DA2                 fmov.s  fr0, @r13
ROM:00017DA4                 jsr     @r14 ; loc_2150           <-- Calc 3D table function call
</pre>

* Go to line `mov.l   #loc_????, r14` and then jump to data xref from. You should see something like this:

```
ROM:00017F8C off_17F8C:      .data.l loc_2150        ; DATA XREF: sub_17D42+4E
```

Mod enable switch address is `0x00017F8C`, write it down - you'll need it later for making XML definitions file.

Calc 3D function address is `0x00002150`, define `ORIG_CALC_3D_FUNCTION_ADDRESS` symbol.