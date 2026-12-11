# Compatibilité

NVIDIA 621.47 : pris en charge à partir de la 2.5.2, avec la même couverture que 621.40 : Smooth Motion sur RTX 20 (DirectX 12) et RTX 30/40/50, ainsi que les Tensor Cores expérimentaux XeSS/XeFG. Les fichiers du pilote ont été vérifiés hors ligne et le chemin Smooth Motion du pilote sondé sur une RTX 4090 en 621.47 ; la validation en jeu reste à faire.

NVIDIA 621.35 et 621.40 : pris en charge depuis la 2.5.1, avec la même couverture que 621.24 : Smooth Motion sur RTX 20 (DirectX 12) et RTX 30/40/50, ainsi que les Tensor Cores expérimentaux XeSS/XeFG. Les fichiers du pilote ont été vérifiés hors ligne et le chemin Smooth Motion du pilote sondé sur une RTX 4090 en 621.40 ; la validation en jeu reste à faire.

NVIDIA 621.14 : Smooth Motion accepte désormais les fichiers exacts du pilote sur RTX 20 (DirectX 12) et RTX 30 ; les RTX 40/50 conservent le chemin natif du pilote. Les Tensor Cores expérimentaux XeSS/XeFG admettent aussi ce pilote. Les vérifications de compatibilité portent sur les fichiers du pilote, sans installation. La validation en jeu sur 621.14 reste à faire ; cela ne couvre pas les pilotes inconnus.

*[English](COMPATIBILITY.md) · [中文](COMPATIBILITY.zh-CN.md)*

Ces notes consignent ce qui a été testé et observé. Elles ne valent pas certification : une mise à jour du jeu, un
autre pilote ou un autre mod peut changer le résultat.

## Intel XeSS et XeFG (expérimental)

XeFG ne permet pas d’ajouter la génération d’images à tous les jeux. Les facteurs élevés dépendent du runtime Intel accepté et de toute la configuration du jeu ; X5/X6 restent expérimentaux et cette bêta ne qualifie pas X6 en jeu. Un multiplicateur demandé, une dépendance installée ou un compteur d’images générées ne mesure ni le contenu réellement affiché ni la latence physique. Activer NR ou Smooth Motion pendant un essai XeFG ne rend pas cette combinaison qualifiée.

[Intel XeSS et XeFG (expérimental)](INTEL-ENGINES.fr.md)

## Cartes graphiques

| Carte | Génération d'images | Smooth Motion | Neural Rendering | Fast super resolution |
| :--- | :--- | :--- | :--- | :--- |
| RTX 40 | Prise en charge. DirectX 12 et Vulkan éprouvés sur une RTX 4090. | Fourni par NVIDIA | Pris en charge | Inactive |
| RTX 30 | Prise en charge. DirectX 12 éprouvé sur un RTX 3070 Ti Laptop. | Pris en charge avec les pilotes listés plus bas | Pris en charge | DirectX 12, mesurée sur un RTX 3070 Ti Laptop. Voir [plus bas](#versions-de-dlss-super-resolution). |
| RTX 20 | Expérimentale : pas encore validée sur une vraie carte RTX 20. | Expérimental dès 1.3.0 : 621.01 / 621.14 / 621.24 / 621.35 / 621.40 / 621.47 / DX12, V1 ou V2 | Expérimental | Inactive |

Les RTX 20 nécessitent le mod **1.3.0**, le pilote **621.01 / 621.14 / 621.24 / 621.35 / 621.40 / 621.47** et **DirectX 12** ; V1/V2 se choisit par jeu.

RTX Encore est fait pour les cartes RTX 20, 30 et 40. Les cartes GTX et celles d'autres fabricants ne sont pas
prises en charge.

## API graphiques

| Fonction | DirectX 11 | DirectX 12 | Vulkan |
| :--- | :---: | :---: | :---: |
| Génération d'images X2 à X6 | — | ✅ | ✅ (expérimental sur RTX 20 et RTX 30) |
| UI assist | — | ✅ | — |
| Fast super resolution (RTX 30) | — | ✅ | — |
| Smooth Motion (RTX 30) | ✅ | ✅ | ✅ |
| Neural Rendering | 🧪 | 🧪 | 🧪 |
| [NR en mode Image finale](NEURAL-RENDERING.fr.md#mode-present) | 🧪 (DLSS du jeu ou NIS/FSR 1 compatible, DirectX 11 sur 12 et génération d’images Encore compatibles) | 🧪 (DLSS du jeu, génération d’images et HUD séparé compatibles) | 🧪 (DLSS du jeu, génération d’images et HUD séparé compatibles) |
| [Jeux sans DLSS](GAMES-WITHOUT-DLSS.fr.md) : reconstruction DLSS ou XeSS, Neural Rendering | 🧪 | 🧪 | 🧪 |
| [Jeux sans DLSS](GAMES-WITHOUT-DLSS.fr.md) : génération d'images | 🧪 DLSS FG ou XeFG, X2 à X6 | 🧪 DLSS FG ou XeFG, X2 à X6 | 🧪 DLSS FG ou XeFG, X2 à X6 |
| Menu et overlay | ✅ | ✅ | ✅ |

La ligne Image finale répertorie les chemins logiciels expérimentaux. Leur validation en jeu reste à faire. Le [guide du mode Image finale](NEURAL-RENDERING.fr.md#mode-present) détaille les limites de Smooth Motion, NIS et des couches HUD séparées.

Neural Rendering sous Vulkan accepte les RTX 20, RTX 30, RTX 40 et RTX 50. La validation Vulkan sur des cartes
physiques avec une build officielle reste à faire sur RTX 20, RTX 40 et RTX 50 ; voir [Neural Rendering](NEURAL-RENDERING.fr.md).

Les jeux DirectX 9 et OpenGL ne sont pas pris en charge.

## Versions de DLSS Frame Generation

La génération d'images fonctionne avec ces versions du fichier `nvngx_dlssg.dll` du jeu :

`310.1.0` · `310.2.0` · `310.2.1` · `310.3.0` · `310.4.0` · `310.5.0` · `310.5.2` · `310.5.3` · `310.6.0` ·
`310.7.0` · `310.7.128` · `310.7.129` · `310.8.0` · `310.9.0` · `310.9.1` · `310.9.16`

- Toute autre version est laissée telle quelle : le jeu garde sa propre génération d'images.
- **310.9.0 et 310.9.1** conservent leurs correctifs de qualité et Fast frame generation. Sur RTX 20, utilisez
  un fichier 310.9.0, 310.9.1 ou 310.9.16 qualifié.
- **310.9.16** est le fichier que télécharge la bêta de l'application NVIDIA, et celui que livre le SDK
  Streamline 2.14.16 (les deux sont acceptés, avec les mêmes fonctions) ; c'est la seule version qui propose le
  preset C de génération d'images. **A/B utilisent Normal ; choisir C active automatiquement Lite après redémarrage.**
  Fast frame generation reste indépendant pour chaque preset. Le mode normal prend en charge les deux réglages de protection.
  Lite prend en charge la protection Affinée sur les GPU GeForce RTX séries 20, 30, 40 et 50 qualifiés sous DirectX 12 et Vulkan.
  La recomposition de l’interface est indisponible en Lite,
  et Fast frame generation utilise seulement les optimisations pertinentes pour Lite. Ces ajouts sont vérifiés
  localement, pas encore en jeu ; aucun gain de performance n'est mesuré pour Lite.
- Les autres fichiers DLSS du jeu (Super Resolution, Ray Reconstruction, ...) peuvent avoir n'importe quelle
  version.

## Versions de DLSS Super Resolution

**Fast super resolution (RTX 30)** fonctionne avec le `nvngx_dlss.dll` du jeu en version **310.9.x** ; **310.9.16**
est recommandée. Elle demande le preset **M** ou **L**. Toute autre version, et tout jeu non reconnu, garde la
super-résolution d'origine de NVIDIA, sans message. Voir
[Super Resolution](SUPER-RESOLUTION.fr.md#fast-super-resolution-rtx-30).

## Versions de Streamline

La prise en charge de Streamline dépend de la fonction. Les SDK Windows x64 disponibles de 1.0.0 à 2.14.1
ont été examinés hors ligne, y compris les fichiers de production et de développement lorsqu'ils sont publiés.
Cela ne valide pas en jeu chaque combinaison SDK/jeu/pilote.

| Fonction | Couverture examinée et limites |
| :--- | :--- |
| Contrôles Streamline | Demandent Streamline 2.x. L'interface Streamline 1.x n'est pas prise en charge. |
| MFG fixe au-delà de X2 | Reconnu dans les fichiers des SDK publiés 2.7.2, 2.7.30, 2.7.32, 2.8.0, 2.9.0, 2.10.0, 2.10.3, 2.11.1, 2.12.0 et 2.14.1, ainsi que dans les fichiers 2.14.16 que télécharge la bêta de l'application NVIDIA. Les SDK antérieurs ne sont pas qualifiés pour ces multiplicateurs. Un fichier DLSS Frame Generation pris en charge est également nécessaire. |
| Extension du DMFG natif | Fichiers officiels de production Streamline 2.11.1, 2.12.0, 2.14.1 et 2.14.16 qualifiés hors jeu. Le rythme varie selon la version ; une confirmation par jeu reste nécessaire. Les autres builds conservent leurs capacités natives. |
| MFG adaptatif Encore (DX12) | Fichiers officiels de production et de développement : 2.7.2, 2.7.30, 2.7.32, 2.8.0, 2.9.0, 2.10.0, 2.10.3. X2–X4 seulement, même si X5/X6 expérimental est activé. Nécessite une intégration de jeu compatible ; certaines anciennes intégrations restent exclues. Qualifié hors jeu, pas encore confirmé en jeu. |
| Forçage de la recomposition de l'interface | Les fichiers de production 2.11.1, 2.12.0, 2.14.1 et 2.14.16 sont qualifiés localement. Les demandes explicites d'activation/désactivation restent prioritaires ; une demande non spécifiée conserve le choix existant. Demande des données d'interface exploitables et une validation en jeu pour 2.14.16. Les autres builds gardent leur propre gestion. Cette fonction est distincte de UI assist. |
| Plafond Reflex | Versions de DLL 2.1.1–2.14.1, et 2.14.16 ; voir [Menu et overlay](MENU-AND-OVERLAY.fr.md#plafond-reflex-suggéré). |

Il n'existe pas de tag SDK public pour 2.13 ou 2.14.0 dans cet examen. Un numéro de version intermédiaire
ne suffit pas à établir la prise en charge de toutes les fonctions. Conservez les fichiers Streamline du jeu
ensemble ; ces notes ne recommandent pas de remplacer des fichiers individuellement.

**Consultez la disponibilité de chaque fonction dans le menu.** Les ajouts Streamline 2.14.16 et DLSS-G 310.9.16 restent à valider en jeu. Les anciennes versions offrent moins de fonctions ; un fichier plus récent non examiné n'est pas automatiquement compatible. Gardez un ensemble Streamline cohérent et compatible avec le jeu. Les presets SR/RR dépendent de leurs DLL et du pilote ; Neural Rendering exige spécifiquement 310.8.0 ou 310.9.16.

**DirectX 11 :** DLSS MFG et son mode Dynamique sont indisponibles. Le chemin distinct Smooth Motion produit uniquement du X2, sans bascule X3/X4. Ses exigences de GPU et de pilote restent applicables.

## Pilotes pour Smooth Motion

Smooth Motion sur RTX 30 accepte les pilotes NVIDIA **621.47**, **621.40**, **621.35**, **621.24**, **621.14**, **621.01**, **620.12**, **617.42**, **617.14**, **616.92**,
**616.64** et **591.86**, et aucun autre. Les **617.14** et **621.01** ont été vérifiés en jeu. Voir [Smooth Motion](SMOOTH-MOTION.fr.md).

## Fichier pour Neural Rendering

Neural Rendering demande le fichier `nvngx_dlssnr.dll` **310.8.0** ou **310.9.16** de NVIDIA, que vous fournissez ou que [RTX Encore Hub](https://github.com/SilyNoMeta/rtx-encore-hub) va chercher. Voir
[Neural Rendering](NEURAL-RENDERING.fr.md).

## Notes par jeu

| Jeu | API | Notes |
| :--- | :---: | :--- |
| Cyberpunk 2077 | DX12 | Génération d'images testée sur un RTX 3070 Ti Laptop. Fonctionne sous le nom `version.dll` ou comme plugin `.asi` ; voir [Installation](INSTALLATION.fr.md#cyberpunk-2077). |
| Black Myth: Wukong | DX12 | Génération d'images testée sur une RTX 4090. Neural Rendering confirmé par des utilisateurs. |
| No Man's Sky | Vulkan | Génération d'images testée sur une RTX 4090. **Désactivez Automatic UI recomposition** : dans ce jeu, il provoque des contours dédoublés quand la caméra bouge. Neural Rendering avec la génération d'images X2 confirmé en 1080p et 1440p. XeFG à la place du DLSS Frame Generation du jeu testé en X4 en HDR10 avec ReShade 6.8 installé (2.0.0) ; avec le jeu en **DLAA**, XeFG ne génère rien : choisissez un mode de qualité DLSS. XeSS Super Resolution fonctionne depuis la 2.0.0. |
| PEAK | DX12, DX11, Vulkan | Sans DLSS. [Jeux sans DLSS](GAMES-WITHOUT-DLSS.fr.md) testé sur une RTX 4090 dans les trois API : DLAA, upscaling 1440p vers 4K, Neural Rendering, DLSS Frame Generation X2 et X4 (DX12, Vulkan), XeFG X4 (DX12 avec Tensor Cores, Vulkan) et X2 (DX11). Unity : choisissez **Fenêtré**, pas Plein écran fenêtré, sous la résolution de l'écran. |
| The Sims 4 | DX11 | Sans DLSS. XeFG X2 et X3 testés sur une RTX 4090 en plein écran exclusif, affiché comme une fenêtre sans bordure, au-delà de 144 FPS sur un écran 144 Hz (2.0.0). |
| The Elder Scrolls V: Skyrim Special Edition | DX11 | Sans DLSS. XeFG X3 à X6 testé sur une RTX 4090 (2.0.0). |
| Football Life 2027 | DX11 | Sans DLSS. DLAA, upscaling 1440p vers 4K et Neural Rendering testés sur une RTX 4090 en HDR (2.0.0). Se fermait au lancement avec RTX Encore 1.6.0 et antérieurs : corrigé dans la 2.0.0. |
| DOOM: The Dark Ages | Vulkan | Génération d'images testée sur une RTX 4090. Le jeu garde son propre choix pour le traitement de l'interface, quel que soit le réglage. |
| Starfield | DX12 | Fonctionne avec UI assist activé ; un plantage au chargement d'une sauvegarde a été corrigé après le rapport d'un utilisateur. Avec Luma 2.0 (HDR natif), les images générées prennent un aspect en relief à franges rouges et cyan quand la caméra bouge, avec ou sans les derniers changements de RTX Encore : désactivez Luma ou sa sortie HDR. |
| Star Wars Outlaws | DX12 | Le jeu complet (Ubisoft Connect) se ferme au lancement quand le menu RTX Encore est attaché. **Mettez `"disableInGameMenu": true`** dans `rtx-encore.jsonc`, ou appliquez le profil communautaire du jeu dans [RTX Encore Hub](https://github.com/SilyNoMeta/rtx-encore-hub). Sans le menu, le jeu démarre avec la génération d'images jusqu'à X4, d'après deux utilisateurs ; changez les réglages dans le fichier ou avec le Hub. La démo fonctionne avec le menu. |
| The Witcher 3 | DX12 | Cheveux en ray tracing compatibles sur les versions du jeu 25575366 et 25646871 ; voir [Menu et overlay](MENU-AND-OVERLAY.fr.md#autres-commandes). |
| Manor Lords | DX12 | Smooth Motion observé en fonctionnement sur RTX 30 (pilote 617.14). |
| Shadows of Doubt | DX11 | Smooth Motion observé en fonctionnement sur RTX 30 (pilote 617.14). Neural Rendering confirmé par des utilisateurs. |
| Enshrouded | Vulkan | Smooth Motion observé en fonctionnement sur RTX 30 (pilote 617.14). Neural Rendering confirmé par des utilisateurs. |
| Bodycam, Palworld, Portal with RTX, Star Wars Zero Company | — | Neural Rendering confirmé par des utilisateurs. |

Dites-nous ce que vous observez dans d'autres jeux en ouvrant un
[ticket](https://github.com/SilyNoMeta/rtx-encore/issues) : jeu, API graphique, carte, pilote, et ce qui fonctionne
ou non.

## Autres outils

| Outil | Notes |
| :--- | :--- |
| ReShade, Special K | Laissez-leur leur `dxgi.dll` et donnez un autre nom à RTX Encore. ReShade n'est pas nécessaire pour le menu. |
| DXVK | Ne nommez pas RTX Encore `dxgi.dll` : DXVK fournit ce fichier. Le menu est dessiné dans sa sortie Vulkan. |
| OptiScaler | Une option dédiée existe pour les installations qui en ont besoin : voir [Génération d'images](FRAME-GENERATION.fr.md#fluidifier-x3--x4). |
| Cyber Engine Tweaks, RED4ext | Laissez-leur leurs fichiers sous leur nom. |
| NVIDIA Profile Inspector | En mode **Game decides**, le multiplicateur qu'il fixe est suivi. |

## Anti-triche et jeux en ligne

RTX Encore se charge dans le jeu. Les jeux protégés par un anti-triche peuvent refuser de démarrer, ou signaler le
compte. Ne l'y utilisez pas.
