# Carte 2D et emplacements

[Français](FR-Map) · [English](EN-Map) · [Deutsch](DE-Map)

[← Sommaire](FR-Home)

Ouvrez **Fenêtre vue 2D** pour repérer les emplacements et les zones sans tourner autour de l’île.

## Boutons de la carte

| Bouton | Utilisation |
| --- | --- |
| Rafraîchir | Met l’affichage à jour. |
| Appliquer au projet | Valide les changements de cette fenêtre. |
| Rafraîchir overlay auto | Actualise automatiquement les repères après une modification. |
| Sélection | Revient au mode de sélection. |
| Déplacer slot | Choisit le mode de déplacement d’un emplacement spécial. |
| Déplacer spawn | Choisit le mode de déplacement d’un point d’apparition. |
| Déplacer GD obj | Choisit le mode de déplacement d’un objet GameData. |
| Ajouter slot / Ajouter spawn | Ajoute un emplacement ou un point d’apparition. |
| Zone coin HG / Zone coin BD | Définit le coin haut gauche ou bas droit de la zone. |
| Quitter mode | Quitte le mode de modification actif. |

Sélectionnez le mode souhaité, puis utilisez la carte et les informations de sélection pour placer ou déplacer l’élément. Les tableaux permettent de préciser les coordonnées.

## Filtres d’affichage

- **ActiveMapRect** : limites rectangulaires actives de la carte.
- **PlayableArea** : zone de jeu.
- **Slots** : emplacements spéciaux, notamment pour certaines ressources.
- **Spawns** : points d’apparition.
- **GameData objects** : objets décrits dans les données de jeu.

Décocher un filtre masque ses repères ; cela ne supprime pas les objets.

## Listes et application

Les groupes **Slots** et **Spawns** proposent **Ajouter** et **Supprimer**. Sélectionnez la bonne ligne avant de supprimer. Le groupe **GameData objects** propose **Déplacer GD**, **Recharger** et **Appliquer GD**.

Après les modifications, utilisez le bouton d’application correspondant et **Appliquer au projet**. Un rafraîchissement de l’image n’est pas un export de sauvegarde. Pour des placements visuels de mines ou de côtes, la [vue GPU 3D](FR-Objects) est généralement plus simple.
