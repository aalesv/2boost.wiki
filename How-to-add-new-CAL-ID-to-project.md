This manual assumes that you are familiar with ROM disassembly, RomRaider definitions editing etc.

### Introduction

There are two major types of ROMs for SH7055/SH7058 based ECUs that differs significantly - earlier (found on Forester S11 and Legacy B13) and later (found on Forester S13, Legacy B14, Impreza G12/G22). One of the differences is the way that ROM stores and processes cruise state variable. In earlier ROMs a bit in variable is set when cruise control is disabled and cleared when enabled. In later ROMs variable equals 1 when cruise enabled and 0 when it's disabled. That's why different code should be used for these ROMs. This is controlled by defining corresponding symbols different for earlier and later ROMs.

### Preparation

Disassemble ROM. Then mark up ROM, for examle with XmlToIdc.exe

### Creating header file for earlier ROM

Create `include\YOUR-CALID.h`

Define `CALID` symbol, it's needed by version string.

In ROM find `Table_Target_Boost` address, define `ORIG_TABLE_TARGET_BOOST_ADRESS` symbol.

Find address for calc 3D table function and 2Boost mod enable switch address:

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

Now find address for cruise control on/off variable:

* Go to `SsmGet_Switches_63_64_65_66_67_132_68_133` function address. You should see something like this:

<pre>
ROM:0004ECE2 SsmGet_Switches_63_64_65_66_67_132_68_133:
ROM:0004ECE2                                         ; DATA XREF: ROM:PtrSsmGet_Switches_63_64_65_66_67_132_68_133
ROM:0004ECE2                 sts.l   pr, @-r15              <b><u><-- You jumped here</u></b>
ROM:0004ECE4                 mov.l   #sub_254C8, r3
ROM:0004ECE6                 add     #unk_FFFFFFE4, r15
ROM:0004ECE8                 jsr     @r3 ; sub_254C8
ROM:0004ECEA                 nop
ROM:0004ECEC                 mov.l   #sub_1A00C, r3
ROM:0004ECEE                 mov     r15, r1
ROM:0004ECF0                 add     #h'14, r1
ROM:0004ECF2                 jsr     @r3 ; sub_1A00C        <-- You need this sub
</pre>

* Jump to the second `jsr` call, in this case to `sub_1A00C`. You should see something like this:

<pre>
ROM:0001A00C sub_1A00C:                              ; CODE XREF: ROM:0004ECF2
ROM:0001A00C                                         ; sub_58E74+E
ROM:0001A00C                 mov.l   #unk_FFFF6508, r0   <b><u><-- You jumped here</b></u>
ROM:0001A00E                 mov.b   @r0, r0
ROM:0001A010                 tst     #h'10, r0
ROM:0001A012                 movt    r0
ROM:0001A014                 add     #-1, r0
ROM:0001A016                 neg     r0, r0
ROM:0001A018                 cmp/eq  #1, r0
ROM:0001A01A                 movt    r0
ROM:0001A01C                 rts
ROM:0001A01E                 nop
</pre>

This address `0xFFFF6508` is an address for cruise buttons flag - in contains information which of cruise buttons are pressed or unpressed. Jump to this address. Then jump to the first xref to this address. Go to the start of the subroutine. Jump to the first xref to this subroutine. You should see something like this:

<pre>
ROM:000195C0                 sts.l   pr, @-r15
ROM:000195C2                 bsr     sub_1965A   <b><u><-- You jumped here</u></b>
ROM:000195C4                 nop
ROM:000195C6                 bsr     sub_19866
ROM:000195C8                 nop
ROM:000195CA                 bsr     sub_198C4
ROM:000195CC                 nop
ROM:000195CE                 bra     loc_199EC  <-- You need this call
ROM:000195D0                 lds.l   @r15+, pr
</pre>

* Jump to the last call address. You should see something like this:

<pre>
ROM:000199EC loc_199EC:                              ; CODE XREF: sub_195C0+E
ROM:000199EC                 sts.l   pr, @-r15              <b><u><-- You jumped here</u></b>
ROM:000199EE                 add     #unk_FFFFFFF4, r15
ROM:000199F0                 mov.l   #unk_FFFF7E20, r3
ROM:000199F2                 mov.b   @r3, r0
ROM:000199F4                 mov.l   #sub_27FA4, r2
ROM:000199F6                 jsr     @r2 ; sub_27FA4
ROM:000199F8                 mov.b   r0, @(h'14+var_10,r15)
ROM:000199FA                 mov.l   #sub_27F8C, r3
ROM:000199FC                 jsr     @r3 ; sub_27F8C
ROM:000199FE                 mov.b   r0, @(h'14+var_C,r15)
ROM:00019A00                 mov.b   r0, @r15
ROM:00019A02                 mov.l   #unk_FFFF650C, r6
ROM:00019A04                 mov.l   #unk_FFFF6508, r5       <-- Cruise buttons flag
ROM:00019A06                 mov.l   #unk_FFFF6509, r4
ROM:00019A08                 mov.l   #unk_FFFF650A, r0
ROM:00019A0A                 mov.b   @r0, r0
ROM:00019A0C                 and     #1, r0
ROM:00019A0E                 extu.b  r0, r0
ROM:00019A10                 tst     r0, r0
ROM:00019A12                 bf/s    loc_19A24
ROM:00019A14                 nop
ROM:00019A16                 mov.b   @r4, r0
ROM:00019A18                 and     #h'FD, r0
ROM:00019A1A                 mov.b   r0, @r4
ROM:00019A1C                 mov.b   @r5, r0
ROM:00019A1E                 and     #h'BF, r0
ROM:00019A20                 bra     loc_19B14
ROM:00019A22                 mov.b   r0, @r5
ROM:00019A24 ; ---------------------------------------------------------------------------
ROM:00019A24
ROM:00019A24 loc_19A24:                              ; CODE XREF: sub_195C0+452
ROM:00019A24                 mov.l   #unk_FFFF6662, r7        <-- Cruise system on/off flag, you need this address
</pre>

Note that for SH7055 this subroutine may slightly differ. So, the address for cruise system on/off flag in this example is `0xFFFF6662`. In header file define `P_CRUISE_STATE_ADDRESS` symbol.

Now you need to define ROM_HOLE symbol for ROM hole address (unused space in ROM) and RAM_HOLE symbol for RAM hole address (unused space in RAM). You need to examine dissassembled ROM and find ROM and RAM regions without xrefs to them. Keep in mind that 2Boost mod takes about 1Kb. Also keep in mind that SH7055 CPU has less RAM and ROM than SH7058.

Earlier ROMs set a bit when criuse is disabled and clear it when cruise is enabled so use this definition

`#define P_CRUISE_STATE_MASK_CRUISE_DISABLED ((unsigned char)8)`