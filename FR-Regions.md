# Régions et navigation

Anno1800IslandTool **46.212**

Dans l’export, choisissez **Créer / choisir une région**. La région est indépendante des sessions de base ; elle ne reprend pas leurs quêtes. Choisissez un nom, des GUID disponibles, une graine et une carte carrée de 2048, 2304, 2560, 2816 ou 3072 de côté.

## Worldmap 3D

Le rendu est fourni par l’éditeur. Cliquez pour placer le comptoir, puis déplacez-le si nécessaire et réglez sa rotation. Les commandes de déplacement, zoom et recentrage permettent d’inspecter sa position. Attendez la fin du chargement avant de placer la région.

Les sessions des mods sont recherchées à chaque préparation dans les emplacements pris en charge : dossier `mods` du jeu, dossier Anno 1800 des Documents et téléchargement public `mod.io/4169/mods`. Le nombre de sessions n’est pas fixé à quatre. Les définitions conditionnelles, incomplètes ou non interprétables peuvent produire un avertissement : vérifiez la liste des destinations détectées.

## Carte 2D

Ouvrez la vue 2D pour voir et modifier les positions des îles. Les catégories small, medium et large utilisent leurs dimensions propres ; une île large n’est pas assimilée à une 768. Une disposition peut contenir au maximum un emplacement de 768.

Vous pouvez déplacer les îles, retirer des emplacements et ajouter des îles compatibles du mod à des positions fixes. Leur position est fixe, mais les ressources et fertilités non imposées restent aléatoires. Le sélecteur de marchands propose leurs noms : choisissez-en un puis cliquez sur **Ajouter**, et répétez pour plusieurs marchands. Déplacez ensuite leurs îles sur la carte. Des îles de pirates peuvent aussi être ajoutées. Certains personnages nécessitent un DLC ; les contrôles signalent les doublons et les placements impossibles.

Le point d’apparition des bateaux et les sorties sont proposés automatiquement et peuvent être modifiés. Les sorties natives correspondent à des directions : plusieurs destinations peuvent partager une sortie. La représentation ne garantit pas une sortie native distincte pour chaque région.

## Routes maritimes

L’éditeur cherche des trajets courts en mer, sans imposer les routes vanilla. Les continents et les autres comptoirs sont des obstacles ; seuls les comptoirs de départ et d’arrivée servent d’accès. Les routes rejoignent le côté maritime et les voies aller/retour sont légèrement séparées. Les durées sont calculées à partir des distances et des références vanilla ; le voyage effectif dépend aussi du jeu et du navire. Une position sans trajet valide doit être déplacée.

Enregistrez le projet avant l’export. Une nouvelle partie est nécessaire pour les nouvelles régions et dispositions.


## Commandes de carte et navigation — 46.212

Dans la worldmap 3D, les commandes sont celles de l’éditeur : **clic droit glissé pour tourner**, **bouton central glissé pour déplacer la vue**, **molette pour zoomer**. Le clic gauche place ou déplace le comptoir.

Dans la carte 2D, utilisez la molette ou **+ / −** pour zoomer jusqu’à 800 %, le bouton central glissé pour déplacer la vue agrandie, et **Voir toute la carte** pour revenir à la vue d’ensemble. Les îles restent déplaçables à tous les niveaux de zoom.

**Placer le point de départ des bateaux** active un placement manuel : cliquez dans une zone de mer libre. Le repère bleu indique le point du gabarit ; **Échap** annule le placement. **Choisir automatiquement le point de départ** efface le choix manuel et recherche une position libre. Ces commandes ne créent aucun navire et ne déterminent pas l’arrivée de tous les transferts entre régions.

La liste **Destination** et le choix **Sortie** concernent le bord de sortie vers une région. **Sorties automatiques** rétablit les directions proposées.

Les marqueurs d’expédition et de déblocage ne sont plus traités comme des comptoirs physiques. Toutes les régions détectées doivent avoir une liaison valide pour exporter. Si un placement est réellement impossible, les trajets valides restent visibles et la destination bloquée est indiquée ; aucune route traversant les terres ou un autre comptoir n’est exportée pour contourner l’erreur.
