# Fichier de réglages

*[English](SETTINGS.md) · [中文](SETTINGS.zh-CN.md)*

Tous les réglages se changent dans le [menu](MENU-AND-OVERLAY.fr.md) (**Inser**), ce qui est le plus simple. Cette
page s'adresse à ceux qui préfèrent modifier le fichier.

## Le fichier

- Nom : `rtx-encore.jsonc`, à côté du fichier du mod. Il est créé au premier lancement avec les valeurs par défaut.
- Format : JSON avec des commentaires `//`. Chaque clé porte un commentaire qui dit ce qu'elle fait ; certains
  éditeurs signalent les commentaires, le mod les lit sans problème.
- Les réglages sont regroupés en sections. La plupart s'appliquent en direct ; le commentaire indique quand il faut
  relancer le jeu.
- Le raccourci et la disposition du menu sont enregistrés dans le même fichier, dans sa section `menuState`.
- Un fichier de réglages laissé par une version antérieure est repris avec ses valeurs : voir
  [Installation](INSTALLATION.fr.md#mise-à-niveau-depuis-un-ancien-nom).

Aucune clé ne contient de chemin ni de commande : un fichier de réglages peut être partagé tel quel.

## Clés principales

### `renderingEngines` / `xefg`

| Réglage | Défaut | Effet |
| :--- | :---: | :--- |
| `reconstructionEngine` | `game` | `game` ou `xess` ; remplace le traitement Super Resolution/DLAA compatible par XeSS. Ray Reconstruction garde son moteur original. |
| `frameGenerationEngine` | `game` | `game`, `dlss-fg` ou `xefg`. Jeu conserve le FG natif ; DLSS-FG remplace le FG Intel natif qualifié par le DLSS FG NVIDIA ; XeFG remplace le DLSS FG compatible par Intel XeFG. Redémarrage requis. |
| `xessTensorCores` | `false` | Tensor Cores NVIDIA expérimentaux pour XeSS Super Resolution ; bascule à chaud au prochain calcul XeSS. Qualification initiale : RTX 4090, NVIDIA 621.01, DirectX 12 et runtime Intel fourni par le Hub. Les autres RTX 40, les RTX 30 et les RTX 50, avec NVIDIA 621.01 ou le hotfix 621.12, sont admises avec la même accélération compilée pour leur architecture, sans validation en jeu à ce jour. Une préparation refusée conserve le XeSS classique. |
| `xefgTensorCores` | `false` | Tensor Cores NVIDIA expérimentaux pour XeFG ; facteurs fixes X2–X6 dans la capacité initialisée. Bascule à chaud au renouvellement des commandes. Qualification initiale : RTX 4090, NVIDIA 621.01, DirectX 12 et runtime Intel fourni par le Hub. Les autres RTX 40, les RTX 30 et les RTX 50, avec NVIDIA 621.01 ou le hotfix 621.12, sont admises avec la même accélération compilée pour leur architecture, sans validation en jeu à ce jour. Une préparation refusée conserve le XeFG classique ; une erreur d’exécution impose un redémarrage. |
| `xefgMfg4VariablePacing` | `true` | Espacement expérimental des images XeFG au-delà de X2 ; le désactiver peut rendre les facteurs élevés indisponibles. |
| `xefgSourcePacing` | `true` | XeFG à partir de X3 : observe la cadence source sans limiter les images régulières. Essaie une correction uniquement en cas d'alternance courte/longue persistante et ne la conserve que si la régularité s'améliore avec une faible perte de FPS. Relâche progressivement la contrainte et restaure la cadence efficace si l'alternance revient ; s'applique à chaud. |
| `xefgSourcePacingMode` | `"auto"` | `auto` conserve la correction conditionnelle actuelle et son budget de perte mesurée de 4% des FPS de base. `manual` affiche le budget et les vérifications ci-dessous. Les changements s’appliquent à chaud et relancent la calibration. |
| `xefgSourcePacingLossPercent` | `4` | Budget manuel de perte des FPS de base, 0–30%. Avec les ajustements automatiques, c’est un maximum, pas une perte imposée. Sans eux, la valeur entière fixe une période à partir de la cadence mesurée sans régulation. |
| `xefgSourcePacingManualDetection` | `true` | Manuel uniquement : attendre une cadence durablement irrégulière avant d’intervenir. Désactivé : appliquer après calibration, même sur une cadence régulière. |
| `xefgSourcePacingManualAdjustments` | `true` | Manuel uniquement : conserver les vérifications du gain et le relâchement progressif. Désactivé : tenir le budget entier jusqu’à un changement des réglages ou du contexte. Les erreurs de présentation arrêtent toujours la correction. |
| `xefgUiHandling` | `interpolate` | `interpolate` ou `game` ; le traitement séparé de l’interface du jeu exige des entrées compatibles. |
| `xefgUiAlpha` | `unknown` | `unknown`, `straight` ou `premultiplied` ; laissez unknown si le format de l’interface est inconnu. |

La reconstruction peut passer de DLSS à XeSS en cours de jeu dans les jeux compatibles. En Vulkan, installez des runtimes Intel compatibles avant de lancer le jeu ; leur ajout ou remplacement demande un redémarrage. Redémarrez après un changement de moteur de génération d’images, d’espacement XeFG ou de réglage d’interface. Avec XeFG, changer la limite FPS demande aussi un redémarrage. Une limite FPS ne prouve pas la cadence des images source.

[Intel XeSS et XeFG (expérimental)](INTEL-ENGINES.fr.md)

### `frameGeneration`

| Clé | Défaut | Valeurs |
| :--- | :---: | :--- |
| `mode` | `"game"` | `"game"` (le jeu ou NVIDIA Profile Inspector décide), `"fixed"`, `"dynamic"` |
| `multiplier` | `4` | `2` à `6`, utilisé en mode fixe. `5` et `6` sont expérimentaux. |
| `overrideAutoFrameGeneration` | `true` | Uniquement si `mode` vaut `"game"`. Quand le jeu demande la génération d'images en mode Auto, NVIDIA vérifie en permanence si elle vaut le coup et peut la couper de lui-même, dans les scènes lourdes par exemple, alors que le menu l'affiche toujours active. `true` la demande en mode On : elle reste active tant que le jeu la veut ; de courtes pauses subsistent quand le jeu cesse de fournir ce dont elle a besoin (menus, cinématiques). `false` laisse NVIDIA décider. Les modes fixe et dynamique la gardent déjà active. Appliqué en direct. |
| `dynamicTargetFrameRate` | `0` | FPS visés en mode dynamique. `0` suit la fréquence de rafraîchissement de l'écran qui affiche le jeu. |
| `dynamicExperimental56` | `false` | Laisse le mode dynamique monter à X5 et X6. |
| `flipMeteringBypass` | `"auto"` | Fluidifier X3 / X4 : `"auto"`, `true` ou `false`. `true` : Streamline espace lui-même les images générées au lieu du pilote NVIDIA (DirectX 12 et Vulkan) ; `false` : le pilote s’en charge. `"auto"` : RTX Encore mesure comment les images générées arrivent à l’écran à partir de X3 et apprend ce dont ce jeu a besoin, écrit dans `flipMeteringLearned`. Relancez le jeu pour appliquer. Voir [Génération d’images](FRAME-GENERATION.fr.md#fluidifier-x3--x4). |
| `flipMeteringLearned` | `""` | Écrit par RTX Encore quand `flipMeteringBypass` vaut `"auto"` : `"bypass"` (Streamline cadence les images) ou `"metering"` (le pilote s’en charge). S’applique au prochain lancement ; videz-le pour mesurer de nouveau. |
| `dlssgQuickWarmup` | `true` | Raccourcit une attente de préchauffage DLSS-G qui peut provoquer des blocages d’environ 50 à 100 ms à l’arrivée dans le monde du jeu. Ne concerne qu’une version compatible de Streamline. Choisissez `false` si la génération d’images démarre avec des déchirures ou une cadence irrégulière. Relancez pour appliquer. |
| `frameGenerationWithoutGameFg` | `false` | Génération d’images pour les jeux qui n’en ont pas, à partir de l’image affichée : DLSS Frame Generation (DirectX 11, DirectX 12 et Vulkan) avec `frameGenerationEngine` `"game"` ou `"dlss-fg"`, Intel XeFG (DirectX 12, DirectX 11 et Vulkan) avec `"xefg"`. X2 quand `mode` vaut `"game"`, le multiplicateur quand il vaut `"fixed"`. Nécessite les fichiers de génération d’images à côté de l’exécutable du jeu, que le Hub installe ; désactivez Smooth Motion. Expérimental. Relancez pour appliquer. Voir [Jeux sans DLSS](GAMES-WITHOUT-DLSS.fr.md#génération-dimages). |

La compatibilité des runtimes NVIDIA n’exige plus que le fichier figure dans une liste prédéfinie. Une ancienne entrée `providerPatchPolicy` est ignorée. Les contrôles Intel restent inchangés. La compatibilité dépend toujours des fonctions disponibles dans le runtime et le jeu.

### `dlssSuperResolution`

| Clé | Défaut | Valeurs |
| :--- | :---: | :--- |
| `dlssRenderScale` | `"game"` | `"game"`, `"dlaa"`, `"ultra"`, `"quality"`, `"balanced"`, `"performance"`, `"ultra-performance"`, `"custom"` |
| `dlssCustomScale` | `67` | Pourcentage, `33` à `100`, avec `"custom"` |
| `fastSuperResolution` | `false` | RTX 30, DirectX 12 : DLSS Super Resolution plus rapide avec le preset M ou L, environ 16 à 20 % de temps GPU en moins par image upscalée sur le système mesuré, image très proche de l'originale. Inactive sur les autres cartes. Relancez pour appliquer. Voir [Super Resolution](SUPER-RESOLUTION.fr.md#fast-super-resolution-rtx-30). |
| `dlssWithoutGameDlss` | `false` | Jeux sans DLSS : DLAA ou upscaling sur l’image affichée, avec DLSS ou XeSS. Expérimental. Voir [Jeux sans DLSS](GAMES-WITHOUT-DLSS.fr.md). |
| `dlssWithoutGameDlssEngine` | `"dlss"` | `"dlss"`, `"xess"`, `"nis"`, `"fsr1"`, `"mwsr"` (MWSR Performance), `"mwsr-quality"` ou `"sgsr"` (Snapdragon GSR v1, SDR uniquement). XeSS va de 1x à 3x et nécessite les runtimes Intel. NIS, FSR 1, MWSR et SGSR font une mise à l’échelle spatiale sans runtime DLSS ou Intel. Appliqué à chaud. |
| `dlssWithoutGameDlssOutput` | `"game"` | `"game"` (DLAA à la résolution du jeu) ou `"screen"` (upscaling jusqu’à la résolution de l’écran ; le jeu en mode fenêtré à une résolution plus basse). |
| `fgFlowScale` | `100` | Résolution de l’estimation du mouvement pour la génération d’images ajoutée, de 33 à 100 % par axe. À 33, le moteur utilise un tiers de la largeur et de la hauteur. Réduire cette valeur peut économiser du temps GPU au prix d’une perte de précision. La sortie, les vecteurs du jeu, Smooth Motion et l’estimation partagée avec la reconstruction temporelle ou Neural Rendering conservent leur résolution. |
| `presentOpticalFlow` | `"game"` | Source de mouvement pour la génération d’images ajoutée, le mode NR Image finale et les jeux sans DLSS. `"game"` privilégie les vecteurs de mouvement capturés du jeu lorsqu’ils sont disponibles et se replie sur `"encore"`. `"encore"` utilise les shaders de RTX Encore, `"shader"` la méthode de vort_Motion, et `"quality"` ou `"fast"` NVIDIA Optical Flow. |

### `superResolutionInputs`

| Clé | Défaut | Valeurs |
| :--- | :---: | :--- |
| `srHdr` | `"game"` | `"game"`, `"on"`, `"off"` |
| `srAutoExposure` | `"game"` | `"game"`, `"on"`, `"off"` |

Ces réglages SR/DLAA communs suivent le moteur de reconstruction sélectionné. Redémarrage requis. Game conserve les indications du jeu. HDR on attend une entrée HDR linéaire, off une entrée LDR. Aucune conversion des couleurs ni activation du HDR de l’écran. Un forçage incorrect peut dégrader l’image. RR et la génération d’images restent inchangés.

L’exposition automatique peut aider le ghosting lié à l’exposition sans corriger tout le ghosting. DLSS peut l’imposer (preset L). XeSS ajoute un coût GPU et la déconseille en LDR. XeSS Vulkan LDR avec exposition manuelle reste non pris en charge. Un mode XeSS explicite refusé à l’initialisation conserve le fournisseur original sans lui appliquer le forçage. L’amélioration visuelle des modes forcés reste à valider.

Les anciennes clés DLSS/XeSS sont migrées selon le moteur de reconstruction sélectionné ; les clés communes ont priorité si elles existent.

### `superResolutionSharpening`

| Key | Default | Effect |
| :--- | :---: | :--- |
| `srSharpening` | `"off"` | Mode : `off` (défaut), `game` ou `custom`. Appliqué à chaud. |
| `srSharpness` | `30` | Force Custom : 0 à 100 %, défaut 30 %. 0 désactive l’effet. |
| `spatialSharpness` | `30` | Netteté de NIS, FSR 1 et MWSR de 0 à 100 %. Pour MWSR, 30 conserve sa netteté propre, 0 la supprime et 100 la double. Appliqué à chaud. |
| `spatialAa` | `"off"` | Anticrénelage facultatif autour de NIS, FSR 1 ou MWSR en DirectX 11. Choisissez `"off"`, `"smaa"` ou `"fxaa"`. Fonctionne en SDR et inclut le HUD. |
| `spatialAaPlacement` | `"before"` | `"before"` applique l’anticrénelage avant la mise à l’échelle spatiale à la résolution source et `"after"` l’applique à la résolution de sortie. NR Post-SR, NR Image finale et la génération d’images compatible suivent la mise à l’échelle spatiale et l’anticrénelage configuré. |
| `spatialAaQuality` | `"high"` | Qualité SMAA 1x : `"low"`, `"medium"`, `"high"` ou `"ultra"`. FXAA utilise un préréglage fixe. |

Elle se cumule avec la netteté ajoutée ensuite par le jeu. Une force élevée crée des halos et accentue le bruit. Le rendu dépend des traitements ultérieurs du jeu, y compris en HDR. Un format ou un chemin graphique non pris en charge laisse l'image inchangée. Les versions originales de DLSS antérieures à 2.5.1 gardent leur propre netteté ; la passe supplémentaire reste aussi inactive si cette version ne peut pas être identifiée. Vulkan et la qualité d'image en jeu ne sont pas encore validés.

### `dlssPresets`

Ces choix de modèles sont indépendants et demandent de **relancer le jeu**. SR/RR se trouvent dans
**Image quality → DLSS Super Resolution**, FG dans **Frame rate → Frame generation**. Ils ne changent ni la résolution de rendu,
ni le multiplicateur d'images, ni le preset NR.

| Clé | Défaut | Valeurs |
| :--- | :---: | :--- |
| `dlssSrPreset` | `"game"` | `"game"`, `"default"`, `"a"`–`"f"` (anciens), `"j"`, `"k"`, `"l"`, `"m"` |
| `dlssRrPreset` | `"game"` | `"game"`, `"default"`, `"a"`–`"c"` (anciens), `"d"`, `"e"`, `"f"` (RR2, DLL Ray Reconstruction 310.9.1 ou plus récente) |
| `rrPerformance` | `true` | `true` active Ray Reconstruction Performance sur RTX 30 avec le preset F et un runtime DirectX 12 ou Vulkan compatible. Redémarrez pour appliquer. |
| `dlssFgPreset` | `"game"` | `"game"`, `"a"`, `"b"`, `"c"` |
| `dlssFgLite` | `"game"` | Diagnostic uniquement, JSON : `"game"`, `"off"`, `"on"` |
| `dlssNrPreset` | `"b"` | Réseau de Neural Rendering avec `nvngx_dlssnr.dll` 310.9.16 : `"b"` (plus petit, bien plus rapide), `"a"` (le réseau de 310.8.0) ou `"auto"` (le choix du fichier, B). Un seul réseau avec 310.8.0. S'applique en direct. Le `nrPreset` des anciens fichiers est lu sous ce nom, avec sa valeur ; ses valeurs `0` à `3` sont encore lues. |

Pour les clés de preset, `"game"` conserve le choix du jeu. Les choix SR/RR s'appliquent à tous les modes de qualité, DLAA compris ;
`"default"` demande explicitement le choix par défaut de la DLL DLSS. Les modèles disponibles dépendent
de la DLL installée ; les réglages NVIDIA ou un modèle de repli peuvent prendre le dessus.
Choisir un preset RR n'active pas RR.
Avec DLSS Super Resolution **310.9.1.0** et **310.9.16.0**, le preset SR choisi dans Encore s'applique même si
le profil du pilote NVIDIA en impose un autre (310.9.1.0, ainsi que la 310.9.16.0 du SDK Streamline et du GitHub DLSS
de NVIDIA, n'ont pas les presets A à D).

Le choix du preset FG prend en charge les **binaires release NVIDIA DLSS-G** vérifiés individuellement ci-dessous :

- **310.6.0.0, 310.7.0.0, 310.7.128.0, 310.7.129.0**
- **310.8.0.0, 310.9.0.0, 310.9.1.0**
- **310.9.16.0**, le seul qui accepte le preset C

Le preset C est le mode performance plus rapide de NVIDIA pour la génération d’images, avec de légers compromis
sur la qualité d’image. Avec un autre binaire, un `"c"` enregistré est refusé et le choix du jeu est conservé.

**Le preset FG suffit : A/B utilisent Normal ; C active automatiquement Lite.** Fast frame generation reste
indépendant et peut rester activé avec chaque preset. Relancez le jeu après un changement de preset.

`dlssFgLite` est un **forçage réservé au diagnostic, uniquement dans le JSON**, absent des réglages du menu.
Laissez `"game"` pour suivre le preset choisi ou le jeu/pilote. Uniquement pour le diagnostic avec le fichier
310.9.16.0 qualifié individuellement, `"off"` force Normal et `"on"` force Lite, en priorité sur le preset.
Il faut relancer le jeu. Les autres binaires refusent ce forçage. Sur les GPU qualifiés, Lite applique la protection
si **Anti-tearing / anti-ghosting** est activé et que **Protection tuning** est réglé sur **Refined**.
La recomposition de l’interface est indisponible en Lite.
Fast frame generation utilise les optimisations adaptées au mode actif. Les ajouts pour 310.9.16 restent à valider
en jeu ; aucun gain de performance n'est établi pour Lite.

Cette liste concerne le forçage des presets ; la compatibilité générale de la génération d’images est plus large.
Le numéro de version seul ne garantit pas l’acceptation, et les variantes de développement sont exclues.
Les autres binaires conservent leur comportement et le journal indique le refus. A utilise la FG classique ;
B nécessite des entrées HUD-less/UI compatibles pour la recomposition de l'interface.
Le mod n'écrit pas dans les profils du pilote NVIDIA. Les détails de session indiquent les choix enregistrés,
ceux du lancement et si la demande FG a été acceptée ; ils ne prouvent pas quel modèle a été exécuté.
Laissez `"game"` pour conserver le comportement actuel.

### `neuralRendering`

| Clé | Défaut | Valeurs |
| :--- | :---: | :--- |
| `nrEnabled` | `false` | Active Neural Rendering. |
| `nrPlacement` | `"present"` | `"after-sr"` pour Post-SR, `"before-sr"` pour Pre-SR expérimental ou `"present"` pour le mode Image finale avant présentation, avec traitement séparé du HUD sur les configurations compatibles. `"present"` est indépendant de `nrWithoutGameDlss`, peut suivre NIS ou FSR 1 sous DirectX 11 compatible et a ses propres [prérequis](NEURAL-RENDERING.fr.md#mode-present). Remettez `"after-sr"` manuellement avant de revenir à une version sans le mode Image finale. |
| `nrPasses` | `1` | `1` à `4` |
| `nrLaterPassLocalTone` | `0` | Ton appliqué après la première passe, `0` à `2` |
| `nrResolution` | `"render"` | `"render"`, `"output"`, `"quality"`, `"balanced"`, `"performance"`, `"ultra-performance"`, `"custom"`. Pre-SR utilise toujours la taille de rendu. En mode Image finale, `"render"` prend pour base la taille de rendu du jeu ou, à défaut, la taille de sortie. |
| `nrResolutionScale` | `67` | Pourcentage de la taille de sortie, `33` à `100`, avec `"custom"` |
| `nrIntensity` | `1` | Intensité, `0` à `2` |
| `nrStyle` | `0` | `0` par défaut, `1` naturel, `2` cinématique |
| `nrPass1Style` … `nrPass4Style` | `"inherit"` | `"inherit"` (suit `nrStyle`), `"default"`, `"natural"`, `"cinematic"` |
| `nrLocalTone`, `nrLocalStructure` | `1` | `0` à `2` |
| `nrAutoMask` | `false` | Masque des personnages ; nécessaire pour `nrSkinStructure` |
| `nrSkinStructure` | `1` | `0` à `2` |
| `nrHdrExposure` | `1` | Jeux HDR : luminosité donnée à NR |
| `nrPrecision` | `"fast"` | `"exact"` ou `"fast"` (RTX 20 et RTX 30). Relancez pour appliquer. |
| `nrWithoutGameDlss` | `false` | Jeux sans DLSS : NR sur l’image affichée. Expérimental. Voir [Jeux sans DLSS](GAMES-WITHOUT-DLSS.fr.md). |

#### NR fovéal (expérimental)

Nécessite `nrEnabled`. Le NR travaille à pleine force au milieu de l'écran et plus légèrement vers les bords, là où l'œil s'attarde moins : c'est plus rapide, avec un effet NR plus doux près des bords de l'image. Dans le menu (**Image quality → Neural Rendering**), seuls l'interrupteur et le préréglage sont affichés ; les quatre valeurs derrière les préréglages sont dans **Foveated NR: custom values**. Appliqué en direct. Là où la fovéation ne peut pas tourner, le NR continue normalement.

| Préréglage | Effet |
| :--- | :--- |
| `"light"` | La plus grande partie de l'image à pleine force ; le gain le plus faible. |
| `"balanced"` | Le compromis par défaut. |
| `"strong"` | Le plus grand gain : +27 % de FPS moyen mesuré dans un jeu sur une RTX 3070 Ti Laptop, bords visiblement plus doux de près. |
| `"custom"` | Utilise les quatre valeurs ci-dessous. |

| Clé | Défaut | Effet |
| :--- | :---: | :--- |
| `nrFoveation` | `false` | Active le NR fovéal sur les chemins Post-SR et Image finale compatibles. |
| `nrFoveaPreset` | `"balanced"` | `"light"`, `"balanced"`, `"strong"` ou `"custom"`. |
| `nrFoveaWidth` | `55` | Avec `"custom"` : largeur du centre à pleine force, 1–100 % de l'écran. |
| `nrFoveaHeight` | `55` | Avec `"custom"` : hauteur du centre à pleine force, 1–100 % de l'écran. |
| `nrFoveaFalloff` | `8` | Avec `"custom"` : transition de chaque côté, 0–100 % de l'écran. |
| `nrFoveaEdge` | `50` | Avec `"custom"` : détail NR conservé sur les bords, 25–100 % ; plus bas est plus rapide et plus doux. |

#### Options de performance NR

Ces réglages se trouvent aussi dans **Image quality → Neural Rendering → Performance**. Voir
[Neural Rendering](NEURAL-RENDERING.fr.md#réglages-de-performance-sur-rtx-30) pour les mesures et les compromis
d'image. Les options propres à un moteur ne s'appliquent qu'au moteur indiqué ci-dessous ; changer de moteur ou
d'option lue au démarrage demande de relancer le jeu.

| Clé | Défaut | Gain et compromis |
| :--- | :---: | :--- |
| `nrPaddingAware` | `false` | Autorise une taille NR voisine plus petite, au plus 2 % de moins par axe, sans changer la taille de rendu DLSS. Fonctionne sur les chemins Post-SR et Image finale compatibles, y compris avec le NR fovéal. Peut changer l’image. S’applique en direct. |
| `nrMaxInFlight` | `0` | NVIDIA, DirectX 12 avec Reflex : `0` sans limite, `1` ou `2` images NR en attente ; la génération d'images active utilise au moins `2`. S'applique en direct ; effet sur les performances en jeu à vérifier. |

### `overlay`

| Clé | Défaut | Valeurs |
| :--- | :---: | :--- |
| `showOverlay` | `false` | Affiche l'overlay. |
| `overlayPosition` | `"top-left"` | `"top-left"`, `"top-right"`, `"bottom-left"`, `"bottom-right"` |
| `overlayFontSize` | `14` | Taille du texte en pixels, `10` à `32` |
| `overlayStyle` | `"card"` | `"minimal"` texte compact, `"card"` panneau unique, `"dashboard"` panneaux regroupés avec jauges d'utilisation, `"legacy"` lignes blanches historiques |
| `overlayLabels`, `overlayUnits` | `true` | Affiche séparément les noms des métriques et les unités. Désactivez les deux pour les valeurs seules |
| `overlayOpacity` | `75` | Opacité du fond, de `0` à `100` ; le texte reste lisible |
| `overlayGraph` | `false` | Intervalles récents de présentation des images source, en millisecondes |
| `overlayShowFps`, `overlayShowSourceFps` | `true` | FPS de sortie et FPS rendus/source, sélectionnables séparément |
| `overlayShowGpuLoad`, `overlayShowGpuTemperature`, `overlayShowGpuPower`, `overlayShowGpuClock`, `overlayShowGpuMemoryClock` | `false` | Cases indépendantes : charge, température, puissance, fréquence GPU et fréquence mémoire. Une clé absente reprend l'ancien réglage `overlayShowGpu` |
| `overlayShowCpu`, `overlayShowRam` | `false` | Charge CPU et mémoire physique de tout le système |
| `overlayShowNr`, `overlayShowFramePacing`, `overlayShowLatency`, `overlayShowVram`, `overlayShowVersions` | `false` | Métriques et détails des moteurs optionnels |

Choisissez un style et un préréglage de contenu dans le menu Overlay, puis ajustez
chaque métrique. Ces nouveaux styles et réglages sont actuellement disponibles
dans la build de développement `+overlay-studio`. Le Hub de développement associé
les propose seulement lorsque cette build est installée.

Un capteur indisponible affiche `--`, jamais un faux zéro. Les mesures GPU et VRAM
concernent toute la carte NVIDIA ; avec plusieurs GPU NVIDIA, le premier peut
différer de celui qui rend le jeu. Les chiffres CPU et RAM concernent le système.
Le graphe mesure la cadence de présentation source, pas les images générées ni le
temps de rendu GPU. Les FPS de sortie utilisent le multiplicateur FG observé ;
Smooth Motion ajoute une estimation nominale 2×. Les rapports Reflex et XeLL ne
mesurent pas la latence complète jusqu'à l'écran.

### `hudUi`

| Clé | Défaut | Valeurs |
| :--- | :---: | :--- |
| `autoUiRecomposition` | `true` | Traitement séparé de l'interface dès que le jeu fournit ce qu'il faut |
| `uiAssist` | `true` | DirectX 12 : construit la scène sans interface et la couche d'interface quand le jeu ne les fournit pas |
| `forceUiRecomposition` | `false` | Demande le traitement séparé même quand le jeu ne le demande pas |

### `nativeMenuFeatures`

| Clé | Défaut | Valeurs |
| :--- | :---: | :--- |
| `reflexFrameLimit` | `0` | `0` restaure les réglages Reflex du jeu ; `1` à `1000` demande un plafond FPS. Le comptage de FG dépend du jeu et du pilote |
| `reflexMode` | `game` | `game` (jeu), `on` ou `on-boost` : demande Reflex On / On+Boost, jamais plus bas que le jeu ; en direct, indépendant du plafond, suspendu en Dynamic et sous XeLL. Aucun gain de latence garanti |
| `vsync` | `game` | `game` : la V-Sync du jeu ; `off` : demande aux jeux DirectX de présenter sans V-Sync ; `on` : leur demande de présenter avec V-Sync, y compris quand le jeu grise sa V-Sync avec la génération d’images ou sur les portables où la V-Sync du panneau de configuration NVIDIA est sans effet. Un réglage forcé dans le panneau NVIDIA garde la priorité. Sans effet dans les jeux Vulkan ou avec XeSS-FG. `on` peut ajouter de la latence avec un multiplicateur élevé sur un écran 60 Hz. Appliqué en direct. Remplace `vsyncOff`, dont la valeur est reprise |
| `hairEnabled` | `true` | Cheveux en ray tracing compatibles, dans les jeux qui en ont. Relancez pour appliquer. |

### `compatibility`

| Clé | Défaut | Valeurs |
| :--- | :---: | :--- |
| `disableInGameMenu` | `false` | `true` n'attache pas le menu RTX Encore, pour les jeux qui le refusent (Star Wars Outlaws). La génération d'images continue de fonctionner ; changez les réglages dans ce fichier ou avec RTX Encore Hub. Redémarrez le jeu pour l'appliquer. |

### `diagnostics`

| Clé | Défaut | Valeurs |
| :--- | :---: | :--- |
| `logPerformance` | `false` | Écrit les temps d’image en CSV et les températures, la puissance et les raisons de limitation GPU dans le journal de session de `rtx-encore-logs` |
| `logFilesKept` | `3` | Journaux normaux conservés, plus autant de journaux d’exception, `1` à `100` |
| `logDxgiWrappers` | `false` | Enregistre chaque appel du jeu sur la swapchain du menu, avec le module appelant, dans les logs de session et d'exception. Pour les plantages après l'attache du menu. Redémarrez pour appliquer |
| `crashDetails` | `false` | Les logs d'exception ajoutent la mémoire des registres et la pile, et un plantage dans le jeu ou dans RTX Encore laisse un instantané mémoire `.dmp` (souvent des dizaines de Mo) dans `rtx-encore-logs`. Pour les rapports de plantage ; désactivez-le ensuite. Redémarrez pour appliquer |

### `keyboardShortcuts`

Chaque clé `hotkey…` prend une ou plusieurs combinaisons séparées par des virgules, par exemple
`"hotkeyFixed4": "Ctrl+Alt+4, Ctrl+Alt+Num4"`. Une valeur vide `""` désactive l'action.
`"disableKeybinds": true` désactive tous les raccourcis.

## Autres clés

Le fichier contient plus de clés que cette page n'en liste : Smooth Motion, les interrupteurs de qualité d'image et
de compatibilité, et les autres options de performance. Chacune a son commentaire dans le fichier et une
commande libellée dans le menu, qui est l'endroit recommandé pour les changer.

### `neuralRendering.passTuning`

Chacune des quatre passes NR possibles peut remplacer l’intensité, le ton local, la structure locale, la structure de peau et le masque de personnage, ou suivre la valeur globale. Les valeurs numériques vont de 0 à 2 ; le masque prend `inherit`, `true` ou `false`. Après la première passe, le ton hérité vient de `nrLaterPassLocalTone`. Une intensité à zéro laisse la passe tourner et ne supprime pas son coût GPU/VRAM.

| Clés | Défaut | Valeurs |
| :--- | :---: | :--- |
| `nrPass1Intensity` … `nrPass4Intensity` | `"inherit"` | `"inherit"`, 0–2 |
| `nrPass1LocalStructure` … `nrPass4LocalStructure` | `"inherit"` | `"inherit"`, 0–2 |
| `nrPass1LocalTone` … `nrPass4LocalTone` | `"inherit"` | `"inherit"`, 0–2 |
| `nrPass1SkinStructure` … `nrPass4SkinStructure` | `"inherit"` | `"inherit"`, 0–2 |
| `nrPass1AutoMask` … `nrPass4AutoMask` | `"inherit"` | `"inherit"`, `true`, `false` |


## 2.3.0

### Vecteurs de mouvement du jeu par défaut

Pour la génération d’images ajoutée aux jeux avec DLSS Super Resolution mais sans DLSS Frame Generation, Game motion vectors utilise les vecteurs disponibles du jeu en DirectX 12, DirectX 11 et Vulkan, avec repli automatique vers l’estimation RTX Encore. Ils alimentent aussi le NR Image finale compatible. Les choix explicites existants sont conservés. Les chemins DX11/Vulkan utilisant les entrées du jeu existaient déjà ; la 2.3.0 expose ce choix commun et en fait le défaut. Les cinq choix sont désormais affichés de façon cohérente dans le mod et le Hub.

### Looks NR et exposition

Sept looks sont disponibles dans le mod et le Hub : Standard, Discret, Naturel, Cinématique, Visages, Peau douce et Référence NVIDIA. Un look modifie l’apparence et remet les surcharges d’apparence par passe sur Global, sans changer le nombre de passes, les modèles, la résolution ni l’exposition. L’exposition NR propose Jeu, Automatique, Mesurée et Manuelle pour les entrées DLSS linéaires scène compatibles. Une nouvelle configuration utilise Automatique ; un fichier existant sans cette clé conserve Jeu.

### Cadence XeFG plus sélective

À partir de X3, le mode automatique attend des intervalles durablement irréguliers avant d’intervenir et conserve une correction seulement si elle améliore la régularité dans son budget de perte des FPS de base. Il relâche la contrainte et rétablit une correction efficace si nécessaire. Le mode manuel expose un budget de 0 à 30 %, la détection et les ajustements automatiques, à chaud. Le mode automatique utilise un budget de 4 %.
