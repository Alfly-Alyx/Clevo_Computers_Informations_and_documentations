# Clevo Computers – Informations et documentations

*English: information I have gathered and tested while upgrading and repairing modular Clevo laptops (MXM GPU, socketed CPU): P7xx, P870 and X170 series. Notes are in French, file names in English. Pull requests welcome.*

Ce dépôt est ma façon de partager des informations avec les passionnés de Clevo : ce que j'ai rassemblé et testé en améliorant et en réparant des portables Clevo modulaires (GPU MXM, CPU de bureau sur socket).

Les BIOS et VBIOS modifiés, ainsi que les outils de flash, sont dans [Clevo_BIOS](https://github.com/Alfly-Alyx/Clevo_BIOS) et [Clevo_Vbios](https://github.com/Alfly-Alyx/Clevo_Vbios).

## Portables concernés

| Série | Modèles |
|---|---|
| P7xx (15" et 17") | P750ZM, P751ZM, P770ZM, P750DM, P751DM, P751DM2, P770DM, P775DM2, P775DM3, P751TM1, P775TM1 |
| P870 | P870DM, P870KM, P870TM |
| X170 | X170SM, X170KM (SubsystemID, claviers, cartes MXM) |

## Par amélioration

### GPU (MXM)
- [Clevo_SubsystemID.txt](GPU_MXM/SubsystemID/Clevo_SubsystemID.txt) : SubsystemID par portable et par GPU (P751, P775, P870, X170), captures GPU-Z
- [Part_numbers_P7xxDM_TM.txt](Models/P7xxDM_TM/Part_numbers_P7xxDM_TM.txt) : cartes MXM (GTX 1080, RTX 2070, 2070 Refresh, 2070 Super) avec références et prix, radiateur P7xx selon la génération de GPU
- [GPU_MXM/Cooling](GPU_MXM/Cooling) : radiateurs MXM, rigidificateur GTX 10 / RTX 20 à imprimer en 3D (STL), radiateurs P870 pour les séries 9, 10 et 30, vendeur de radiateurs MXM-A RTX 40
- [RTX2080S_P870_power_issue.txt](GPU_MXM/RTX2080S_P870_power_issue.txt) : pourquoi une RTX 2080 Super éteint un P870 à pleine charge (DrMOS), d'après ViktorV

### CPU
- [CPU_TDP_and_frequencies.txt](CPU/CPU_TDP_and_frequencies.txt) : limites de puissance et TAU testés sur P751TM et P775TM, fréquence tenue selon la puissance (i7-7700, i7-9700, i9-9900), K contre non-K
- [Models/P870](Models/P870) : générations de CPU, séries de GPU et chipset des P870DM, KM et TM

### Écran
- [15_inch_panels.txt](Screens/15_inch_panels.txt) : dalles 15" avec définition, nombre de broches, fréquence, gamut et G-Sync, comparées pour la photo et le jeu
- [Eurocom_Upgrade_LCD_chart.pdf](Screens/Eurocom_Upgrade_LCD_chart.pdf) : tableau Eurocom des dalles compatibles
- Nappes d'écran : dans [Part_numbers_P7xxDM_TM.txt](Models/P7xxDM_TM/Part_numbers_P7xxDM_TM.txt)

### Flash du BIOS, du VBIOS et de l'EC
- [Chips_and_voltages.txt](BIOS_VBIOS_EC_Chips/Chips_and_voltages.txt) : puces BIOS et EC des P7xxTM, P870 et RTX 3080, leur tension, et ID JEDEC lus au CH341A. Certaines puces sont en 1,8 V et demandent un adaptateur.
- [BIOS_version_codes_by_OEM.txt](BIOS_VBIOS_EC_Chips/BIOS_version_codes_by_OEM.txt) : suffixes de version BIOS par revendeur (Obsidian, Dsanke, PCSpecialist)
- [Shortcuts_and_recovery.txt](Models/P7xxDM_TM/Shortcuts_and_recovery.txt) : réinitialisation CPU/GPU et touches de recovery BIOS

### Pièces détachées et réparation
- [Part_numbers_P7xxDM_TM.txt](Models/P7xxDM_TM/Part_numbers_P7xxDM_TM.txt) : ventilateurs, batteries, claviers, haut-parleurs, carte mère, plasturgie, supports de disque
- Manuels de service (préface, introduction, démontage, liste de pièces, schémas, BIOS), un dossier par modèle : [P7xxDM_TM](Models/P7xxDM_TM/Service_Manuals), [P7xxZM](Models/P7xxZM/Service_Manuals), [P870](Models/P870/Service_Manuals)
- [Models/P7xxDM_TM/Manuals](Models/P7xxDM_TM/Manuals) : manuel utilisateur P7xxTM1, manuel de service P775TM (édition XMG)
- Carte mère annotée et étiquettes de clavier FR : [Models/P7xxDM_TM](Models/P7xxDM_TM)

## Logiciels et pilotes
- [Software/Community_Windows](Software/Community_Windows) : ClevoFanControl, ClevoRGBControl, ClevoLEDKeyboardControl, LED Manager
- [Software/Obsidian](Software/Obsidian) : outils Obsidian (leur serveur d'activation est hors service)
- [#.Realtek_Audio_Drivers](%23.Realtek_Audio_Drivers) : pilotes audio Realtek, avec [les versions adaptées à chaque portable](%23.Realtek_Audio_Drivers/Clevo_audio_driver_versions.txt)

## Téléchargement

Installez [Git LFS](https://git-lfs.com) avant de cloner : deux installateurs Realtek sont stockés avec. Le dépôt complet occupe environ 3,9 Go, surtout à cause des pilotes Realtek. Pour ne récupérer que la documentation :

```
git clone --filter=blob:none --sparse https://github.com/Alfly-Alyx/Clevo_Computers_Informations_and_documentations
cd Clevo_Computers_Informations_and_documentations
git sparse-checkout set Models GPU_MXM Screens CPU BIOS_VBIOS_EC_Chips
```

## Attention

Certaines valeurs ne sont pas confirmées : elles sont marquées « ? » ou « à vérifier ». Flasher un BIOS, un VBIOS ou un EC peut rendre le portable inutilisable : vérifiez la tension de la puce avant de brancher un programmateur.

N'hésitez pas à ouvrir une pull request pour ajouter tout ce qui peut être utile.
