# Clevo – Informations et documentations

*English: reference material for modding modular Clevo laptops (MXM GPU, socketed CPU): service manuals, schematics, part numbers, screen panels, BIOS/VBIOS chip references and control software. Pull requests welcome.*

Ce dépôt rassemble les informations utiles pour modifier et réparer les portables Clevo modulaires, avec GPU MXM et CPU sur socket : références de pièces, manuels, schémas, dalles d'écran, puces BIOS/VBIOS et logiciels de gestion.

N'hésitez pas à ouvrir une pull request pour ajouter tout ce qui peut être utile.

## Organisation

```
Models/
  P7xxDM_TM/                 P750/P751/P770/P775 DM et TM
    Manuals/                 Manuel utilisateur P7xxTM1 V17.3, manuel de service P775TM (XMG, 2017)
    Service_Manuals/         Manuels de service découpés par thème : P750DM, P770DM, P775DM2, P775TM
    Photos/                  Photos de l'intérieur
    Part_numbers_P7xxDM_TM.txt  Ventilateurs, batteries, écrans, claviers, radiateurs, cartes MXM
    Shortcuts_and_recovery.txt  Raccourcis clavier et récupération
    Motherboard_annotated.png, Keyboard_label_FR*.png
  P7xxZM/
    Service_Manuals/         P750ZM, P770ZM
  P870/
    Service_Manuals/         P870DM, P870KM
    Photos/                  P870 DM, KM, TM
    Compatibility_P870*.txt  Notes de compatibilité P870DM, KM, TM
CPU/                         Puissance thermique et fréquences des CPU
GPU_MXM/
  Cooling/                   Radiateurs MXM, rigidificateur GTX10/RTX20 (STL à imprimer), photos P870
  SubsystemID/               SubsystemID Clevo des cartes MXM, captures GPU-Z
  Photos/
  RTX2080S_P870_power_issue.txt
Screens/                     Dalles 15", tableau Eurocom des écrans compatibles
BIOS_VBIOS_EC_Chips/         Références et tensions des puces, codes de version BIOS par OEM
Software/
  Community_Windows/         ClevoFanControl, ClevoRGBControl, ClevoLEDKeyboardControl, LED Manager
  Obsidian/                  Logiciels Obsidian (serveur d'activation hors service : ils ne s'activent plus)
  Realtek_audio_driver_versions.txt
#.Realtek_Audio_Drivers/     Pilotes audio Realtek (plusieurs versions)
```

Les manuels de service sont découpés en 6 fichiers par modèle, nommés `Modèle-Thème.pdf` : Preface, Introduction, Disassembly, Part_List, Schematics, BIOS.

Les BIOS et VBIOS modifiés se trouvent dans les dépôts [Clevo_BIOS](https://github.com/Alfly-Alyx/Clevo_BIOS) et [Clevo_Vbios](https://github.com/Alfly-Alyx/Clevo_Vbios).
