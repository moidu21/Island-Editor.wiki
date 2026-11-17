# Régions et navigation

Anno1800IslandTool **46.221**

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


## Corriger une route maritime — 46.213

Une route en erreur est affichée en **rouge pointillé**. Ce trait représente le trajet à corriger, pas une route navigable : il peut traverser un obstacle tant que l’erreur subsiste. Les autres trajets restent visibles.

1. Cliquez sur le trait rouge ou choisissez sa destination dans la liste.
2. Cliquez sur **Modifier la route sélectionnée**. Dans ce mode, les clics ne déplacent plus le comptoir.
3. Cliquez en mer pour ajouter des points de passage, dans l’ordre du départ vers l’arrivée. Glissez un point numéroté pour le déplacer.
4. **Retirer le dernier point** annule le dernier ajout. **Rétablir le trajet automatique** efface les points de cette destination.
5. Appuyez sur **Échap** ou cliquez à nouveau sur le bouton de correction pour quitter ce mode.

Le programme recalcule les passages entre les points, les voies aller/retour et le temps de voyage. Les points sont conservés dans le projet et utilisés à l’export. Toutes les routes doivent être valides pour exporter ; les terres et les autres comptoirs restent des obstacles. Si l’accès au comptoir lui-même est bloqué, déplacez ou tournez le comptoir.


## Sélectionner et supprimer un point précis — 46.214

La modification est disponible sur les routes **valides comme sur celles en erreur**. Sélectionnez une route en cliquant sur son tracé ou en choisissant sa destination, puis activez **Modifier la route sélectionnée**.

Cliquez sur un point de passage numéroté : il devient **orange** et son numéro est indiqué dans le panneau. Ce clic le sélectionne sans changer sa position. Vous pouvez ensuite le glisser ou cliquer sur **Supprimer le point sélectionné**. La touche **Suppr**, lorsque la carte a le focus en mode modification, produit le même résultat. Seul ce point est supprimé ; les points précédents et suivants restent en place et le trajet est recalculé.

**Retirer le dernier point** reste disponible pour annuler rapidement un ajout. **Rétablir le trajet automatique** retire tous les points personnalisés de la destination choisie. Les deux comptoirs d’extrémité ne sont pas des points de passage supprimables. Les mêmes contrôles de navigation restent appliqués aux routes modifiées.


## Modifier les points du trajet automatique — 46.215

Sélectionnez une route, puis activez **Modifier la route sélectionnée** : les points de son tracé automatique deviennent des points numérotés éditables. Cliquez sur un point pour le sélectionner, glissez-le pour le déplacer ou utilisez **Supprimer le point sélectionné** (ou **Suppr** lorsque la carte a le focus). Cela fonctionne aussi sur une route déjà valide. Les comptoirs de départ et d’arrivée restent fixes.

**Rétablir le trajet automatique** recalcule le tracé initial ; ses points restent éditables si le mode modification est actif. Après une suppression ou un déplacement, le programme recalcule les passages entre les points conservés. Un détour peut rester nécessaire pour éviter la terre ou un autre comptoir.


## Insérer un point entre deux points existants — 46.216

Sélectionnez une route et activez **Modifier la route sélectionnée**, puis cliquez sur un segment du tracé entre deux points numérotés. Le nouveau point est inséré entre les deux points voisins, sélectionné immédiatement et prêt à être déplacé. Les points suivants sont renumérotés sans changer leur ordre.

Cela fonctionne avec les points générés automatiquement et les points ajoutés manuellement, ainsi que sur le tracé rouge d’une route en erreur. Le programme tient compte des détours calculés entre les points. Un clic sur un point existant le sélectionne ; un clic en dehors du tracé ajoute toujours un point en fin de trajet. Les routes sont recalculées après l’insertion, en conservant les contrôles d’obstacles.


## Annuler et rétablir les modifications des routes — 46.217

En mode **Modifier la route sélectionnée**, utilisez **Ctrl+Z** pour annuler et **Ctrl+Y** pour rétablir une modification. Cela couvre les ajouts en fin de trajet, les insertions sur un segment, les déplacements et les suppressions, y compris **Retirer le dernier point** et **Rétablir le trajet automatique**. Un glissement complet compte comme une seule action. Une simple sélection ne crée pas d’action dans l’historique.

L’historique suit les modifications des différentes routes dans la fenêtre et revient à la destination concernée. Une nouvelle modification après une annulation efface les actions à rétablir. Jusqu’à 100 actions sont conservées en mémoire ; l’historique n’est pas enregistré dans le projet et est réinitialisé lorsque vous choisissez une autre région enregistrée. Les routes sont recalculées après chaque annulation ou rétablissement. Dans un champ de texte, Ctrl+Z et Ctrl+Y restent réservés au texte.


## Déplacer l’arrivée dans la région de destination — 46.219

Sélectionnez la route et activez **Modifier la route sélectionnée**, puis glissez le repère vert **Arrivée** situé à son extrémité dans la seconde région. Il devient orange à la sélection. Vous déplacez le point d’arrivée du trajet, sans déplacer le comptoir ni modifier les autres liaisons de cette région.

La nouvelle position sert à l’arrivée du trajet aller et au départ du trajet retour. Elle est conservée dans le projet et utilisée à l’export. **Ctrl+Z / Ctrl+Y** annulent et rétablissent le déplacement. **Rétablir le trajet automatique** restaure aussi l’arrivée d’origine. L’arrivée est déplaçable mais ne peut pas être supprimée. Gardez-la en mer, du côté navigable du comptoir : les obstacles restent contrôlés et une position invalide affiche la route en rouge et bloque son export.


## Déplacer le départ sans déplacer le comptoir — 46.220

Sélectionnez une route, activez **Modifier la route sélectionnée**, puis glissez le repère vert **Départ** côté région créée. Le repère devient orange lorsqu’il est sélectionné. Chaque route possède son propre point de départ : déplacer celui-ci ne déplace ni le comptoir ni les extrémités des autres routes.

Cette position sert au départ du trajet aller et à l’arrivée du trajet retour. Elle est conservée dans le projet et utilisée à l’export. **Ctrl+Z / Ctrl+Y** annulent et rétablissent le déplacement ; un glissement compte comme une seule action. **Rétablir le trajet automatique** restaure les deux extrémités d’origine et les points automatiques. Départ et Arrivée sont déplaçables mais non supprimables. Placez-les en mer, du côté navigable des comptoirs : les contrôles d’obstacles restent actifs.
