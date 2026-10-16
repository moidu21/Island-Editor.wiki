# Terrain GPU 3D

[Français](FR-Terrain) · [English](EN-Terrain) · [Deutsch](DE-Terrain)

[← Sommaire](FR-Home)

Ouvrez **Éditeur terrain GPU 3D** depuis la fenêtre principale. Le choix **Outil actif** détermine l’action du clic gauche. Le texte sous ce choix rappelle les gestes utiles.

## Déplacer la vue

En mode **Déplacer la vue**, faites glisser avec le bouton gauche ou droit pour tourner, maintenez la molette pour déplacer la vue et faites rouler la molette pour zoomer. **Dessus**, **Isométrique** et **Cadrer** retrouvent rapidement une vue lisible.

## Relief et pinceau

| Outil ou réglage | Effet |
| --- | --- |
| Monter le terrain | Relève la zone peinte. |
| Creuser le terrain | Abaisse la zone peinte. |
| Lisser le terrain | Adoucit les différences de hauteur ; avec une hauteur cible, rapproche le sol de ce niveau. |
| Aplatir | Place la zone à la hauteur cible. Sans cible, utilise le premier point touché. |
| Prélever une hauteur | Mémorise la hauteur du point cliqué. |
| Utiliser cette hauteur | Adopte la hauteur saisie comme cible. |
| Effacer la hauteur cible | Revient au fonctionnement sans hauteur mémorisée. |
| Rayon | Taille de la zone touchée. |
| Force | Intensité de la retouche. Commencez doucement. |
| Motif | Forme du pinceau : cercle, carré, losange, étoile ou irrégulier. |
| Bord progressif | Adoucit le bord des retouches de montée, creusement et lissage. |

Maintenez le clic gauche et déplacez la souris pour peindre. **Annuler / Rétablir** et **Ctrl+Z / Ctrl+Y** parcourent l’historique disponible avant application ou validation.

## Importer votre terrain

Dans **Île → Importer un terrain OBJ / glTF**, utilisez **Charger un maillage OBJ / glTF / GLB**.

- **Ajuster X/Z à l’emprise active** adapte la largeur et la longueur à l’île.
- **Niveau marin source** indique le niveau de l’eau dans votre fichier ; laissez vide si vous souhaitez utiliser la référence prévue ou zéro.
- Les textures du modèle ne sont pas importées. Peignez ensuite les matériaux dans l’éditeur.
- Des hauteurs trop importantes peuvent être réduites proportionnellement pour être compatibles avec le jeu.

Exportez une sauvegarde avant de remplacer le terrain.

## Dessiner l’emprise

L’emprise est la forme occupée par l’île dans la carte.

| Bouton ou option | Effet |
| --- | --- |
| Ajouter une zone d’île | Dessine une extension avec le pinceau. |
| Retirer une zone d’île | Marque une partie à retirer lors de l’application. |
| Extension fine | Fait émerger uniquement la forme dessinée et conserve le reste sous l’eau. |
| Hauteur de la nouvelle terre | Niveau utilisé pour la nouvelle terre. |
| Appliquer l’emprise | Valide la forme dessinée. |
| Annuler le dessin | Abandonne le dessin non appliqué. |
| Créer et charger l’extension maximale | Prépare la plus grande extension autorisée par les dimensions du projet. |

## Réglages et validation

**Niveau de détail (LOD)** choisit le niveau affiché. **Reconstruire le maillage fusionné** recharge la surface de ce niveau. **Cadrer la limite maximale (grise)** montre les limites de la carte.

**Réparer les raccords du rendu proche** sert à corriger des cassures de terrain visibles de près sur une île déjà éditée. Exportez ensuite l’île complète ; ce bouton n’est pas un filtre esthétique.

- **Valider tout le terrain** applique les retouches et les placements en attente, en restant dans l’éditeur.
- **Valider et fermer — prêt pour export** applique puis ferme la vue.
- **Fermer sans valider les retouches** abandonne les retouches encore en attente. Les opérations déjà appliquées restent dans le projet.

Pour changer uniquement l’aspect des roches sans modifier les formes, utilisez les [matériaux](FR-Materials) et l’[aspect naturel](FR-Appearance), pas les pinceaux de relief.
