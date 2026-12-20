# Clevo – Information and documentation

*[Version française](README.fr.md)*

Reference material for modding and repairing modular Clevo laptops, with MXM GPUs and socketed CPUs. Most of the content was collected from the web (forums, ManualsLib, resellers) and is kept here so it does not disappear. File names are in English. The `.txt` notes are mostly in French, a few in English.

Modded BIOS and VBIOS files, and flashing tools, are in the [Clevo_BIOS](https://github.com/Alfly-Alyx/Clevo_BIOS) and [Clevo_Vbios](https://github.com/Alfly-Alyx/Clevo_Vbios) repositories.

## Covered models

| Series | Models | Content |
|---|---|---|
| P7xxDM/TM | P750DM, P751DM2, P770DM, P775DM2, P751TM, P775TM | Service manuals, user manual, part numbers, photos, shortcuts |
| P7xxZM | P750ZM, P770ZM | Service manuals |
| P870 | P870DM, P870KM, P870TM | Service manuals (DM, KM), CPU/GPU/chipset compatibility, photos |

## I'm looking for…

| Need | File |
|---|---|
| Part number of a fan, battery, keyboard or heatsink | [Part_numbers_P7xxDM_TM.txt](Models/P7xxDM_TM/Part_numbers_P7xxDM_TM.txt) |
| Which CPUs and GPUs a P870 accepts | [Models/P870/Compatibility_P870*.txt](Models/P870) |
| A compatible screen panel | [15_inch_panels.txt](Screens/15_inch_panels.txt), [Eurocom_Upgrade_LCD_chart.pdf](Screens/Eurocom_Upgrade_LCD_chart.pdf) |
| The BIOS chip to flash and its voltage | [Chips_and_voltages.txt](BIOS_VBIOS_EC_Chips/Chips_and_voltages.txt) |
| The Clevo SubsystemID of an MXM card | [Clevo_SubsystemID.txt](GPU_MXM/SubsystemID/Clevo_SubsystemID.txt) |
| An MXM heatsink, or the stiffener to 3D print | [GPU_MXM/Cooling](GPU_MXM/Cooling) |
| The right Realtek audio driver version | [Clevo_audio_driver_versions.txt](%23.Realtek_Audio_Drivers/Clevo_audio_driver_versions.txt) |
| CPU or GPU reset, recovery mode | [Shortcuts_and_recovery.txt](Models/P7xxDM_TM/Shortcuts_and_recovery.txt) |

## Layout

```
Models/
  P7xxDM_TM/
    Manuals/                 User manual P7xxTM1 V17.3, service manual P775TM (XMG edition, 2017)
    Service_Manuals/         P750DM, P770DM, P775DM2, P775TM, split by topic
    Photos/                  Inside the laptop
    Part_numbers_P7xxDM_TM.txt  Fans, batteries, screens, keyboards, heatsinks, MXM cards
    Shortcuts_and_recovery.txt  CPU/GPU reset, recovery mode
    Motherboard_annotated.png, Keyboard_label_FR*.png
  P7xxZM/
    Service_Manuals/         P750ZM, P770ZM
  P870/
    Service_Manuals/         P870DM, P870KM
    Photos/                  P870 DM, KM, TM
    Compatibility_P870*.txt  Supported CPU, GPU and chipset (DM, KM, TM)
CPU/                         TDP, frequencies and tested settings (P751TM, P775TM)
GPU_MXM/
  Cooling/                   MXM heatsinks, GTX10/RTX20 stiffener (STL), P870 mounts by GPU series
  SubsystemID/               Clevo SubsystemIDs of MXM cards, GPU-Z screenshots
  Photos/
  RTX2080S_P870_power_issue.txt  RTX 2080 Super shutdowns in the P870 (DrMOS)
Screens/                     15" panels, Eurocom chart of compatible screens
BIOS_VBIOS_EC_Chips/         SPI chip references and voltages, BIOS version codes by reseller
Software/
  Community_Windows/         ClevoFanControl, ClevoRGBControl, ClevoLEDKeyboardControl, LED Manager
  Obsidian/                  Obsidian software (activation server is offline)
#.Realtek_Audio_Drivers/     Realtek audio drivers, one folder per version
```

Each service manual is split into 6 files named `Model-Topic.pdf`: Preface, Introduction, Disassembly, Part_List, Schematics, BIOS. The schematics are therefore in `Model-Schematics.pdf`.

## Downloading

The repository is about 3.9 GB, including 3.3 GB of Realtek drivers and 390 MB of software.

Two Realtek installers (`8186.exe`, `R283.exe`) are stored with [Git LFS](https://git-lfs.com). Without Git LFS, these two files are only small pointer files. Install it before cloning:

```
git lfs install
git clone https://github.com/Alfly-Alyx/Clevo_Computers_Informations_and_documentations
```

To get only the documentation, without the drivers and software:

```
git clone --filter=blob:none --sparse https://github.com/Alfly-Alyx/Clevo_Computers_Informations_and_documentations
cd Clevo_Computers_Informations_and_documentations
git sparse-checkout set Models GPU_MXM Screens CPU BIOS_VBIOS_EC_Chips
```

For a single file, GitHub's "Download raw file" button is enough.

## Disclaimer

This information comes from various sources and is not all verified. Files that contain guesses say so (for example the BIOS version suffixes). Flashing a BIOS, VBIOS or EC, or swapping the CPU or GPU, can leave the laptop unusable. Check the chip voltage before connecting a programmer: some chips run at 1.8 V.

This repository is not affiliated with Clevo or with the resellers mentioned. Manuals and software remain the property of their authors.

## Sources and credits

Service manuals: ManualsLib and XMG. Screen chart: Eurocom. Community information: ViktorV (RTX 2080 Super in the P870), MrFoxRox (BIOS version codes), Cicichen (RTX 40 MXM heatsinks). The tools in `Software/Community_Windows` belong to their respective authors.

## Contributing

Pull requests are welcome: part numbers, disassembly photos, tested compatibility, missing manuals. A few conventions:

- file and folder names in English, without spaces where possible;
- one note per topic, as a `.txt` file, stating the source and what was or was not tested;
- a service manual goes in `Models/<Series>/Service_Manuals/<Model>/`, split into the 6 topics above.
