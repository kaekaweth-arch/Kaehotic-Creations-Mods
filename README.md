# Kaehotic Creations — Crimson Desert Mods

**Français** · [English](#english)

---

## Français

**Kaehotic Creations — Horns edition** est un logiciel Windows pour créer vos propres cornes et vos propres yeux pour Crimson Desert. Vous placez les cornes sur le visage de votre personnage, vous les voyez en 3D, vous les colorez, puis le logiciel génère un mod prêt à importer avec DMM, ou un preset pour l'ASI Kaehotic Creation. **Aucun fichier du jeu n'est modifié** : le logiciel lit seulement les archives du jeu.

| | |
|---|---|
| **Version** | 1.3.10 |
| **Jeu** | Crimson Desert 2.07.01 (fonctionne aussi avec 2.06) |
| **Système** | Windows 10 ou 11 |
| **Installation des mods** | Definitive Mod Manager (DMM), ou l'ASI Kaehotic Creation |
| **Langues** | Français, English, Deutsch, Español, Русский |

### Ce que fait le logiciel

**Cornes**
- Aperçu 3D sur le visage de votre personnage, Femme ou Homme (Kliff, tête lue directement dans votre jeu), avec vues 2D de face, de profil et de dessus.
- Réglage en 4 étapes : 1 Profil, 2 Placement, 3 Couleur, 4 Mod & jeu.
- Déplacement à la souris (Ctrl + A : tout déplacer, Ctrl + clic : une seule corne), curseurs de position, taille, écartement et enfoncement.
- Couleurs : Ébène, Diamant, Ébène pointe colorée.
- Annuler / Rétablir sur tous les réglages (Ctrl + Z / Ctrl + Y), sauvegarde automatique, profils en vignettes avec favoris.
- « Comparer au profil » (le profil chargé en gris par-dessus vos réglages) et « Capture PNG » de l'aperçu.
- Support « boucle d'oreille gauche » : les cornes deviennent un preset de l'ASI, installé dans `Crimson Desert\bin64\KaehoticCreation\presets\horns`.

**Yeux**
- Créez vos iris, avec 72 yeux Starsight et les bases NaiK Misc inclus, hétérochromie, pipette et code couleur.
- Le mod d'yeux ne contient que des textures d'iris au format du jeu, ou devient un preset de l'ASI (`presets\eyes`) posé seulement sur votre personnage.

**ASI et jeu**
- « Mes presets de l'ASI » : la liste des presets que l'ASI verra, dans son ordre, avec Renommer et Supprimer (le jeu doit être fermé).
- « Diagnostic du jeu » : version de l'exe, archives lues, origine des fichiers, ASI trouvée. Bouton « Copier le rapport » pour une demande d'aide.
- Après une mise à jour du jeu, le logiciel signale les presets à régénérer.

**Conversion**
- Récupérez des objets et des yeux de mods Skyrim SE, pour un usage personnel.

### Prérequis

- Windows 10 ou 11 avec **WebView2** (déjà présent sur la plupart des PC, sinon à installer depuis le site de Microsoft).
- Crimson Desert installé (Steam).
- Pour les mods en `.zip` : **Definitive Mod Manager (DMM)**.
- Pour régler les cornes et les yeux en jeu : l'**ASI Kaehotic Creation**, à télécharger à part sur la page Nexus de Kaeh.

### Installation

1. Téléchargez la dernière version sur la page [Releases](../../releases) de ce dépôt.
2. Extrayez le `.zip` où vous voulez (par exemple `Documents\Kaehotic Creations`). **Gardez le dossier `data` à côté de l'exe.**
3. Lancez `Kaehotic_Creations_Horns_edition.exe`. Au premier lancement, le logiciel présente ses fonctions et propose une visite guidée.
4. Le logiciel trouve le jeu par Steam. Sinon, indiquez le dossier du jeu dans les Réglages (le dossier racine ou `bin64`).

Pour mettre à jour, remplacez l'ancien dossier par le nouveau : vos profils sont gardés dans votre dossier utilisateur.

### Utilisation

**Mod de cornes pour DMM**
1. Étape **Profil** : choisissez Femme ou Homme et le visage.
2. Étape **Placement** : placez les cornes (curseurs ou souris).
3. Étape **Couleur** : choisissez la matière et la couleur.
4. **Générer le mod** : un seul `.zip` est créé. Glissez-le dans DMM et appliquez.

**Preset pour l'ASI (sans DMM)**
1. Dans l'étape Profil, choisissez le support **boucle d'oreille gauche**.
2. Cliquez **Installer dans l'ASI seulement** (ou Générer le mod, qui installe aussi le preset).
3. Le preset est posé dans `Crimson Desert\bin64\KaehoticCreation\presets\horns\<nom du profil>`.
4. En jeu, ouvrez l'ASI (Ctrl + F6), onglet Cornes, et choisissez votre preset.

L'ASI prend au plus **15 presets de cornes**, Demon Horns et Woods Horns compris. Le logiciel prévient quand il reste peu de place.

**Yeux** : menu Yeux à gauche, réglez l'iris, puis générez le mod d'yeux ou le preset de l'ASI (`bin64\KaehoticCreation\presets\eyes`).

### Problèmes fréquents

- **Le menu reste vide au lancement** : vérifiez que WebView2 est installé, puis relancez.
- **« Mise à jour incomplète »** : fermez la fenêtre du logiciel, relancez l'exe, puis rechargez la page avec Ctrl + F5.
- **Un preset supprimé reste en jeu** : supprimez-le depuis Mod & jeu › Mes presets de l'ASI, jeu fermé. Effacer seulement le dossier ne suffit pas, l'ASI en garde une copie.
- **Besoin d'aide** : Mod & jeu › Diagnostic du jeu › Copier le rapport, et joignez-le à votre message.

### Mises à jour

Voir [CHANGELOG.txt](CHANGELOG.txt). L'historique complet est aussi dans le logiciel.

---

## English

**Kaehotic Creations — Horns edition** is a Windows tool to make your own horns and eyes for Crimson Desert. Place the horns on your character's face, preview them in 3D, colour them, then the tool generates a mod ready to import with DMM, or a preset for the Kaehotic Creation ASI. **No game file is changed**: the tool only reads the game archives.

| | |
|---|---|
| **Version** | 1.3.10 |
| **Game** | Crimson Desert 2.07.01 (also works with 2.06) |
| **System** | Windows 10 or 11 |
| **Mod install** | Definitive Mod Manager (DMM), or the Kaehotic Creation ASI |
| **Languages** | Français, English, Deutsch, Español, Русский |

### Features

**Horns**
- 3D preview on your character's face, Female or Male (Kliff, head read straight from your game), with front, side and top 2D views.
- 4 steps: 1 Profile, 2 Placement, 3 Colour, 4 Mod & game.
- Mouse moves (Ctrl + A: move all, Ctrl + click: one horn), sliders for position, size, spread and depth.
- Colours: Ebony, Diamond, Ebony with coloured tip.
- Undo / Redo on every setting (Ctrl + Z / Ctrl + Y), autosave, profile thumbnails with favourites.
- "Compare to profile" (the loaded profile in grey over your settings) and "PNG capture" of the preview.
- Left earring support: the horns become an ASI preset, installed in `Crimson Desert\bin64\KaehoticCreation\presets\horns`.

**Eyes**
- Make your own irises, with 72 Starsight eyes and the NaiK Misc bases included, heterochromia, eyedropper and colour codes.
- The eye mod only holds iris textures in the game's format, or becomes an ASI preset (`presets\eyes`) applied only to your character.

**ASI and game**
- "My ASI presets": the presets the ASI will see, in its order, with Rename and Delete (the game must be closed).
- "Game diagnostics": exe version, archives read, where files come from, ASI found. "Copy the report" button for help requests.
- After a game update, the tool lists the presets to regenerate.

**Conversion**
- Bring objects and eyes over from Skyrim SE mods, for personal use.

### Requirements

- Windows 10 or 11 with **WebView2** (already on most PCs, otherwise install it from Microsoft's website).
- Crimson Desert installed (Steam).
- For `.zip` mods: **Definitive Mod Manager (DMM)**.
- To adjust horns and eyes in game: the **Kaehotic Creation ASI**, a separate download on Kaeh's Nexus page.

### Installation

1. Download the latest version from this repository's [Releases](../../releases) page.
2. Extract the `.zip` anywhere (for example `Documents\Kaehotic Creations`). **Keep the `data` folder next to the exe.**
3. Run `Kaehotic_Creations_Horns_edition.exe`. On first launch the tool shows its features and offers a guided tour.
4. The tool finds the game through Steam. Otherwise, set the game folder in Settings (the root folder or `bin64`).

To update, replace the old folder with the new one: your profiles are kept in your user folder.

### Usage

**Horn mod for DMM**
1. **Profile** step: pick Female or Male and the face.
2. **Placement** step: place the horns (sliders or mouse).
3. **Colour** step: pick the material and colour.
4. **Generate the mod**: a single `.zip` is created. Drop it into DMM and apply.

**ASI preset (no DMM)**
1. In the Profile step, pick the **left earring** support.
2. Click **Install in the ASI only** (or Generate the mod, which also installs the preset).
3. The preset goes to `Crimson Desert\bin64\KaehoticCreation\presets\horns\<profile name>`.
4. In game, open the ASI (Ctrl + F6), Horns tab, and pick your preset.

The ASI takes at most **15 horn presets**, Demon Horns and Woods Horns included. The tool warns when space runs low.

**Eyes**: Eyes menu on the left, set the iris, then generate the eye mod or the ASI preset (`bin64\KaehoticCreation\presets\eyes`).

### Common issues

- **Empty menu at launch**: check that WebView2 is installed, then restart.
- **"Incomplete update"**: close the tool's window, run the exe again, then reload the page with Ctrl + F5.
- **A deleted preset is still in game**: delete it from Mod & game › My ASI presets, with the game closed. Deleting only the folder is not enough, the ASI keeps a copy.
- **Need help**: Mod & game › Game diagnostics › Copy the report, and attach it to your message.

### Updates

See [CHANGELOG.txt](CHANGELOG.txt) (in French). The full history is also shown in the tool.

---

## Credits / Crédits

Kaehotic Creations is created by **Kaeh**.

Inspiration:
- **Sov3ryn** — *Maeve Voice & Sov3ryn Mod Hub*
- **him2142** — *Winged Kliff*

Included with permission (full list in the software, *Settings > Credits*):
- **Artsick** — Starsight (eyes, Skyrim SE)
- **AiKynSlash** — NaiK Misc (eyes)
- **PraedythXVI** — Pack1 (horn models, Skyrim SE)
- **TeFolu** — Some New Horns - 0151 (reference .pac container)
- **sadarum** — Long Elf Ears (Kliff's elf ears, 3D preview)

All third-party content remains the property of its authors.
Crimson Desert belongs to Pearl Abyss. This project is not affiliated with Pearl Abyss.

## License / Licence

Copyright (c) 2026 Kaeh. All rights reserved. See [LICENSE](LICENSE).

- Free to download and use for your own game.
- **Do not re-upload, redistribute, sell or modify** the software or its files without written permission.
- Do not remove the credits or present this work as your own.

The only official download page is the [Releases](../../releases) page of this repository.
Any other copy is unofficial and may have been altered.
