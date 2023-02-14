### Install definitions

Install 2Boost RomRaider definitions:

* Copy `RR_2BOOST.xml` from `xml\` folder of 2Boost sources to folder with your RomRaider definitions

* Open RomRaider definition manager, add `RR_2BOOST.xml` to your definitions list and place it the topmost

### Tune

Open 2Boost patched ROM with RomRaider. If it prompts for checksum correction, agree.

All tables specific to 2Boost mod are located in groups which names start with 2Boost.

* `2Boost settings` group contains global 2Boost settings. 

`Map Switch Input` table controls how one switch maps.

If ROM does not have Si-Drive, when `Disabled` selected, 2Boost maps not used. When `Cruise On/Off` selected, 2Boost map 1 used when cruise is off, map 2 used when cruise is on.

If ROM has Si-Drive support, when `Disabled` selected, 2Boost maps not used. When `Cruise On/Off` selected, 2Boost `SI-Drive Intelligent` map used when cruise is off, `SI-Drive Sport` map used when cruise is on. When `SI-Drive Switch` selected, 2Boost map used according to selected SI-Drive mode - Intelligent, Sport or Sport Sharp

* `2Boost - Boost Control - Target` group contains boost control settings and tables

`Boost Target Hack` table is responsible for enabling / disabling 2Boost Boost Target hack.

`Target Boost map` tables control boost in different modes as described above. Tune them same way as you tune `Target Boost` table.