# Côtes, rivières et objets

[Français](FR-Objects) · [English](EN-Objects) · [Deutsch](DE-Objects)

[← Sommaire](FR-Home)

Ces outils se trouvent dans la vue GPU 3D, avec leurs réglages dans l’onglet **Objets**.

## Une plage peinte n’est pas une côte constructible

Le sable donne un aspect de plage. Une **zone côtière enregistrée** indique au jeu un rivage utilisable par les bâtiments côtiers. Il faut aussi un terrain adapté : le tracé ne rend pas automatiquement une falaise constructible.

### Ajouter une côte

1. Appliquez l’emprise et validez vos retouches de relief.
2. Choisissez **Définir une côte constructible** dans les outils.
3. Cliquez près du rivage existant.
4. Ajustez la **Longueur de côte (cases)**, étirez les carrés ou déplacez le losange cyan.
5. Cliquez sur **Ajouter la côte constructible**.

Le tronçon orange est la sélection en cours. **Réinitialiser** abandonne cette sélection, pas les côtes déjà ajoutées. Ajouter une côte enregistre des données de construction sans modifier le relief ni les matériaux.

### Vérifier les côtes

En haut du panneau GPU 3D, l’indicateur donne le nombre de zones enregistrées. **Afficher les zones côtières enregistrées** montre leurs tracés en cyan, y compris les côtes importées du jeu. Le nombre correspond aux lignes de côte, pas au nombre de bâtiments possibles.

Si aucune n’est enregistrée, un avertissement apparaît avant l’export ZIP ou compilé. **Non** revient à l’éditeur ; **Oui** poursuit l’export. Un littoral visible à l’écran ne suffit donc pas à supprimer cet avertissement.

## Arbres

Sélectionnez **Planter des arbres**, puis cliquez ou peignez sur la terre. Le rayon, le motif et la densité déterminent la forêt. Les arbres proposés suivent le biome actif.

- **Appliquer les arbres** enregistre les arbres en attente.
- **Effacer l’aperçu** retire les arbres en attente, pas toute la végétation du projet.

## Rivières

Choisissez **Créer une rivière**, puis cliquez les points de la source vers l’embouchure. Réglez la largeur et la profondeur du lit. La rivière peut modifier le terrain pour creuser son lit.

**Mode : placer les accroches manuellement** permet de choisir les points destinés aux bâtiments de rivière. Cliquez près du tracé, du côté de la berge voulue. **Retirer la dernière accroche** et **Effacer les accroches** corrigent ces points. **Créer la rivière** applique le résultat ; **Effacer le tracé** abandonne le tracé en attente. La portée d’irrigation concerne notamment Enbesa.

## Mines, puits et décors

| Outil | Utilisation |
| --- | --- |
| Ajouter une mine | Choisir la ressource, orienter avec la molette, cliquer pour placer. La distance de zone de travail règle son décalage. |
| Retirer le dernier placement | Retirer la dernière mine en attente. |
| Puits d’argile / pétrole | Cliquer pour placer ; répéter pour plusieurs puits. **Retirer le dernier puits** corrige le dernier ajout en attente. |
| Poser des décors | Choisir une catégorie et un modèle, puis cliquer. Molette : rotation ; Ctrl+molette : taille. |
| Actualiser la liste des décors | Recharger les choix de modèles. |
| Décors destructibles en jeu | Choisir si les décors placés peuvent être détruits en jeu. |

Validez le terrain pour conserver les mines, puits et décors en attente. Pour les ressources, les repères jaunes signalent les ajouts en attente et les gris les emplacements enregistrés. Leur disponibilité réelle dépend de la session et des DLC concernés.
