# Clevo – Informations et documentations

*English: reference material for modding and repairing modular Clevo laptops (MXM GPU, socketed CPU), mainly the P7xxDM/TM, P7xxZM and P870 series: service manuals, part numbers, screen panels, BIOS/VBIOS chip references, software and Realtek audio drivers. Notes are mostly in French, file names in English.*

Ce dépôt rassemble des informations pour modifier et réparer les portables Clevo modulaires, avec GPU MXM et CPU sur socket. Les notes `.txt` sont surtout en français, quelques-unes en anglais ; les noms de fichiers sont en anglais. L'essentiel du contenu a été collecté sur Internet (forums, ManualsLib, revendeurs).

Les BIOS et VBIOS modifiés, ainsi que les outils de flash, se trouvent dans les dépôts [Clevo_BIOS](https://github.com/Alfly-Alyx/Clevo_BIOS) et [Clevo_Vbios](https://github.com/Alfly-Alyx/Clevo_Vbios).

## Modèles couverts

| Série | Modèles | Contenu |
|---|---|---|
| P7xxDM/TM | P750DM, P751DM2, P770DM, P775DM2, P751TM, P775TM | Manuels de service (P750DM, P770DM, P775DM2, P775TM), manuel utilisateur P7xxTM1, références de pièces, réglages CPU, photos |
| P7xxZM | P750ZM, P770ZM | Manuels de service |
| P870 | P870DM, P870KM, P870TM | Manuels de service (DM, KM), compatibilité CPU/GPU/chipset, photos |

## Je cherche…

| Besoin | Fichier |
|---|---|
| La référence d'un ventilateur, d'une batterie, d'un clavier, d'un radiateur | [Part_numbers_P7xxDM_TM.txt](Models/P7xxDM_TM/Part_numbers_P7xxDM_TM.txt) |
| Quels CPU et GPU un P870 accepte | [Models/P870/Compatibility_P870*.txt](Models/P870) |
| Une dalle compatible | [15_inch_panels.txt](Screens/15_inch_panels.txt), [Eurocom_Upgrade_LCD_chart.pdf](Screens/Eurocom_Upgrade_LCD_chart.pdf) |
| La puce BIOS à flasher et sa tension | [Chips_and_voltages.txt](BIOS_VBIOS_EC_Chips/Chips_and_voltages.txt) |
| Le SubsystemID Clevo d'une carte MXM | [Clevo_SubsystemID.txt](GPU_MXM/SubsystemID/Clevo_SubsystemID.txt) |
| Un radiateur MXM ou le rigidificateur à imprimer | [GPU_MXM/Cooling](GPU_MXM/Cooling) |
| La version de pilote audio Realtek adaptée | [Clevo_audio_driver_versions.txt](%23.Realtek_Audio_Drivers/Clevo_audio_driver_versions.txt) |
| Réinitialiser le CPU ou le GPU, mode recovery | [Shortcuts_and_recovery.txt](Models/P7xxDM_TM/Shortcuts_and_recovery.txt) |

## Organisation

```
Models/
  P7xxDM_TM/
    Manuals/                 Manuel utilisateur P7xxTM1 V17.3, manuel de service P775TM (édition XMG, 2017)
    Service_Manuals/         P750DM, P770DM, P775DM2, P775TM, découpés par thème
    Photos/                  Intérieur du portable
    Part_numbers_P7xxDM_TM.txt  Ventilateurs, batteries, écrans, claviers, radiateurs, cartes MXM
    Shortcuts_and_recovery.txt  Réinitialisation CPU/GPU, mode recovery
    Motherboard_annotated.png, Keyboard_label_FR*.png
  P7xxZM/
    Service_Manuals/         P750ZM, P770ZM
  P870/
    Service_Manuals/         P870DM, P870KM
    Photos/                  P870 DM, KM, TM
    Compatibility_P870*.txt  CPU, GPU et chipset pris en charge (DM, KM, TM)
CPU/                         TDP, fréquences et réglages testés (P751TM, P775TM)
GPU_MXM/
  Cooling/                   Radiateurs MXM, rigidificateur GTX10/RTX20 (STL), montages P870 par série de GPU
  SubsystemID/               SubsystemID Clevo des cartes MXM, captures GPU-Z
  Photos/
  RTX2080S_P870_power_issue.txt  Arrêts de la RTX 2080 Super dans le P870 (DrMOS)
Screens/                     Dalles 15", tableau Eurocom des écrans compatibles
BIOS_VBIOS_EC_Chips/         Références et tensions des puces SPI, codes de version BIOS par revendeur
Software/
  Community_Windows/         ClevoFanControl, ClevoRGBControl, ClevoLEDKeyboardControl, LED Manager
  Obsidian/                  Logiciels Obsidian (serveur d'activation hors service)
#.Realtek_Audio_Drivers/     Pilotes audio Realtek (dossiers par version, 2 installateurs .exe)
```

Les manuels de service sont découpés en 6 fichiers par modèle, nommés `Modèle-Thème.pdf` : Preface, Introduction, Disassembly, Part_List, Schematics, BIOS. Le schéma électrique est donc dans `Modèle-Schematics.pdf`.

## Télécharger le dépôt

Une fois extrait, le dépôt occupe environ 3,9 Go sur le disque, dont 3,3 Go de pilotes Realtek et 390 Mo de logiciels. Le téléchargement est plus léger (environ 1 Go selon GitHub), car les pilotes se compressent bien.

Deux installateurs Realtek (`8186.exe`, `R283.exe`) sont stockés avec [Git LFS](https://git-lfs.com). Sans Git LFS, ces deux fichiers ne sont que des pointeurs de quelques octets. Installez-le avant de cloner :

```
git lfs install
git clone https://github.com/Alfly-Alyx/Clevo_Computers_Informations_and_documentations
```

Pour ne récupérer que la documentation, sans les pilotes ni les logiciels :

```
git clone --filter=blob:none --sparse https://github.com/Alfly-Alyx/Clevo_Computers_Informations_and_documentations
cd Clevo_Computers_Informations_and_documentations
git sparse-checkout set Models GPU_MXM Screens CPU BIOS_VBIOS_EC_Chips
```

Pour un seul fichier, le bouton « Download raw file » de GitHub suffit.

## Avertissement

Ces informations viennent de sources diverses et ne sont pas toutes vérifiées : certaines notes contiennent des hypothèses, marquées par « ? » (suffixes de version BIOS, SubsystemID). Flasher un BIOS, un VBIOS ou un EC, ou changer de CPU ou de GPU, peut rendre le portable inutilisable. Vérifiez la tension de la puce avant de brancher un programmateur : certaines puces sont en 1,8 V.

## Sources

Manuels de service : ManualsLib et XMG. Tableau des écrans : Eurocom. Informations communautaires : ViktorV (RTX 2080 Super dans le P870), MrFoxRox (codes de version BIOS). Le vendeur eBay des radiateurs MXM RTX 40 (Cicichen) est indiqué dans `GPU_MXM/Cooling/Heatsink_RTX40xx.txt`.

## Contribuer

Les pull requests sont les bienvenues : références de pièces, photos de démontage, compatibilités testées, manuels manquants. Quelques conventions :

- noms de fichiers et de dossiers en anglais, sans espaces si possible ;
- dans les notes, préciser la source et ce qui a été testé ou non ;
- un manuel de service se range dans `Models/<Série>/Service_Manuals/<Modèle>/`, découpé selon les 6 thèmes ci-dessus.
