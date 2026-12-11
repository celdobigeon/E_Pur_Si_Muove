# Modèles CAO des composants (recherche du 11 décembre 2026)

Accès : **direct** = téléchargement sans compte ; **compte** = inscription gratuite ; **communauté** = modèle fait par un tiers.

## Fichiers déjà téléchargés (dossier [`step/`](step/))

| Repère | Fichier | Taille | Contenu |
|---|---|---|---|
| D1 | [D1_Victron_ArgoFET_100-2.stp](step/D1_Victron_ArgoFET_100-2.stp) | 1,2 Mo | Argo FET 100-2, référence exacte |
| U4 | [U4_Victron_Orion-Tr_isole_220-280W.step](step/U4_Victron_Orion-Tr_isole_220-280W.step) | 8,3 Mo | boîtier des Orion-Tr isolés 220–280 W |
| U2 | [U2_Victron_Orion-Tr_isole_110-120W.step](step/U2_Victron_Orion-Tr_isole_110-120W.step) | 1,5 Mo | boîtier des Orion-Tr isolés 110–120 W |
| S1, S2 | [S1-S2_Victron_BatterySwitch_275A.step](step/S1-S2_Victron_BatterySwitch_275A.step) | 0,8 Mo | coupe-batterie 275 A |
| F0–F2 | [F0-F2_Victron_porte-fusible_MIDI.step](step/F0-F2_Victron_porte-fusible_MIDI.step) | 2,1 Mo | porte-fusible MIDI |
| CH1 | [CH1_Victron_BlueSmart_IP22.step](step/CH1_Victron_BlueSmart_IP22.step) | 12,7 Mo | chargeur Blue Smart IP22 |
| U10 | [U10_RPi_Camera_Module_3_step.zip](step/U10_RPi_Camera_Module_3_step.zip) | 10 Mo | contient `Camera_module_3_wide_model_simple.stp` (grand angle) et la version standard |
| U10 | [U10_RPi_Camera_Module_3_Wide_plan.pdf](step/U10_RPi_Camera_Module_3_Wide_plan.pdf) | 0,9 Mo | plan coté de la version grand angle |
| U5 | [U5_reSpeaker_XVF3800_carte.stp](step/U5_reSpeaker_XVF3800_carte.stp) | 16,5 Mo | carte micro (avec la carte XIAO) |
| U5 | [boîtier haut](step/U5_reSpeaker_XVF3800_boitier_haut.stp) · [boîtier bas](step/U5_reSpeaker_XVF3800_boitier_bas.stp) | 0,7 Mo chacun | boîtier Seeed |
| ES | [ES_Schneider_XB5AS8445.stp](step/ES_Schneider_XB5AS8445.stp) | 1,6 Mo | arrêt d'urgence, modèle simplifié Schneider |
| RA | [RA_Schneider_XB4BA31.stp](step/RA_Schneider_XB4BA31.stp) | 3,5 Mo | modèle simplifié commun à la famille XB4BA (même géométrie) |

**Non téléchargé :** le contacteur K1 (TE LEV100A5ANG). Le serveur de TE refuse les téléchargements hors navigateur : ouvrir la [page TE](https://www.te.com/en/product-9-1618389-8.html), onglet CAD, et télécharger le STEP à la main. Les modèles qui demandent un compte (NVIDIA, Anderson, Finder, Molex, GrabCAD) restent aussi à télécharger à la main.

## Fichier STEP disponible

| Repère | Composant | Source | Format | Accès | Remarque |
|---|---|---|---|---|---|
| D1 | Victron Argo FET 100-2 | [STEP](https://www.victronenergy.com/upload/documents/Argofet-100-2-2-batteries-100A-isolator.stp) · [page produit](https://www.victronenergy.com/battery-isolators-and-combiners/argo-fet-battery-isolators) | STEP, 3DM, plan PDF | direct (lien vérifié) | référence exacte |
| U4 | Victron Orion-Tr 24/24-12A isolé, 280 W | [STEP](https://www.victronenergy.com/upload/documents/Orion-Tr-220-240-280W-Isolated-(stp).STEP) · [page produit](https://www.victronenergy.com/dc-dc-converters/orion-tr-dc-dc-converters-isolated) | STEP, PDF 3D, plan PDF | direct (lien vérifié) | boîtier commun aux versions 220–280 W |
| U2 | Victron Orion-Tr 24/12-10 isolé | [STEP](https://www.victronenergy.com/upload/documents/Orion-Tr-110W-120W-Isolated-(stp).STEP) | STEP, PDF 3D, plan PDF | direct (lien vérifié) | boîtier commun aux versions 110–120 W |
| S1, S2 | Victron coupe-batterie 275 A | [STEP](https://www.victronenergy.com/upload/documents/BatterySwitch-on-off-275A-(step).STEP) · [page produit](https://www.victronenergy.com/dc-distribution-systems/battery-switch-on-off) | STEP, PDF 3D, plan PDF | direct (lien vérifié) | référence exacte |
| F0–F2 | Victron porte-fusible MIDI | [STEP](https://www.victronenergy.com/upload/documents/Fuse-holder-for-MIDI-fuse-(step).STEP) | STEP, PDF 3D, plan PDF | direct (lien vérifié) | référence exacte |
| CH1 | Victron Blue Smart IP22 24/16 | [STEP](https://www.victronenergy.com/upload/documents/DimensionDrawing-BSC-IP22-3D.STEP) · [page produit](https://www.victronenergy.com/chargers/blue-smart-ip22-charger) | STEP, plan PDF | direct | boîtier commun à la gamme ; reste hors du robot |
| K1 | TE Kilovac LEV100A5ANG | [page TE, onglet CAD](https://www.te.com/en/product-9-1618389-8.html) | STEP, IGES, DXF, PDF 3D | direct | référence exacte (TE 9-1618389-8) |
| U10 | Raspberry Pi Camera Module 3 Wide | [fichiers de conception](https://pip.raspberrypi.com/categories/1207-design-files) | STEP (zip), plan PDF de la version Wide | direct | le STEP est celui du Camera Module 3 : vérifier qu'il contient l'objectif Wide (hauteur ≈ 12,4 mm) |
| U5 | Seeed reSpeaker XVF3800 | [wiki Seeed, section Resources](https://wiki.seeedstudio.com/respeaker_xvf3800_introduction/) · [plan 2D](https://files.seeedstudio.com/wiki/respeaker_xvf3800_usb/respeaker_xvf3800_2d_mechanical_drawing.pdf) | STEP carte et boîtier, plan PDF | direct | le STEP inclut une carte XIAO ESP32S3 en plus ; carte ≈ Ø99 × 4 mm |
| U1 | NVIDIA Jetson AGX Thor | [Jetson Download Center](https://developer.nvidia.com/embedded/downloads#?search=Module%203D%20CAD%20STEP%20Model&tx=$product,jetson_thor) | STEP du **module seul** (100 × 87 mm) | compte NVIDIA Developer | aucun STEP du kit complet trouvé ; kit : **243,19 × 112,40 × 56,88 mm** |
| X1, X2 | Anderson SB50 (boîtier rouge) | [page SB50 rouge](https://www.andersonpower.com/en-in/product/sb50-standard-housings-red/) · [ressources SB](https://www.andersonpower.com/in/en/resources/SBseriesResourcesPage.html) | STEP, IGES (zip) | compte | modèle du boîtier rouge standard (992G1), même géométrie que 6331G2 |
| K2, K3 | Finder 38.51.7.024.0050 | [page type 38.51](https://www.findernet.com/en/worldwide/series/38-series-relay-interface-modules-emr-or-ssr-0-1-2-6-8a/type/type-3851-relay-interface-module/) · [catalogue CAO Finder](https://finder.qa.partcommunity.com/3d-cad-models/) | STEP, DXF | compte (PARTcommunity) | 6,2 × 87,9 × 75,6 mm |
| ES | Schneider XB5AS8445 | [page produit](https://www.se.com/ww/en/product/XB5AS8445/) | STEP, DWG, DXF | direct (bouton CAO sur la page) | lien du fichier à ouvrir dans un navigateur |
| RA | Schneider XB4BA31 | [page produit](https://www.se.com/fr/fr/product/XB4BA31/) | STEP, DWG, DXF | direct (bouton CAO sur la page) | idem |
| — | Rail DIN 35 × 7,5 | [Weidmüller TS 35X7.5, 0383400000](https://eshop.weidmueller.com/fi/ts35x7-5-st-ktb3526-hor/p/8000006721/downloads) | STEP, DXF, DWG | direct | profil normalisé : n'importe quel fabricant convient |
| U8 | Abaisseur LM2596 | [GrabCAD](https://cad.grabcad.com/library/lm2596-dc-dc-buck-converter-module-2) | STEP | communauté, compte GrabCAD | ≈ 43 × 21 × 14 mm |
| — | Molex Micro-Fit 43025-0400 | [page Molex](https://www.molex.com/en-us/products/part-detail/430250400) · [DigiKey CAD](https://www.digikey.com/en/models/252497) | STEP | compte possible | référence exacte |
| U6 | Creative Pebble V3 | [CGTrader (V2, même forme)](https://cgtrader.com/3d-models/electronics/audio/creative-pebble-v2-pc-speakers) | STEP, STL | payant (≈ 10 $), communauté | 123 × 120 × 118 mm par enceinte |

## Pas de modèle 3D : plan ou cotes seulement

| Repère | Composant | Géométrie disponible | À faire |
|---|---|---|---|
| DB-A, DB-B | Blue Sea 5045 | plan coté sur [bluesea.com/products/5045](https://www.bluesea.com/products/5045) | modéliser un bloc d'après le plan |
| BAT-A, BAT-B | Manly MLP2450A | 330 × 172 × 237 mm (fiche technique), pas de plan | bloc simple ; demander un plan à Manly |
| U3, U7 | CANalyst-II | ≈ 70 × 45 × 24 mm (une seule source) | mesurer un boîtier reçu |
| SW1 | WIWAV WDH-8GT-DC | 41 × 101 × 87 mm (l × h × p), hors clip DIN ([notice](https://m.media-amazon.com/images/I/81lx72uCKBL.pdf)) | bloc simple |
