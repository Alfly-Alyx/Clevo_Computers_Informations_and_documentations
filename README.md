# Clevo Computers – Information and documentation

This repository is my way of sharing information with Clevo enthusiasts: what I have gathered and tested while upgrading and repairing modular Clevo laptops (MXM GPU, socketed desktop CPU).

Most notes are written in French. File and folder names are in English.

Modded BIOS and VBIOS files, and flashing tools, are in [Clevo_BIOS](https://github.com/Alfly-Alyx/Clevo_BIOS) and [Clevo_Vbios](https://github.com/Alfly-Alyx/Clevo_Vbios).

## Laptops covered

| Series | Models |
|---|---|
| P7xx (15" and 17") | P750ZM, P751ZM, P770ZM, P750DM, P751DM, P751DM2, P770DM, P775DM2, P775DM3, P751TM1, P775TM1 |
| P870 | P870DM, P870KM, P870TM |
| X170 | X170SM, X170KM (SubsystemIDs, keyboards, MXM cards) |

## By upgrade

### GPU (MXM)
- [Clevo_SubsystemID.txt](GPU_MXM/SubsystemID/Clevo_SubsystemID.txt): SubsystemID per laptop and GPU (P751, P775, P870, X170), GPU-Z screenshots
- [Part_numbers_P7xxDM_TM.txt](Models/P7xxDM_TM/Part_numbers_P7xxDM_TM.txt): MXM cards (GTX 1080, RTX 2070, 2070 Refresh, 2070 Super) with part numbers and prices, P7xx heatsink per GPU generation
- [GPU_MXM/Cooling](GPU_MXM/Cooling): MXM heatsinks, GTX 10 / RTX 20 stiffener to 3D print (STL), P870 heatsinks for 9, 10 and 30 series, RTX 40 MXM-A heatsink seller
- [RTX2080S_P870_power_issue.txt](GPU_MXM/RTX2080S_P870_power_issue.txt): why an RTX 2080 Super shuts down a P870 at full load (DrMOS), from ViktorV

### CPU
- [CPU_TDP_and_frequencies.txt](CPU/CPU_TDP_and_frequencies.txt): power limits and TAU tested on P751TM and P775TM, sustainable frequency per wattage (i7-7700, i7-9700, i9-9900), K vs non-K
- [Models/P870](Models/P870): CPU generations, GPU series and chipset supported by P870DM, KM and TM

### Screen
- [15_inch_panels.txt](Screens/15_inch_panels.txt): 15" panels with resolution, pins, refresh rate, gamut and G-Sync, compared for photo and gaming
- [Eurocom_Upgrade_LCD_chart.pdf](Screens/Eurocom_Upgrade_LCD_chart.pdf): Eurocom chart of compatible panels
- Screen cables: in [Part_numbers_P7xxDM_TM.txt](Models/P7xxDM_TM/Part_numbers_P7xxDM_TM.txt)

### BIOS, VBIOS and EC flashing
- [Chips_and_voltages.txt](BIOS_VBIOS_EC_Chips/Chips_and_voltages.txt): BIOS and EC chips of the P7xxTM, P870 and RTX 3080, their voltage, and SPI JEDEC IDs read by a CH341A. Some chips are 1.8 V and need an adapter.
- [BIOS_version_codes_by_OEM.txt](BIOS_VBIOS_EC_Chips/BIOS_version_codes_by_OEM.txt): BIOS version suffixes by reseller (Obsidian, Dsanke, PCSpecialist)
- [Shortcuts_and_recovery.txt](Models/P7xxDM_TM/Shortcuts_and_recovery.txt): CPU/GPU reset and BIOS recovery keys

### Spare parts and repair
- [Part_numbers_P7xxDM_TM.txt](Models/P7xxDM_TM/Part_numbers_P7xxDM_TM.txt): fans, batteries, keyboards, speakers, motherboard, plastics, drive caddies
- Service manuals (preface, introduction, disassembly, part list, schematics, BIOS), one folder per model: [P7xxDM_TM](Models/P7xxDM_TM/Service_Manuals), [P7xxZM](Models/P7xxZM/Service_Manuals), [P870](Models/P870/Service_Manuals)
- [Models/P7xxDM_TM/Manuals](Models/P7xxDM_TM/Manuals): P7xxTM1 user manual, P775TM service manual (XMG edition)
- Annotated motherboard and French keyboard labels: [Models/P7xxDM_TM](Models/P7xxDM_TM)

## Software and drivers
- [Software/Community_Windows](Software/Community_Windows): ClevoFanControl, ClevoRGBControl, ClevoLEDKeyboardControl, LED Manager
- [Software/Obsidian](Software/Obsidian): Obsidian tools (their activation server is offline)
- [#.Realtek_Audio_Drivers](%23.Realtek_Audio_Drivers): Realtek audio drivers, with [the versions matching each laptop](%23.Realtek_Audio_Drivers/Clevo_audio_driver_versions.txt)

## Downloading

Install [Git LFS](https://git-lfs.com) before cloning: two Realtek installers are stored with it. The full checkout is about 3.9 GB, mostly Realtek drivers. To get the documentation only:

```
git clone --filter=blob:none --sparse https://github.com/Alfly-Alyx/Clevo_Computers_Informations_and_documentations
cd Clevo_Computers_Informations_and_documentations
git sparse-checkout set Models GPU_MXM Screens CPU BIOS_VBIOS_EC_Chips
```

## Warning

Some values are unconfirmed and marked with "?" or "à vérifier". Flashing a BIOS, VBIOS or EC can brick the laptop: check the chip voltage before connecting a programmer.

Feel free to open a pull request and add anything that could be useful.
