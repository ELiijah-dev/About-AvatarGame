# À propos — Avatar Game : Quest of the Elements

Ce dépôt ne contient pas de code. Il explique comment le jeu fonctionne, dans les grandes lignes,
pour que n'importe qui — joueur, curieux, autre développeur — puisse comprendre ce qui se passe
derrière l'écran. Le code et les détails techniques précis restent privés : voir
[AvatarGame](https://github.com/ELiijah-dev/AvatarGame) pour le jeu lui-même, ses captures
d'écran et le lien de téléchargement.

## Un travail de plusieurs mois, pas de quelques heures

Ce jeu n'est pas sorti d'un programme qui aurait tout généré en une poignée d'heures ou de
jours. Chaque système décrit plus bas — les animations, les éléments, le système de combat, la
progression des personnages — a été pensé, ajusté et corrigé pendant des mois, par une seule
personne. Tout ce qui apparaît à l'écran vient d'une idée précise, pas d'un résultat automatique.

Le but n'a jamais été de reproduire fidèlement la série ou d'en remplacer la logique. C'est un
projet de fan : comme un peintre qui s'inspire d'un sujet pour peindre sa propre toile, ce jeu
prend l'univers d'*Avatar* comme point de départ pour donner vie à une imagination personnelle —
un moteur de combat, des règles, des effets qui n'existent nulle part ailleurs que dans cette
version-ci.

## Comment un personnage prend vie : la feuille de sprites

Un personnage n'est pas un modèle 3D qui bouge tout seul. C'est une grande image contenant toutes
ses poses, rangée par rangée : rester immobile, courir, sauter, donner un coup de pied, lancer une
attaque, encaisser un coup, tomber au sol. Voici la feuille complète d'Aang :

![Feuille de sprites d'Aang](aang_feuille_de_sprites.png)

Pendant le jeu, le moteur affiche une case de cette image après l'autre, très vite (plusieurs fois
par seconde) : c'est ce défilement qui donne l'illusion du mouvement, exactement comme un dessin
animé classique image par image.

## La bibliothèque qui fait tourner ça : rsheet

Tout ce système d'animation repose sur [**rsheet**](https://github.com/ELiijah-dev/rsheet), une
bibliothèque Python écrite spécifiquement pour ce genre de problème, publiée séparément sur PyPI
(`pip install rsheet`) — un projet à part entière, générique, qui ne dépend pas de ce jeu et
pourrait servir à n'importe quelle animation 2D.

Concrètement, rsheet s'occupe de plusieurs étapes que ce jeu ne gère pas lui-même :

- **Détection automatique des cases.** Pas besoin de découper la feuille à la main ni de respecter
  une grille régulière : rsheet analyse l'image et retrouve tout seul où commence et où finit
  chaque pose, même sur une feuille irrégulière ou pleine de trous.
- **Suppression du fond.** La feuille d'origine a un fond plein ; rsheet le retire et enregistre le
  résultat dans un fichier « cache » pour ne pas avoir à refaire ce calcul à chaque lancement du
  jeu — c'est exactement ce que montre l'image suivante, reconnaissable à son suffixe
  `_rsheet_bg_cache` :

  ![Feuille mise en cache par rsheet](aang_feuille_cache.png)

- **Normalisation des tailles.** Une fois les poses découpées, elles n'ont pas forcément toutes
  exactement la même taille ou le même point d'ancrage ; rsheet uniformise ça pour que le
  personnage ne « saute » pas visuellement d'une pose à l'autre.
- **Préparation à l'avance (« baking »).** Les variantes les plus coûteuses à calculer — le
  personnage retourné pour regarder à gauche plutôt qu'à droite, par exemple — sont précalculées
  une fois pour toutes plutôt qu'à chaque image affichée, pour que le jeu reste fluide pendant un
  combat chargé en effets.
- **Lecture de l'animation.** Une fois tout ce travail fait, rsheet fournit directement l'objet qui
  joue la bonne suite d'images à la bonne vitesse.

Sans cette bibliothèque, chacune de ces étapes aurait dû être réécrite à la main pour chaque
personnage et chaque effet — c'est ce travail d'outillage, invisible à l'écran, qui a demandé une
bonne partie du temps de développement.

## Les effets et les éléments suivent le même principe

Un coup de poing, un mur de feu, une rafale d'air : ce ne sont pas des calculs physiques complexes,
mais le même principe que les personnages, traité par la même bibliothèque — une série d'images
jouées à la suite. Chaque élément a son propre dossier d'effets, chacun étant lui-même une petite
feuille de sprites :

![Dossier des effets de feu](dossier_element_feu.png)

![Dossier des effets d'air](dossier_element_air.png)

![Dossier des effets de terre](dossier_element_terre.png)

## Pourquoi on voit parfois de petits défauts

En zoomant sur une image isolée — une seule case de la feuille de sprites, à l'arrêt — on peut
repérer de petites imperfections : un contour légèrement irrégulier, une couleur qui bave un peu
sur les bords. Ce sont des traces du processus de génération des sprites.

En jeu, ces défauts deviennent pratiquement invisibles. Une image reste affichée seulement une
fraction de seconde avant d'être remplacée par la suivante : l'œil n'a pas le temps de s'attarder
sur un détail aussi fin, surtout en plein mouvement ou en plein combat. C'est le même principe qui
permet à un dessin animé de paraître fluide alors que chaque image, prise isolément, est parfois
imparfaite.

## Les arènes

Chaque nation a son arène, pensée pour correspondre à son élément : la pierre et les bannières
vertes du Royaume de la Terre, l'acier et les usines de la Nation du Feu, la glace et les canaux
de la Tribu de l'Eau, les hauteurs et les temples de pierre du Peuple de l'Air.

![Arène Royaume de la Terre](arene_terre.png)

![Arène Nation du Feu](arene_feu.png)

![Arène Tribu de l'Eau](arene_eau.png)

![Arène Peuple de l'Air](arene_air.png)

## Le résultat, en plein combat

Tout ce travail — détection des cases, fond retiré, tailles normalisées, variantes précalculées —
ne sert qu'à une chose : qu'un combat reste lisible et nerveux, avec plusieurs personnages et
plusieurs effets élémentaires affichés en même temps, sans ralentir.

![Combo en plein combat](combat_combo.png)

![Attaque de feu](combat_feu.png)

![Combo air et feu](combat_air.png)

## En résumé

Rien ici n'est magique : des images, rangées en séquences, détectées et préparées par une
bibliothèque dédiée (rsheet), jouées au bon rythme, avec des règles de jeu construites à la main
par-dessus. La partie la plus longue n'a pas été de faire *fonctionner* ce principe, mais de
l'outiller proprement, puis de l'ajuster personnage par personnage, effet par effet, jusqu'à ce que
le résultat ressemble à ce qui avait été imaginé au départ.
