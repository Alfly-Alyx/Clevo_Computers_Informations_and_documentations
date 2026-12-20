# Clevo Computers – Informations et documentations

**[English](#english)** | **[Français](#français)**

## English

This repository is my way of sharing information with Clevo enthusiasts: what I have gathered and tested while upgrading and repairing modular Clevo laptops (MXM GPU, socketed desktop CPU). The notes themselves are written in French; file and folder names are in English.

Modified BIOS and VBIOS files, and the flashing tools, are in [Clevo_BIOS](https://github.com/Alfly-Alyx/Clevo_BIOS) and [Clevo_Vbios](https://github.com/Alfly-Alyx/Clevo_Vbios).

### Laptops covered

| Series | Models |
|---|---|
| P7xx (15" and 17") | P750ZM, P751ZM, P770ZM, P750DM, P751DM, P751DM2, P770DM, P775DM2, P775DM3, P751TM1, P775TM1 |
| P870 | P870DM, P870KM, P870TM |
| X170 | X170SM, X170KM (SubsystemID, keyboards, MXM cards) |

### By upgrade

#### GPU (MXM)
- [Clevo_SubsystemID.txt](GPU_MXM/SubsystemID/Clevo_SubsystemID.txt): SubsystemID per laptop and per GPU (P751, P775, P870, X170), GPU-Z screenshots
- [Part_numbers_P7xxDM_TM.txt](Models/P7xxDM_TM/Part_numbers_P7xxDM_TM.txt): MXM cards (GTX 1080, RTX 2070, 2070 Refresh, 2070 Super) with part numbers and prices, P7xx heatsink by GPU generation
- [GPU_MXM/Cooling](GPU_MXM/Cooling): MXM heatsinks, 3D-printable GTX 10 / RTX 20 stiffener (STL), P870 heatsinks for the 9, 10 and 30 series, seller of RTX 40 MXM-A heatsinks
- [RTX2080S_P870_power_issue.txt](GPU_MXM/RTX2080S_P870_power_issue.txt): why an RTX 2080 Super shuts a P870 down under full load (DrMOS), according to ViktorV

#### CPU
- [CPU_TDP_and_frequencies.txt](CPU/CPU_TDP_and_frequencies.txt): power limits and TAU tested on P751TM and P775TM, sustained frequency by power (i7-7700, i7-9700, i9-9900), K vs non-K
- [Models/P870](Models/P870): CPU generations, GPU series and chipset of the P870DM, KM and TM

#### Screen
- [15_inch_panels.txt](Screens/15_inch_panels.txt): 15" panels with resolution, pin count, refresh rate, gamut and G-Sync, compared for photo work and gaming
- [Eurocom_Upgrade_LCD_chart.pdf](Screens/Eurocom_Upgrade_LCD_chart.pdf): Eurocom chart of compatible panels
- Screen cables: in [Part_numbers_P7xxDM_TM.txt](Models/P7xxDM_TM/Part_numbers_P7xxDM_TM.txt)

#### Flashing BIOS, VBIOS and EC
- [Chips_and_voltages.txt](BIOS_VBIOS_EC_Chips/Chips_and_voltages.txt): BIOS and EC chips of the P7xxTM, P870 and RTX 3080, their voltage, and JEDEC IDs read with a CH341A. Some chips run at 1.8 V and need an adapter.
- [BIOS_version_codes_by_OEM.txt](BIOS_VBIOS_EC_Chips/BIOS_version_codes_by_OEM.txt): BIOS version suffixes by reseller (Obsidian, Dsanke, PCSpecialist)
- [Shortcuts_and_recovery.txt](Models/P7xxDM_TM/Shortcuts_and_recovery.txt): CPU/GPU reset and BIOS recovery key combinations

#### Spare parts and repair
- [Part_numbers_P7xxDM_TM.txt](Models/P7xxDM_TM/Part_numbers_P7xxDM_TM.txt): fans, batteries, keyboards, speakers, motherboard, plastics, drive brackets
- Service manuals (preface, introduction, disassembly, part list, schematics, BIOS), one folder per model: [P7xxDM_TM](Models/P7xxDM_TM/Service_Manuals), [P7xxZM](Models/P7xxZM/Service_Manuals), [P870](Models/P870/Service_Manuals)
- [Models/P7xxDM_TM/Manuals](Models/P7xxDM_TM/Manuals): P7xxTM1 user manual, P775TM service manual (XMG edition)
- Annotated motherboard and French keyboard labels: [Models/P7xxDM_TM](Models/P7xxDM_TM)

### Software and drivers
- [Software/Community_Windows](Software/Community_Windows): ClevoFanControl, ClevoRGBControl, ClevoLEDKeyboardControl, LED Manager
- [Software/Obsidian](Software/Obsidian): Obsidian tools (their activation server is offline)
- [#.Realtek_Audio_Drivers](%23.Realtek_Audio_Drivers): Realtek audio drivers, with [the versions matching each laptop](%23.Realtek_Audio_Drivers/Clevo_audio_driver_versions.txt)

### Download

Install [Git LFS](https://git-lfs.com) before cloning: two Realtek installers are stored with it. The full repository is about 3.9 GB, mostly because of the Realtek drivers. To get only the documentation:

```
git clone --filter=blob:none --sparse https://github.com/Alfly-Alyx/Clevo_Computers_Informations_and_documentations
cd Clevo_Computers_Informations_and_documentations
git sparse-checkout set Models GPU_MXM Screens CPU BIOS_VBIOS_EC_Chips
```

### Warning

Some values are not confirmed: they are marked "?" or "à vérifier" (to be checked). Flashing a BIOS, VBIOS or EC can brick the laptop: check the chip voltage before connecting a programmer.

Feel free to open a pull request to add anything useful.

[↑ Back to top](#clevo-computers--informations-et-documentations)

---

## Français

Ce dépôt est ma façon de partager des informations avec les passionnés de Clevo : ce que j'ai rassemblé et testé en améliorant et en réparant des portables Clevo modulaires (GPU MXM, CPU de bureau sur socket). Les notes sont rédigées en français ; les noms de fichiers et de dossiers sont en anglais.

Les BIOS et VBIOS modifiés, ainsi que les outils de flash, sont dans [Clevo_BIOS](https://github.com/Alfly-Alyx/Clevo_BIOS) et [Clevo_Vbios](https://github.com/Alfly-Alyx/Clevo_Vbios).

### Portables concernés

| Série | Modèles |
|---|---|
| P7xx (15" et 17") | P750ZM, P751ZM, P770ZM, P750DM, P751DM, P751DM2, P770DM, P775DM2, P775DM3, P751TM1, P775TM1 |
| P870 | P870DM, P870KM, P870TM |
| X170 | X170SM, X170KM (SubsystemID, claviers, cartes MXM) |

### Par amélioration

#### GPU (MXM)
- [Clevo_SubsystemID.txt](GPU_MXM/SubsystemID/Clevo_SubsystemID.txt) : SubsystemID par portable et par GPU (P751, P775, P870, X170), captures GPU-Z
- [Part_numbers_P7xxDM_TM.txt](Models/P7xxDM_TM/Part_numbers_P7xxDM_TM.txt) : cartes MXM (GTX 1080, RTX 2070, 2070 Refresh, 2070 Super) avec références et prix, radiateur P7xx selon la génération de GPU
- [GPU_MXM/Cooling](GPU_MXM/Cooling) : radiateurs MXM, rigidificateur GTX 10 / RTX 20 à imprimer en 3D (STL), radiateurs P870 pour les séries 9, 10 et 30, vendeur de radiateurs MXM-A RTX 40
- [RTX2080S_P870_power_issue.txt](GPU_MXM/RTX2080S_P870_power_issue.txt) : pourquoi une RTX 2080 Super éteint un P870 à pleine charge (DrMOS), d'après ViktorV

#### CPU
- [CPU_TDP_and_frequencies.txt](CPU/CPU_TDP_and_frequencies.txt) : limites de puissance et TAU testés sur P751TM et P775TM, fréquence tenue selon la puissance (i7-7700, i7-9700, i9-9900), K contre non-K
- [Models/P870](Models/P870) : générations de CPU, séries de GPU et chipset des P870DM, KM et TM

#### Écran
- [15_inch_panels.txt](Screens/15_inch_panels.txt) : dalles 15" avec définition, nombre de broches, fréquence, gamut et G-Sync, comparées pour la photo et le jeu
- [Eurocom_Upgrade_LCD_chart.pdf](Screens/Eurocom_Upgrade_LCD_chart.pdf) : tableau Eurocom des dalles compatibles
- Nappes d'écran : dans [Part_numbers_P7xxDM_TM.txt](Models/P7xxDM_TM/Part_numbers_P7xxDM_TM.txt)

#### Flash du BIOS, du VBIOS et de l'EC
- [Chips_and_voltages.txt](BIOS_VBIOS_EC_Chips/Chips_and_voltages.txt) : puces BIOS et EC des P7xxTM, P870 et RTX 3080, leur tension, et ID JEDEC lus au CH341A. Certaines puces sont en 1,8 V et demandent un adaptateur.
- [BIOS_version_codes_by_OEM.txt](BIOS_VBIOS_EC_Chips/BIOS_version_codes_by_OEM.txt) : suffixes de version BIOS par revendeur (Obsidian, Dsanke, PCSpecialist)
- [Shortcuts_and_recovery.txt](Models/P7xxDM_TM/Shortcuts_and_recovery.txt) : réinitialisation CPU/GPU et touches de recovery BIOS

#### Pièces détachées et réparation
- [Part_numbers_P7xxDM_TM.txt](Models/P7xxDM_TM/Part_numbers_P7xxDM_TM.txt) : ventilateurs, batteries, claviers, haut-parleurs, carte mère, plasturgie, supports de disque
- Manuels de service (préface, introduction, démontage, liste de pièces, schémas, BIOS), un dossier par modèle : [P7xxDM_TM](Models/P7xxDM_TM/Service_Manuals), [P7xxZM](Models/P7xxZM/Service_Manuals), [P870](Models/P870/Service_Manuals)
- [Models/P7xxDM_TM/Manuals](Models/P7xxDM_TM/Manuals) : manuel utilisateur P7xxTM1, manuel de service P775TM (édition XMG)
- Carte mère annotée et étiquettes de clavier FR : [Models/P7xxDM_TM](Models/P7xxDM_TM)

### Logiciels et pilotes
- [Software/Community_Windows](Software/Community_Windows) : ClevoFanControl, ClevoRGBControl, ClevoLEDKeyboardControl, LED Manager
- [Software/Obsidian](Software/Obsidian) : outils Obsidian (leur serveur d'activation est hors service)
- [#.Realtek_Audio_Drivers](%23.Realtek_Audio_Drivers) : pilotes audio Realtek, avec [les versions adaptées à chaque portable](%23.Realtek_Audio_Drivers/Clevo_audio_driver_versions.txt)

### Téléchargement

Installez [Git LFS](https://git-lfs.com) avant de cloner : deux installateurs Realtek sont stockés avec. Le dépôt complet occupe environ 3,9 Go, surtout à cause des pilotes Realtek. Pour ne récupérer que la documentation :

```
git clone --filter=blob:none --sparse https://github.com/Alfly-Alyx/Clevo_Computers_Informations_and_documentations
cd Clevo_Computers_Informations_and_documentations
git sparse-checkout set Models GPU_MXM Screens CPU BIOS_VBIOS_EC_Chips
```

### Attention

Certaines valeurs ne sont pas confirmées : elles sont marquées « ? » ou « à vérifier ». Flasher un BIOS, un VBIOS ou un EC peut rendre le portable inutilisable : vérifiez la tension de la puce avant de brancher un programmateur.

N'hésitez pas à ouvrir une pull request pour ajouter tout ce qui peut être utile.

[↑ Retour en haut](#clevo-computers--informations-et-documentations)
