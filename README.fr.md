<p align="center">
  <a href="README.md">简体中文</a> ·
  <a href="README.zh-Hant.md">繁體中文</a> ·
  <a href="README.en.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.fr.md"><b>Français</b></a> ·
  <a href="README.de.md">Deutsch</a>
</p>

<p align="center">
  <img src="docs/docs-hero.png" width="176" alt="QuadCut" />
</p>

<p align="center"><img src="docs/gold-qdir-fr.svg" width="289" height="51" alt="Hommage à Q-Dir" /></p>

<h1 align="center"><img src="docs/title-fr.svg" width="217" height="64" alt="QuadCut" /></h1>

<p align="center"><strong>Gestionnaire de fichiers à quatre volets · Windows</strong></p>

Quiconque a déjà trié des photos avec l'Explorateur Windows connaît ces allers-retours : copier dans une fenêtre, coller dans une autre, et quelques minutes plus tard on ne sait plus laquelle est laquelle. Choisir la seule image nette parmi des dizaines de rafales oblige à double-cliquer sur chacune, zoomer, puis refermer.

QuadCut étale tout cela sur un seul écran : quatre volets ouverts en même temps, on choisit à gauche, on dépose à droite ; jusqu'à 6 onglets par volet ; et une touche maintenue suffit pour voir un détail à 100 %. C'est aussi un gestionnaire à l'aise avec les photos et les images IA : sélectionnez un fichier et il vous donne la vitesse, l'ISO et l'ouverture, tout comme le modèle et le prompt des images IA.

---

## Quatre volets, un seul écran

Quatre, trois ou deux volets, commutable à tout moment, et chaque volet peut contenir plusieurs onglets. On choisit à gauche, on dépose à droite : `Ctrl+X` / `Ctrl+V` entre volets déplace les fichiers, sans passer son temps entre deux fenêtres de l'Explorateur. Les onglets se réordonnent par glisser, se déplacent vers un autre volet, ou se déposent dans la barre latérale pour devenir des favoris.

![Vue d'ensemble des quatre volets : barre latérale à gauche, onglets par volet, aperçu en bas à droite](docs/four-panes.jpg)

## Rechercher sur tout le PC d'un raccourci

![La recherche globale au centre de la barre de titre, les résultats dans la zone des volets](docs/search-en.png)

La zone de recherche occupe le centre de la barre de titre ; `Ctrl+F` y place le curseur à tout moment. Trois portées — **dossier actuel**, **inclure les sous-dossiers**, **tout l'ordinateur**. Les deux premières lisent le dossier en direct, donc toujours à jour ; « tout l'ordinateur » s'appuie sur un index que QuadCut construit lui-même, **sans aucun moteur tiers** — ni Everything, ni Windows Search.

Cet index est lu directement dans NTFS : le `$MFT` (table maître des fichiers) est parcouru une fois, 1,7 million de chemins avec tailles et dates en ressortent, puis sont mis en cache. Le chargement prend environ 2 secondes au démarrage, une requête répond en 100–200 ms. Aucun service, aucun processus résident — fermez QuadCut et il ne reste rien.

Les résultats sont classés par pertinence, pas par ordre alphabétique : une correspondance en début de nom passe devant ; `AppData`, `Windows`, `$Recycle.Bin` et `node_modules` — les repaires de copies homonymes — sont rétrogradés, et les fichiers de verrouillage Office en `~$` tombent en bas. Cherchez « MAC地址 » : le document voulu est dans les trois premières lignes, pas à la trentième.

Les résultats n'occupent que la zone des volets — la barre latérale reste visible et cliquable — avec les vraies icônes du système, des en-têtes triables et des colonnes redimensionnables. Double-cliquez sur un résultat : **le volet actif s'y rend avec le fichier déjà sélectionné**.

> La première recherche « tout l'ordinateur » construit l'index une fois : environ une minute en administrateur ; sans élévation, QuadCut parcourt les dossiers — plus lent, mêmes résultats. Ensuite, c'est instantané.


## Des thèmes qui reposent les yeux

![Le thème vert clair, reposant pour les yeux](docs/1.png)

Fixer le même gris pâle toute la journée est ce qu'il y a de plus fatigant. Cinq palettes — clair, sombre, vert reposant, blé chaud et fleur de cerisier — permettent de s'accorder à la lumière du jour et à l'humeur, pour trier et ranger plus longtemps sans se fatiguer les yeux. Le changement est immédiat et le choix est conservé après redémarrage.

## Mur de photos : un dossier d'un coup d'œil

La vue vignettes devient un mur de photos. Chaque image occupe sa propre proportion et chaque rangée est remplie bord à bord, avec un joint d'un pixel — aucun recadrage, aucun blanc, des dizaines de photos par écran. Les dossiers et documents gardent leur icône et une ligne de nom ; les photos restent muettes — passez à la vue grandes icônes si vous cherchez un nom.

Pendant le décodage d'une vignette, une placeholdérisation pâle (montagne et soleil) remplace l'icône bleue de document, pour qu'un dossier plein de RAW ne devienne pas un mur de bleu.

![Le mur de photos : une mosaïque en colonnes, chaque photo à la hauteur de son ratio, joints de 2 px](docs/photowall.jpg)

## Vérifier la netteté : Ctrl pour le 100 %

![Maintenir Ctrl pour un affichage à 100 %, avec les données EXIF à droite](docs/2.png)

Vérifier la netteté de 30 photos en rafale ? Inutile de s'arracher les cheveux. Maintenez `Ctrl` sur l'aperçu et l'image s'affiche aussitôt à 100 % des pixels réels ; un clic du milieu l'épingle pour qu'elle reste après avoir relâché. C'est la façon la plus directe de juger si une photo est nette.

Sans ouvrir de visionneuse : sélectionnez une photo et le panneau de droite liste les dimensions, le boîtier et l'objectif, tandis que la barre d'état indique la vitesse, l'ISO et l'ouverture. RAW pris en charge ; tri par date de prise de vue, affichage des images seules et rotation des JPEG sur place (marqueurs seulement, sans recompression) sont dans le menu.

## L'IA en un coup d'œil

![Modèle, sampler, étapes et prompt d'une image IA](docs/ai.png)

Pas besoin de lancer votre logiciel d'IA pour consulter les paramètres : le modèle, le sampler, les étapes, le CFG et le prompt positif que ComfyUI et A1111 / SD.Next inscrivent dans les PNG s'affichent dès la sélection, avec un bouton à côté pour copier le tout. Retrouver « comment cette image a-t-elle été faite » prend désormais une seconde ; même un workflow de simple agrandissement indique quel modèle d'upscale a servi.

---

## Renommage par lot

![Fenêtre de renommage par lot](docs/4.png)

Sélectionnez quelques fichiers, appuyez sur `F2`, écrivez `travail###` dans le modèle et vous obtenez `travail001`, `travail002`… Un aperçu du résultat s'affiche d'abord, et rien n'est modifié avant votre confirmation. Tout réussit, ou rien n'est touché.

## Agrandir d'un clic

![Cliquer sur le petit point en haut à droite pour agrandir un volet](docs/6.png)

Besoin soudain de se concentrer sur un seul dossier ? Un clic pour agrandir et vous avez l'espace. Chaque volet porte un petit point très discret dans son coin supérieur droit : un clic et ce volet occupe toute la zone de travail, les autres se réduisant à d'étroites bandes où ne reste qu'une icône ; recliquez sur le point, ou cliquez sur n'importe quelle bande, et tout revient exactement comme avant. Pour creuser un dossier parmi beaucoup, sans changer de disposition ni se rappeler où l'on avait glissé quoi.

## Des favoris qu'on ajoute et retire à volonté

![La grille de tuiles de la barre latérale et mes favoris](docs/sidebar-tiles.png)

Épinglez vos emplacements habituels dans la barre latérale pour y aller d'un clic ; masquez ceux dont vous n'avez pas besoin (Musique, Vidéos, un disque) par clic droit, et retrouvez-les avec un seul « tout afficher » — le masquage ne concerne que la barre, jamais un dossier sur le disque. La barre entière peut aussi passer à droite de la fenêtre, avec sa largeur, ses favoris et ses éléments masqués.

La barre elle-même est une grille de tuiles : icône au-dessus, nom en dessous, le nombre de colonnes suivant la largeur — deux au plus étroit, quatre au plus large.

## Un affichage qui suit votre écran

![Automatique (4K à 120 %) et paliers 100/120/150 %](docs/5.png)

Nouvel écran, mise à l'échelle modifiée, branchement sur un projecteur : plus besoin de fouiller les réglages. Le mode « Auto » par défaut calcule le bon ratio pour l'écran courant, et des paliers fixes 100 % / 120 % / 150 % sont là si vous préférez. Le texte et les icônes restent nets, sans devenir minuscules.

---

## Changez de logo quand vous voulez

![Huit palettes d'icônes](docs/31.png)

Marre du même logo ? Changez-le selon l'humeur : du bleu Guanlan éclatant au noir et blanc pur, en passant par rouge-bleu, noir-or, violet-or et rose. Huit palettes, et c'est l'icône du programme qui change, avec la barre de titre et la barre des tâches.

## Sept langues d'interface

![Menu des langues](docs/7.png)

简体中文, 繁體中文, English, 日本語, 한국어, Français, Deutsch. Au premier lancement, la langue du système est suivie automatiquement ; ensuite, on change quand on veut depuis le menu.

## Et ces petits plus

- **Favoris et envoi par clic droit** : clic droit sur un emplacement ou un favori → « Ouvrir dans un volet » et choisissez en haut à gauche / en bas à droite, sans glisser
- **Recherche** (`Ctrl+F`) : le dossier courant et tous ses sous-dossiers, avec les jokers `*` `?`
- **Accès par lettre** : tapez les premières lettres pour atteindre un fichier dans la liste
- **La barre d'adresse est aussi une zone d'exécution** : tapez `cmd` ou `notepad` pour le lancer ; un raccourci vers un dossier s'ouvre dans le volet au double-clic
- **Un œil sur les documents** : TXT (GBK inclus), première page des PDF, vignettes intégrées des PPTX / Word — sans ouvrir Office
- **Rafraîchissement au retour** : les fichiers copiés ailleurs sont là quand vous revenez, un `F5` économisé ; après une suppression, les flèches continuent depuis la sélection au lieu de revenir en haut
- **Éjection des disques externes** : un bouton juste à côté des clés USB et disques externes, sans chercher dans la zone de notification
- **Instance unique** : relancer ramène la fenêtre ouverte au premier plan au lieu d'en ouvrir une autre

---

## Téléchargement (1.9.2)

| Version | Taille | Système recommandé |
| --- | --- | --- |
| `QuadCut-1.9.2-win-x64.exe` (complète) | env. 70 MB | Windows 10 2004 (19041) ou supérieur (64 bits), sans runtime à installer |
| `QuadCut-1.9.2-win-x64-portable.zip` (complète) | env. 68 MB | Idem, à décompresser et lancer |
| `QuadCut-1.9.2-win-x64-lite.zip` (allégée) | env. 7,1 MB | Windows 10 2004 (19041) ou supérieur (64 bits), runtime .NET 6+ requis |

Téléchargement direct : [version complète](https://github.com/dungeonlee/QuadCut-win/releases/latest/download/QuadCut-1.9.2-win-x64.exe) · [version portable zip](https://github.com/dungeonlee/QuadCut-win/releases/latest/download/QuadCut-1.9.2-win-x64-portable.zip) · [version allégée zip](https://github.com/dungeonlee/QuadCut-win/releases/latest/download/QuadCut-1.9.2-win-x64-lite.zip)
Si Windows affiche « Windows a protégé votre PC » au premier lancement, cliquez sur « Informations complémentaires → Exécuter quand même ».

---

## Licence

Copyright © 2026 Michael. Tous droits réservés.

Utilisation gratuite, y compris pour des démonstrations et un usage quotidien dans des projets commerciaux.

Redistribution gratuite à l'identique autorisée, mais pas contre paiement, ni en tant que produit à vendre.

Modification, décompilation et rétro-ingénierie interdites, tout comme la redistribution de versions modifiées.

Fourni « en l'état », sans garantie ; l'auteur ne saurait être tenu responsable des dommages liés à l'utilisation.

Texte intégral dans le LICENSE de l'application (`LICENSE` / `LICENSE.txt` du paquet de publication).

---

## Autre plateforme

**Version macOS** → https://github.com/dungeonlee/QuadCut

Page du projet Windows → https://github.com/dungeonlee/QuadCut-win
