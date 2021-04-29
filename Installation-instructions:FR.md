## Avant l'installation
Vous devez posséder une copie de driver 2 comprenant les deux CDs.

Pour des raisons légales, ce projet ne fournit aucun contenu de Driver 2 ainsi, **vous devez** l'obtenir par vous-même.

## Informations concernant les différentes versions du jeu
Il y a deux versions connues du jeu et celles-ci ont des petites [différences](https://github.com/OpenDriver2/REDRIVER2/wiki/Game-version-differences)

Voir http://redump.org/discs/quicksearch/driver-2/ pour plus d'informations.

Versions supportées:
|Numéro de série du CD|Région/Langue|Description|Date de manufacturation|Status|
|---|---|---|---|---|
|SLES-02993 / SLES-12993| PAL EU/English | **Initial** rev 1.0 | Oct 12 2000 |Support complet
|SLES-02993-P / SLES-12993-P| PAL EU/English | **Platinum** rev 1.1 | Oct 29 2000 |Support complet
|SLUS-01161 / SLUS-01318| NTSC US/English | **Initial** rev 1.0| Oct 12 2000 |Support complet
|SLUS-01161GH / SLUS-01318GH| NTSC US/English |**Greatest Hits** rev 1.1| Oct 29 2000 |Support complet

*D'autres langues seront supportées à l'avenir*

## Installation (Windows)
- Transférer les données de vos deux CD **Driver 2** en fichier ISO ou BIN/CUE (utiliser CDMage ou UltraISO)
- Commencer par extraire seulement le ISO ou BIN/CUE du CD1 vers votre fichier (nous allons mentionner **<your_redriver2_folder>** pour les prochaines étapes) sur votre disque dur (exemple: **"D:\Games\Driver 2\"**) [donc le tout devrait ressembler à cela](https://i.ibb.co/jVXCc0C/extract.png)
- Si vous avez une version **PAL** vous devez renommer `DRIVER2/GFX/SPLASH1P.TIM` pour `DRIVER2/GFX/SPLASH1N.TIM` (en bref changer **P** pour **N**)

- (Optionnel) aller dans **<your_redriver2_folder>\DRIVER2\FMV** et supprimer tous les fichiers avec l'extension .STR (et conserver les fichiers .SBN). Supprimer également tous les fichiers dans **<your_redriver2_folder>\DRIVER2\XA**

- Télécharger la [dernière version](https://github.com/OpenDriver2/REDRIVER2/releases) ou [l'artefact](https://ci.appveyor.com/project/SoapyMan/redriver2-10jm8/branch/master) et l'extraire dans **<your_redriver2_folder>** [(exemple)](https://i.ibb.co/YpdFLGH/replace.png) [(résultat)](https://i.ibb.co/ZKwsVfh/result.png)

## Installation (Linux)
### Installation de source
Les étapes sont identiques à celles de Windows à l'exception des chemins et que vous devez installer des librairies supplémentaires puisque le jeu s'exécute uniquement sur une plateforme i386:
- `libsdl2-2.0-0:i386`
- `libopenal:i386`
- `libjpeg-turbo8:i386`
### Installation du paquet Flatpak
Télécharger le fichier flatpak sur [Appveyor](https://ci.appveyor.com/project/SoapyMan/redriver2-10jm8/branch/master) et ajouter le dépôt flathub ainsi que les *runtimes*.  
Vous pouvez enlever --user pour effectuer l'installation système. Des droits super-utilisateurs sont nécessaires si vous choisissez ce dernier.

```
flatpak --user remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak --user install flathub org.freedesktop.Platform/x86_64/20.08 -y
flatpak --user install flathub org.freedesktop.Platform.Compat.i386/x86_64/20.08 -y
flatpak --user install flathub org.freedesktop.Platform.GL32/x86_64/20.08 -y
```
Finalement, installer le paquet: `flatpak install io.github.opendriver2.Redriver2.flatpak`  
Les fichiers du jeu Driver 2 doivent être déposés dans le dossier suivant: `~/.var/app/io.github.opendriver2.Redriver2/data`

## Obtenir le son et vidéo du jeu
0. Installer [jPSXdec](https://github.com/m35/jpsxdec/releases) et installer la dernière version de Java
1. Exécuter jPSXdec et ouvrir le fichier ISO ou BIN/CUE du **CD1**
2. Changer le **répertoire** pour **<your_redriver2_folder>** sur votre disque dur
3. Au bas de la fenêtre jPSXdec exploser le menu déroulant et choisissez **All videos** et appuyer sur **Select...**
4. Répéter les étapes précédentes mais cette fois choisissez **All audio (excluding video audio)** [(exemple)](https://i.ibb.co/wwD01fQ/jpsxproc.png)
5. Cliquer sur **Save All Selected** et vérifier si les fichiers AVI et WAV files vont être sauvegardés et appuyer sur **Start** [(exemple)](https://i.ibb.co/PxpzYyy/jpsxproc2.png)
6. Répéter les étapes 1-5 pour le **CD2** et c'est *complété*.

# Après avoir fait toutes ces étapes
You also may need MSVC++ Redist 2016-2019 if you haven't already installed:
Vous avez peut-être besoin également les redistribuables 2016-2019 de Microsoft s'ils ne sont pas déjà installés.
https://aka.ms/vs/16/release/vc_redist.x86.exe

Simplement lancer **REDRIVER2.exe** (icône rouge RED2). Si vous avez installé le jeu incorrectement, vous allez voir des messages d'erreurs.

N'oubliez pas de vérifier également le [mappage des contrôles](https://github.com/OpenDriver2/REDRIVER2/wiki/Controls) 

Amuser-vous bien avec cette version améliorer de Driver 2 sur PC qui ne require aucune emulation!
