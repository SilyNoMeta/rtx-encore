<div align="center">

<h1>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark-theme.png">
  <img src="assets/wordmark-light-theme.png" alt="RTX Encore" width="440">
</picture>
</h1>

**Génération d'images jusqu'à X6, Smooth Motion et Neural Rendering\
pour les GeForce RTX 20, RTX 30 et RTX 40 — désormais aussi dans les jeux sans DLSS.**

Un menu intégré, avec RTX Encore Hub pour installer le mod et les runtimes nécessaires.

[![Dernière version](assets/badge-version.fr.svg)](https://github.com/SilyNoMeta/rtx-encore/releases/latest)
[![Téléchargements](assets/badge-downloads.fr.svg)](https://github.com/SilyNoMeta/rtx-encore/releases)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-db61a2?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/SilyNoMeta)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-ff5e5b?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/silynometa)
[![Rejoindre le Discord](https://img.shields.io/badge/Rejoindre_Discord-454FC4?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/Zwmq4Xc2Br)

[![Cartes](https://img.shields.io/badge/Cartes-RTX%2020%20%7C%2030%20%7C%2040-76b900?style=flat-square&logo=nvidia&logoColor=white)](docs/COMPATIBILITY.fr.md)
[![API graphiques](https://img.shields.io/badge/API-DirectX%2011%20%7C%2012%20%7C%20Vulkan-0078d4?style=flat-square)](docs/COMPATIBILITY.fr.md)

**[Télécharger](https://github.com/SilyNoMeta/rtx-encore/releases)** ·
**[Nexus Mods](https://www.nexusmods.com/site/mods/2547)** ·
**[RTX Encore Hub](https://github.com/SilyNoMeta/rtx-encore-hub)** ·
**[Installation](docs/INSTALLATION.fr.md)** ·
**[English](README.md)** ·
**[中文](README.zh-CN.md)**

<sub>Gratuit, développé sur du temps personnel. S'il vous est utile, vous pouvez soutenir le projet sur <a href="https://github.com/sponsors/SilyNoMeta">GitHub Sponsors</a> ou <a href="https://ko-fi.com/silynometa">Ko-fi</a>, ou lui donner un endorsement sur <a href="https://www.nexusmods.com/site/mods/2547">Nexus Mods</a> ❤</sub>

<p>❤️ Merci à <a href="https://github.com/mennogreg">@mennogreg</a>, <a href="https://github.com/Scarhead666">@Scarhead666</a> et <a href="https://github.com/MrMicko">@MrMicko</a> pour leur soutien au développement de RTX Encore.</p>

</div>

## Dernière version 2.8.0

Ajoute Flow Scale, qui réduit le coût GPU de la génération d’images ajoutée, et deux moteurs spatiaux. La mise à jour corrige aussi un blocage au démarrage et un ralentissement qui pouvait s’aggraver au fil des parties DirectX 12.

**[Télécharger la 2.8.0](https://github.com/SilyNoMeta/rtx-encore/releases/tag/v2.8.0)** · [Notes de version](CHANGELOG.fr.md#280) · [Hub](https://github.com/SilyNoMeta/rtx-encore-hub/releases/latest)

> [!IMPORTANT]
> RTX Encore est un mod indépendant et expérimental. Il n'est ni affilié à NVIDIA ni approuvé par NVIDIA.
> Il se charge dans le jeu : ne l'utilisez pas dans un jeu en ligne ou protégé par un anti-triche, où il peut être
> bloqué ou faire signaler un compte. Sauvegardez chaque fichier que vous remplacez.

### Rappel des versions précédentes

| Version | Ce qu’elle apportait |
| :--- | :--- |
| **[2.7](CHANGELOG.fr.md#270)** | Ray Reconstruction Performance en DirectX 12 et Vulkan, protection affinée pour le preset C de DLSS-G, Neural Rendering Pre-SR avec Ray Reconstruction. |
| **[2.6](CHANGELOG.fr.md#260)** | Premier profil Ray Reconstruction accéléré pour RTX 30, correctif du Neural Rendering DirectX 12 avec ReShade. |
| **[2.5](CHANGELOG.fr.md#250)** | Mise à l’échelle spatiale MWSR, prise en charge élargie de XeSS et XeFG sous Vulkan, pilotes NVIDIA 621.35, 621.40 et 621.47. |
| **[2.4](CHANGELOG.fr.md#240)** | Placement NR par passe, FXAA/SMAA avec HDR en DirectX et Vulkan, échelle DLSS personnalisée jusqu’à 33 %, choix de la version du mod dans le Hub, menu en coréen (2.4.2). |
| **[2.3](CHANGELOG.fr.md#230)** | NR sur l’image finale, vecteurs de mouvement du jeu par défaut, nouvelle Console en jeu, FSR 1 avec HDR. |
| **[2.2](CHANGELOG.fr.md#220)** | NVIDIA Image Scaling (NIS) pour les jeux sans DLSS, FXAA/SMAA en option, overlay personnalisable, XeFG sur RTX 20. |
| **[2.1](CHANGELOG.fr.md#210)** | Cadence régulière du jeu pour un XeFG X3–X6 plus fluide, profondeur et mouvement du jeu pour la génération d’images ajoutée en DirectX 11 et Vulkan. |

Des questions, des réglages à comparer ou des résultats à partager ? [Rejoindre le Discord](https://discord.gg/Zwmq4Xc2Br). Toutes les versions sont dans le [journal complet](CHANGELOG.fr.md).

### Ray Reconstruction Performance

Testé dans The Witcher 3 sur une RTX 3070 Ti Laptop GPU. Utiliser **DirectX 12**, un pilote NVIDIA **R580 ou plus récent**, **Ray Reconstruction**, le preset **F**, DLSS **Équilibré** et une sortie **2560 × 1440**. Le profil reconnaît la variante exacte du runtime DLSS Ray Reconstruction 310.9.16.0 utilisée par cette installation du jeu. D’autres variantes portant le même numéro peuvent revenir au mode standard.

Sous Vulkan, testé dans **DOOM: The Dark Ages** sur une RTX 3070 Ti Laptop GPU avec le preset F et le runtime DLSS Ray Reconstruction compatible. L’optimisation est restée active à 1280 × 720 et 1600 × 900, y compris lors de changements en jeu. Le test Vulkan vérifiait l’activation. Les gains de performances restent à mesurer.

**Ray Reconstruction Performance (expérimental)** est activé par défaut. Choisissez **F (RR2)** dans **Preset du modèle RR** et redémarrez si vous modifiez l’option. Pour utiliser le Ray Reconstruction standard, désactivez l’option dans le jeu ou réglez `rrPerformance` sur `false` à côté de `dlssRrPreset` dans `rtx-encore.jsonc`. RTX Encore migre la valeur précédente de `rrEncore192`.

## Jeux sans DLSS : reconstruction, Neural Rendering et génération d'images

Beaucoup de jeux n'ont aucun DLSS. RTX Encore leur apporte **NVIDIA DLSS Super Resolution ou DLAA, Intel XeSS, la mise à l’échelle spatiale, le Neural Rendering et la génération d'images**, à partir de l'image qu'ils affichent, en **DirectX 11, DirectX 12 et Vulkan**, sans ReShade ni aucun autre outil. Le jeu n'a pas besoin de DLSS, de vecteurs de mouvement ni de sa propre génération d'images.

| | |
| :--- | :--- |
| 🔍 **Reconstruction** | **DLSS** ou **XeSS**, en DLAA à la résolution du jeu ou agrandi jusqu'à celle de l'écran. Ou un moteur spatial sans runtime DLSS ni Intel : **MWSR Performance**, **MWSR Quality**, **SGSR v1** (SDR uniquement), **NIS** ou **FSR 1**, avec SMAA ou FXAA en option. |
| ✨ **Neural Rendering** | Le NR de NVIDIA sur l'image affichée, avec tous les réglages NR de RTX Encore. |
| 🎞️ **Génération d'images** | **DLSS Frame Generation** X2 à X6 en DirectX 11, DirectX 12 et Vulkan ; **Intel XeFG** jusqu'à X6 en DirectX 12 (Tensor Cores), Vulkan (HDR10 compris) et DirectX 11. Changez le multiplicateur en jouant. |
| 🧭 **Estimation du mouvement** | Les vecteurs du jeu quand Encore peut les capturer, sinon l'estimation de RTX Encore, la méthode shader de vort_Motion ou NVIDIA Optical Flow. **Flow Scale** réduit la résolution de l'estimation pour économiser du temps GPU. |

Appuyez sur **Inser**, puis choisissez le **Moteur** dans Reconstruction et Génération d’images. Les intégrations natives conservent **Jeu**. [Installation, prérequis et limites](docs/GAMES-WITHOUT-DLSS.fr.md).

| 🎞️ **[Génération d’images](docs/FRAME-GENERATION.fr.md)** | 🌀 **[Smooth Motion](docs/SMOOTH-MOTION.fr.md)** | ✨ **[Neural Rendering](docs/NEURAL-RENDERING.fr.md)** | 🎮 **[Jeux sans DLSS](docs/GAMES-WITHOUT-DLSS.fr.md)** |
| :--- | :--- | :--- | :--- |
| Choisissez le multiplicateur dans les jeux compatibles. | Interpolation pour les jeux sans FG natif. | Ajustez l’image avec des réglages NR indépendants. | DLSS, XeSS, NR et génération d'images là où le jeu n'en a pas. |

## Lancer le jeu

Installez avec **[RTX Encore Hub](https://github.com/SilyNoMeta/rtx-encore-hub)**, choisissez votre jeu, puis appuyez sur **Inser** en jeu. Installation manuelle ? [Les quatre étapes sont ici](#démarrage-rapide).

<details>
<summary>Moteurs expérimentaux et aide</summary>

XeSS, XeFG et l’adaptateur XeFG natif → DLSS FG sont expérimentaux et exigent des entrées et runtimes compatibles. Dans Mirage, choisissez DLSS-FG dans Encore, redémarrez, puis activez le FG Intel dans le jeu. Le FSR reste natif. [Guide des moteurs](docs/INTEL-ENGINES.fr.md). En cas de problème, préparez un diagnostic depuis la page Santé du Hub, relisez-le, puis joignez-le à une [issue](https://github.com/SilyNoMeta/rtx-encore/issues/new/choose).

</details>

## Ce qu'il fait

| | Fonction | En bref |
| :---: | :--- | :--- |
| 🧪 | **[Moteurs Intel (expérimental)](docs/INTEL-ENGINES.fr.md)** | Reconstruction XeSS ou génération d’images XeFG avec XeLL, selon les entrées du jeu et les runtimes compatibles. Désactivés par défaut. |
| 🔆 | **[Netteté à chaud](docs/SUPER-RESOLUTION.fr.md)** | Off / Game / Custom, après reconstruction et NR. Custom de 0 à 100 %, défaut 30 % ; rendu et fonctionnement Vulkan encore à valider. |
| 🎞️ | **[Génération d'images X2 à X6](docs/FRAME-GENERATION.fr.md)** | DLSS Multi Frame Generation sur RTX 20, 30 et 40, dans les jeux à génération DLSS ou Intel native compatible. Multiplicateur fixe, mode Dynamique avec une fréquence cible, ou choix laissé au jeu. |
| 🛡️ | **Images générées plus propres** | Protection contre les déchirures sur la géométrie fine (grillages, câbles, feuillages) et contre les défauts dans les ombres en mouvement ; interface et texte nets. |
| ⚡ | **Génération d'images plus légère** | Une option de performance qui réduit le coût GPU de chaque image générée sans changer l'image : sur RTX 4090, 34 % de temps GPU en moins par image générée en 1080p X2 et 16 % en 1080p X6. **Flow Scale** réduit aussi le coût de l'estimation du mouvement pour la génération ajoutée, avec moins de précision aux valeurs basses. |
| 🌀 | **[Smooth Motion](docs/SMOOTH-MOTION.fr.md)** | L'interpolation d'images du pilote NVIDIA, y compris sans DLSS : DirectX 11, DirectX 12 et Vulkan sur RTX 30, **expérimental sur RTX 20** en DirectX 12, avec des [versions précises du pilote](docs/SMOOTH-MOTION.fr.md). Cadencement Low Latency facultatif en DirectX 12 (expérimental). Désactivé par défaut. |
| ✨ | **[Neural Rendering](docs/NEURAL-RENDERING.fr.md)** | NR sur RTX 20, 30 et 40, avant ou après la Super Resolution, ou sur l’image finale. Une à quatre passes avec leur style et leur placement, résolution NR indépendante du DLSS, prise en charge du HDR. Expérimental, désactivé par défaut. |
| 💡 | **[Ray Reconstruction Performance](#ray-reconstruction-performance)** | Un Ray Reconstruction plus rapide sur RTX 30 avec le preset F et un runtime compatible, en DirectX 12 et Vulkan. Expérimental, actif par défaut. |
| 🎮 | **[Jeux sans DLSS](docs/GAMES-WITHOUT-DLSS.fr.md)** | DLSS, XeSS ou mise à l’échelle spatiale, Neural Rendering et génération d’images (DLSS Frame Generation ou Intel XeFG, X2 à X6) à partir de l’image affichée, en DirectX 11, DirectX 12 et Vulkan. Expérimental, désactivé par défaut. |
| ⚡ | **[XeSS et XeFG sur les Tensor Cores NVIDIA](docs/INTEL-ENGINES.fr.md)** | Deux options expérimentales séparées pour XeSS et XeFG, y compris dans les jeux DirectX 12 qui intègrent un XeSS compatible. Désactivées par défaut ; le badge **Tensor Cores** indique un chemin actif. Disponibilité et validation en jeu varient selon le chemin, le pilote et le GPU. |
| 🎛️ | **[Menu et overlay intégrés](docs/MENU-AND-OVERLAY.fr.md)** | Appuyez sur **Inser** dans le jeu : tous les réglages, l'état de chaque fonction, et un overlay avec la fréquence d'images, le multiplicateur, la régularité des images, le GPU et la VRAM. DirectX 11, DirectX 12 et Vulkan, en douze langues. |
| 🚀 | **[Fast super resolution sur RTX 30](docs/SUPER-RESOLUTION.fr.md)** | Un DLSS Super Resolution plus rapide pour RTX 30 dans les jeux DirectX 12 avec le preset M ou L : environ 16 à 20 % de temps GPU en moins par image upscalée sur le système mesuré, pour une image très proche de l'originale. Désactivée par défaut. |
| 🔍 | **Résolution de rendu DLSS** | Choisissez DLAA, Ultra (75 %), Qualité, Équilibré, Performance, Ultra Performance ou une échelle personnalisée dans les jeux qui utilisent déjà DLSS. |
| 🧩 | **Un seul fichier universel** | `rtx-encore.dll` prend le nom que le jeu charge (`version.dll`, `dinput8.dll`, `winmm.dll`, `dxgi.dll` et quinze autres) ou s'installe comme plugin `.asi`. |

## Neural Rendering pensé pour Ampere

RTX Encore optimise le traitement NR de NVIDIA et utilise la précision Fast par défaut sur RTX 20 et RTX 30, avec de petites différences d’image ; choisissez Exact pour le rendu d’origine. La résolution NR est indépendante du DLSS et chacune des une à quatre passes garde ses réglages de rendu. [Voir les réglages et mesures](docs/NEURAL-RENDERING.fr.md).

## Matériel pris en charge

| Carte | Génération d'images | Smooth Motion | Neural Rendering |
| :--- | :---: | :---: | :---: |
| RTX 40 | ✅ | fourni par NVIDIA | ✅ |
| RTX 30 | ✅ | ✅ | ✅ |
| RTX 20 | 🧪 expérimental | 🧪 expérimental ([DirectX 12, pilotes listés](docs/SMOOTH-MOTION.fr.md#rtx-20)) | 🧪 expérimental |

RTX Encore est fait pour les RTX 20, 30 et 40 ; les RTX 50 tiennent la génération d'images et Smooth Motion de
NVIDIA. Détails, API graphiques, pilotes et notes par jeu : **[Compatibilité](docs/COMPATIBILITY.fr.md)**.

## Installer et mettre à jour avec RTX Encore Hub

**[RTX Encore Hub](https://github.com/SilyNoMeta/rtx-encore-hub)** est le compagnon Windows de RTX Encore : la façon la plus simple d'installer le mod, et
de le tenir à jour avec les fichiers NVIDIA qui vont avec.

| | Avec le Hub |
| :---: | :--- |
| 🎮 | **Vos jeux au même endroit.** Les jeux Steam, Epic et GOG sont trouvés tout seuls, et la fiche de chaque jeu dit ce que RTX Encore peut y faire sur votre carte et votre pilote. |
| 📦 | **Les bons fichiers NVIDIA, pris pour vous.** Les versions de DLSS et de Streamline les plus récentes que ce RTX Encore prend en charge, les plugins Streamline restant un jeu complet, et le fichier Neural Rendering de NVIDIA téléchargé et vérifié. Beaucoup de problèmes signalés viennent de fichiers DLSS ou Streamline restés anciens. |
| 🔄 | **Des mises à jour en un clic.** Un nouveau RTX Encore est annoncé avec ses notes, **Tout mettre à jour** met à jour tous les jeux, et le Hub se met à jour lui-même. |
| ↩️ | **Un retour arrière.** Chaque fichier remplacé est sauvegardé d'abord, et **Restaurer le jeu** remet le jeu comme il était. |
| 🎚️ | **Des réglages expliqués.** Un formulaire pour le fichier de réglages, où ce qui n'a pas d'effet sur votre carte est grisé. |
| 🩺 | **Une première vérification.** **Lancer et vérifier** observe la première minute du jeu et dit si le mod s'est chargé. |
| 👥 | **Des profils de la communauté.** Des réglages par jeu partagés par d'autres joueurs, classés pour votre machine, à importer avec un retour arrière, ou à partager. Expérimentaux. |

Téléchargez le Hub stable depuis **[ses publications](https://github.com/SilyNoMeta/rtx-encore-hub/releases)**, en installateur ou ZIP portable. L’installation manuelle, ci-dessous, reste disponible.

## Démarrage rapide

Le plus simple est **[RTX Encore Hub](https://github.com/SilyNoMeta/rtx-encore-hub)** : installez-le, ouvrez la fiche du jeu et appuyez sur **Installer**. À la main :

1. Téléchargez la **[dernière version](https://github.com/SilyNoMeta/rtx-encore/releases)** et extrayez-la.
2. Copiez `rtx-encore.dll` à côté de l'exécutable du jeu et renommez-le `version.dll`.
3. Lancez le jeu. Le menu s'ouvre une fois au premier lancement ; **Inser** le rouvre.
4. Activez DLSS Frame Generation dans les réglages du jeu. S'il l'était déjà, désactivez-le puis réactivez-le. Dans un
   jeu sans DLSS, activez plutôt ce que vous voulez dans le menu : voir **[Jeux sans DLSS](docs/GAMES-WITHOUT-DLSS.fr.md)**.

Autres noms de fichier, plugin `.asi`, mise à jour et désinstallation : **[Installation](docs/INSTALLATION.fr.md)**.

> [!TIP]
> Commencez avec les réglages par défaut : le jeu, ou NVIDIA Profile Inspector, choisit le multiplicateur. Sur une
> carte de 8 Go, X2 ou X3 (ou X4 avec des textures Élevées ou Moyennes) est un point de départ plus sûr.

### Composants pour une installation manuelle

RTX Encore est fait et testé avec ces composants exacts, dans tous les jeux ; le Hub les met en place. À la main, prenez ces fichiers, puis relancez le jeu :

| Pour | Fichiers | Téléchargement | Où les mettre |
|---|---|---|---|
| DLSS Frame Generation 310.9.16 et Streamline 2.14.16 | `nvngx_dlssg.dll` et les fichiers `sl.*.dll`, dans `bin/x64` (pas `development`) | [SDK NVIDIA Streamline 2.14.16](https://github.com/NVIDIA-RTX/Streamline/releases/download/v2.14.16/streamline-sdk-v2.14.16.zip) (tout le dossier `bin/x64` convient) | à côté de l'exécutable du jeu, ou à la place des copies du jeu là où il les range |
| DLSS / DLAA et Ray Reconstruction 310.9.16 | `nvngx_dlss.dll`, `nvngx_dlssd.dll` | [SDK NVIDIA DLSS 310.9.16](https://github.com/NVIDIA/DLSS/tree/v310.9.16/lib/Windows_x86_64/rel) | à côté de l'exécutable du jeu, ou à la place des copies du jeu là où il les range |
| Neural Rendering 310.9.16 | `nvngx_dlssnr.dll` | [nvngx_dlssnr-310.9.16.zip](https://encore-dl.nometa.fr/nvngx_dlssnr-310.9.16.zip) | à côté de la DLL de RTX Encore |
| XeSS-SR 2.0.2.68, XeFG 1.3.1.78, XeLL 1.3.2.10 | `libxess.dll`, `libxess_fg.dll`, `libxell.dll`, dans `bin` | [SDK Intel XeSS 3.0.2](https://github.com/intel/xess/releases/download/v3.0.2/XeSS_SDK_3.0.2.zip) | à côté de la DLL de RTX Encore, ou dans `rtx-encore-runtimes\intel` à côté d'elle |

Dans les jeux sans DLSS ou sans génération d'images, seuls ces fichiers exacts sont utilisés, et le réglage **Moteur** du menu liste ce qu'il a trouvé. Dans un jeu Unreal Engine, les copies du jeu sont souvent dans un dossier `Plugins\...\ThirdParty\Win64` plutôt qu'à côté de l'exécutable.

## Commandes

| Raccourci | Action |
| :--- | :--- |
| `Inser` | Ouvrir ou fermer le menu |
| `Ctrl + Alt + 2…6` (pavé numérique également) | Multiplicateur fixe X2 à X6 |
| `Ctrl + Alt + Page préc. / Page suiv.` | Augmenter ou réduire le multiplicateur |
| `Ctrl + Alt + D` | Basculer entre les modes Fixe et Dynamique |
| `Ctrl + Alt + Haut / Bas` ou `Ctrl + Alt + Plus / Moins` (également `+` / `−` du pavé numérique) | Augmenter ou réduire la cible du mode Dynamique de 5 FPS (maintenir aussi `Maj` : 1 FPS) |
| `Ctrl + Alt + G` | Rendre le choix au jeu |
| `Ctrl + Alt + O` | Afficher ou masquer l'overlay |
| `Ctrl + Alt + P` | Déplacer l'overlay dans le coin suivant |
| `Ctrl + Alt + N` | Activer ou désactiver le Neural Rendering |
| `Ctrl + Alt + F9` | Enregistrer une rafale de captures SR (DirectX 12 ; activer d'abord la capture SR dans le menu) |

Ce sont les raccourcis par défaut ; chacun se change dans le menu. Ils n'agissent que lorsque la fenêtre du jeu a le focus.

## Documentation

| Guide | English | Français | 中文 |
| :--- | :---: | :---: | :---: |
| Installation, mise à jour, désinstallation | [Open](docs/INSTALLATION.md) | [Ouvrir](docs/INSTALLATION.fr.md) | [打开](docs/INSTALLATION.zh-CN.md) |
| Génération d'images | [Open](docs/FRAME-GENERATION.md) | [Ouvrir](docs/FRAME-GENERATION.fr.md) | [打开](docs/FRAME-GENERATION.zh-CN.md) |
| Super Resolution | [Open](docs/SUPER-RESOLUTION.md) | [Ouvrir](docs/SUPER-RESOLUTION.fr.md) | [打开](docs/SUPER-RESOLUTION.zh-CN.md) |
| Smooth Motion sur RTX 20 / 30 | [Open](docs/SMOOTH-MOTION.md) | [Ouvrir](docs/SMOOTH-MOTION.fr.md) | [打开](docs/SMOOTH-MOTION.zh-CN.md) |
| Neural Rendering | [Open](docs/NEURAL-RENDERING.md) | [Ouvrir](docs/NEURAL-RENDERING.fr.md) | [打开](docs/NEURAL-RENDERING.zh-CN.md) |
| Jeux sans DLSS | [Open](docs/GAMES-WITHOUT-DLSS.md) | [Ouvrir](docs/GAMES-WITHOUT-DLSS.fr.md) | [打开](docs/GAMES-WITHOUT-DLSS.zh-CN.md) |
| Intel XeSS et XeFG | [Open](docs/INTEL-ENGINES.md) | [Ouvrir](docs/INTEL-ENGINES.fr.md) | [打开](docs/INTEL-ENGINES.zh-CN.md) |
| Menu et overlay | [Open](docs/MENU-AND-OVERLAY.md) | [Ouvrir](docs/MENU-AND-OVERLAY.fr.md) | [打开](docs/MENU-AND-OVERLAY.zh-CN.md) |
| Fichier de réglages | [Open](docs/SETTINGS.md) | [Ouvrir](docs/SETTINGS.fr.md) | [打开](docs/SETTINGS.zh-CN.md) |
| Compatibilité | [Open](docs/COMPATIBILITY.md) | [Ouvrir](docs/COMPATIBILITY.fr.md) | [打开](docs/COMPATIBILITY.zh-CN.md) |
| Dépannage | [Open](docs/TROUBLESHOOTING.md) | [Ouvrir](docs/TROUBLESHOOTING.fr.md) | [打开](docs/TROUBLESHOOTING.zh-CN.md) |
| Journal des versions | [Open](CHANGELOG.md) | [Ouvrir](CHANGELOG.fr.md) | [打开](CHANGELOG.zh-CN.md) |

## Versions publiées

RTX Encore est distribué sous forme de versions prêtes à l'emploi sur cette page ; son code source n'est pas publié.
GitHub affiche le SHA-256 de chaque archive téléchargeable : comparez-le à celui des notes de version avant
d'installer.

La numérotation commence à 1.0.0. Les versions publiées auparavant sous le nom DLSSG-Transfusion, jusqu'à
`v1.4.5.3-rtx20-30-40`, ne sont plus distribuées ; la
[mise à niveau](docs/INSTALLATION.fr.md#mise-à-niveau-depuis-un-ancien-nom) conserve vos réglages.

## Signaler un problème

Ouvrez un [ticket](https://github.com/SilyNoMeta/rtx-encore/issues) en indiquant le jeu et son API graphique, votre
carte et la version du pilote, et le rapport que le menu copie pour vous (onglet **System**, bouton **Copy**).
Le [dépannage](docs/TROUBLESHOOTING.fr.md) donne les premières vérifications.

## Crédits

RTX Encore a commencé comme une suite de [DLSSG-Transfusion](https://github.com/TonyJoaca/DLSSG-Transfusion) de
TonyJoaca et est devenu depuis un projet à part entière. Il doit aussi beaucoup aux travaux de :

- [dashdogy/RTX40MFG-Unlock](https://github.com/dashdogy/RTX40MFG-Unlock) : recherche sur la génération d'images, rendu du menu et gestion des entrées ;
- [mavismmg/MFGAdaUnlock-RenoDx](https://github.com/mavismmg/MFGAdaUnlock-RenoDx) : recherche sur la qualité de la génération d'images ;
- [sdli1995/dlssg_for_sm86](https://github.com/sdli1995/dlssg_for_sm86) : recherche sur la génération d'images pour RTX 20 et RTX 30 ;
- [Intel XeSS](https://github.com/intel/xess) : interfaces SDK XeSS, XeFG et XeLL ;
- [maximedgoulet/FoveatedDLSS5](https://github.com/maximedgoulet/FoveatedDLSS5) : l’idée du Neural Rendering fovéal ;
- [janblade/OptiScaler F5](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass) pour l’idée des looks NR et de l’exposition automatique ;
- [Skynizz/optiscaler-dlss5](https://github.com/Skynizz/optiscaler-dlss5) pour l’idée des profils NR multipasses ;
- [jlrouzies-fr/DLSS5-Feeder](https://github.com/jlrouzies-fr/DLSS5-Feeder) : le Neural Rendering alimenté par l’image affichée, et sa validation du mouvement ;
- [vortigern11/vort_Shaders](https://github.com/vortigern11/vort_Shaders) (vort_Motion) : l’estimation du mouvement par shaders pour les jeux sans DLSS ;
- [linckosz/moonlight-web](https://github.com/linckosz/moonlight-web) (MWSR), de Bruno Martin : la mise à l’échelle spatiale MWSR ;
- [crosire/reshade](https://github.com/crosire/reshade) (add-on Generic Depth) : la façon de trouver le depth buffer dans lequel dessine un jeu ;
- [Dear ImGui](https://github.com/ocornut/imgui) d’Omar Cornut : la bibliothèque avec laquelle sont faits le menu en jeu et l’overlay ;
- [SMAA](https://github.com/iryoku/smaa) : Jorge Jimenez, Jose I. Echevarria, Belen Masia, Fernando Navarro et Diego Gutierrez ; [FXAA 3.11](https://github.com/GameTechDev/CMAA2) : NVIDIA, Timothy Lottes ;
- [Noto Sans SC](https://github.com/google/fonts/tree/main/ofl/notosanssc) : police du menu ;
- toutes les personnes qui testent une version et signalent un bug : plusieurs corrections n'existent que grâce à ces rapports.

Les composants inclus dans les versions publiées et leurs licences sont listés dans
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Avertissement

RTX Encore est fourni tel quel, sans garantie : vous l'utilisez à vos risques. La qualité d'image, la stabilité et
les performances varient selon le jeu, sa version, le pilote et le matériel. Les multiplicateurs élevés augmentent
la latence et l'occupation de la VRAM.

Les composants inclus dans les versions publiées gardent leur propre licence : voir
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), qui doit accompagner toute copie d'une version. NVIDIA, GeForce,
RTX et DLSS sont des marques de NVIDIA Corporation. Les logiciels NVIDIA et les jeux restent soumis à leurs propres
conditions ; aucun n'est inclus dans les versions publiées.
