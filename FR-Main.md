# Fenêtre principale

[Français](FR-Main) · [English](EN-Main) · [Deutsch](DE-Main)

[← Sommaire](FR-Home)

La fenêtre principale rassemble les accès aux éditeurs et le résumé du projet. Faites glisser la séparation sous le journal pour lui donner plus ou moins de place.

## Barre de boutons

| Bouton | Utilisation |
| --- | --- |
| Ouvrir une île du jeu | Choisir une île de l’installation du jeu. |
| Ouvrir une archive ZIP | Charger une archive compatible ou reprendre un travail. |
| Éditeur terrain GPU 3D | Modifier le relief, l’emprise et placer des objets. |
| Éditeur matériaux | Peindre l’herbe, les roches, le sable et les autres surfaces. |
| Fenêtre vue 2D | Voir et déplacer des emplacements et des points sur une carte. |
| Régénérer textes | Remettre à jour les fichiers de description à partir des données du projet. Ce bouton n’exporte pas le projet. |
| Exporter ZIP | Enregistrer une archive de travail modifiable. |
| Exporter l’île compilée | Préparer les fichiers dans le format utilisé par le jeu. |

## Onglets de données

Ces tableaux complètent les outils visuels. Pour commencer, utilisez surtout la vue GPU 3D et l’éditeur de matériaux.

| Onglet | Fonction des boutons |
| --- | --- |
| PropGrid (RD3D) | **Ajouter / Supprimer** gère les références et les instances de décors. **Vider instances** retire la liste d’instances. **Appliquer PropGrid** valide cette liste. |
| GroundObjects | Gère les objets de sol et de végétation. Les ajouts et suppressions doivent être appliqués avec le bouton de l’onglet. |
| GameData objects | **Recharger** relit le projet. **Ajouter**, **Dupliquer** et **Supprimer** modifient la liste ; **Appliquer GameData** valide les changements. |
| Slots (édition) | **Ajouter slot**, **Supprimer slot**, puis **Appliquer slots** gèrent les emplacements spéciaux. |
| Zones (édition) | Gère la zone jouable, les zones et les points d’apparition. **Appliquer zones** valide les données. |
| Édition | Gère le nom interne, les dimensions et les références du projet. **Appliquer métadonnées** valide ; **Recharger champs** abandonne les saisies non appliquées. |
| Texte brut (édition) | **Appliquer texte** remplace la partie choisie par le texte saisi. **Recharger texte** relit sa version actuelle. Laissez cet onglet de côté si vous ne connaissez pas ces fichiers. |

**Tout effacer et appliquer** supprime les décors PropGrid, les objets de sol, les objets GameData et les slots concernés. Ce n’est pas un simple nettoyage de l’affichage.

## Taille et biome

**MapSize** indique la taille de la carte. Un changement de taille peut affecter l’emprise et les côtes existantes : faites un export de sauvegarde avant, puis contrôlez le terrain et l’indicateur de côtes.

Pour choisir les surfaces de votre île, préférez **Île → Jeu de matériaux / biome** dans la vue GPU 3D. Changer le jeu de matériaux ne change pas, à lui seul, les règles et ressources de la session de jeu.
