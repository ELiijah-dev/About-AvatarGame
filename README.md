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

Pour savoir où coupe chaque case sur une image aussi large, le jeu a besoin de connaître les
coordonnées précises de chacune. Calculer ça à chaque lancement serait lent, donc le résultat est
mis de côté dans une version « prête à l'emploi », relue directement au démarrage suivant :

![Feuille mise en cache](aang_feuille_cache.png)

## Les effets et les éléments suivent le même principe

Un coup de poing, un mur de feu, une rafale d'air : ce ne sont pas des calculs physiques complexes,
mais le même principe que les personnages — une série d'images jouées à la suite. Chaque élément a
son propre dossier d'effets, chacun étant lui-même une petite feuille de sprites :

![Dossier des effets de feu](dossier_element_feu.png)

![Dossier des effets d'air](dossier_element_air.png)

## Pourquoi on voit parfois de petits défauts

En zoomant sur une image isolée — une seule case de la feuille de sprites, à l'arrêt — on peut
repérer de petites imperfections : un contour légèrement irrégulier, une couleur qui bave un peu
sur les bords. Ce sont des traces du processus de génération des sprites.

En jeu, ces défauts deviennent pratiquement invisibles. Une image reste affichée seulement une
fraction de seconde avant d'être remplacée par la suivante : l'œil n'a pas le temps de s'attarder
sur un détail aussi fin, surtout en plein mouvement ou en plein combat. C'est le même principe qui
permet à un dessin animé de paraître fluide alors que chaque image, prise isolément, est parfois
imparfaite.

## Un système de combat propre à chaque personnage

Chaque personnage a ses propres touches, ses propres attaques, sa propre vitesse. Un tutoriel
interactif accompagne les nouveaux joueurs pour découvrir ça pas à pas :

![Tutoriel des attaques](tutoriel_attaques.png)

## L'énergie spéciale et l'attaque ultime

En plus de la vie, chaque personnage a une jauge d'énergie (le Chi) qui se remplit en touchant
l'adversaire. Une fois pleine, elle débloque une attaque ultime propre au personnage :

![Tutoriel de la jauge de Chi](tutoriel_chi.png)

![Tutoriel de l'attaque ultime](tutoriel_ultime.png)

## En résumé

Rien ici n'est magique : des images, rangées en séquences, jouées au bon rythme, avec des règles de
jeu construites à la main par-dessus. La partie la plus longue n'a pas été de faire *fonctionner*
ce principe, mais de l'ajuster personnage par personnage, effet par effet, jusqu'à ce que le
résultat ressemble à ce qui avait été imaginé au départ.
