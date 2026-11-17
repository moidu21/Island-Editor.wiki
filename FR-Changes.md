# Nouveautés de la version 46.221

Anno1800IslandTool **46.221**

[Français](FR-Changes) · [English](EN-Changes) · [Deutsch](DE-Changes)

[← Home](FR-Home)

## Version actuelle : 46.221

La dernière compilation reste numérotée **46.221**, y compris les derniers correctifs. Elle inclut le nouveau template World Machine, les traductions français/anglais/allemand et la correction de l’export du nom des régions : les fichiers `texts_*.xml` sont maintenant générés et fusionnés avec ceux du mod existant. `assets.xml` reste sans déclaration XML initiale.

Les numéros ci-dessous désignent les versions historiques, pas la version actuelle.

## Versions 46.189 à 46.191

- **46.189** : bouton latéral pour ouvrir le template World Machine fourni à côté du programme.
- **46.190** : bouton d’import du GLB sous celui du template ; base vierge intégrée, nom déduit du fichier, taille et biome lus dans le PNG, contrôles de cohérence et import complet.
- **46.191** : suppression de la création du JSON à côté du GLB. La lecture et l’application des métadonnées restent automatiques.

Consultez [Créer une île depuis World Machine](FR-WorldMachine) pour le parcours actuel.

## Améliorations conservées depuis la 46.187



Cette version réunit les améliorations récentes de l’éditeur dans une version sans suffixe d’essai.

- Atelier unifié : navigation latérale et espaces intégrés, commandes accompagnées d’icônes, réglages adaptés à l’outil actif.
- Navigation : zoom vers le pointeur dans les vues terrain, matériaux et cartes 2D ; désactivation d’un outil par un second clic ; retour au déplacement lors du changement de catégorie.
- Matériaux : peinture manuelle revue en 3D et 2D, cible du pinceau liée au terrain, couleurs techniques lisibles et distinction des surfaces immergées.
- Carte 2D : sélection et affichage des zones d’apparition, création rectangulaire en deux clics, déplacement commun, noms des objets, retrait du tableau des emplacements.
- Ressources : mines, argile et pétrole appliqués au projet dès le placement. Nouveaux raccourcis pour le zoom, la rotation et l’écartement des mines.
- Décors : section aquatique, cascades avec aperçu statique, glace et éléments arctiques, décalage vertical réglable.
- Réactivité : réutilisation de données entre espaces, demandes de rafraîchissement après les modifications et indication des traitements en cours.
- Import World Machine : préparation du paquet brut, import complet cohérent, choix du biome et du nom interne, fichiers de matériaux nommés d’après l’île ; corrections du terrain et des teintes entre distances d’affichage.
- Fiabilité : rapports de plantage dans le dossier du programme et récupération du projet lorsque disponible.
- Langues : textes complétés en français, anglais et allemand.

La sauvegarde du ZIP reste nécessaire après les modifications. Le placement d’une cascade utilise une représentation indicative dans l’éditeur ; contrôlez son effet final en jeu.


## Nouveautés

Cette mise à jour complète les traductions française, anglaise et allemande, remplace le template World Machine et documente le relief 16 bits, le niveau de mer, les nouvelles régions, les cartes 2D et les routes maritimes.

[Régions et navigation](FR-Regions) · [Import World Machine](FR-WorldMachine)


## Commandes de carte et navigation — 46.212

Dans la worldmap 3D, les commandes sont celles de l’éditeur : **clic droit glissé pour tourner**, **bouton central glissé pour déplacer la vue**, **molette pour zoomer**. Le clic gauche place ou déplace le comptoir.

Dans la carte 2D, utilisez la molette ou **+ / −** pour zoomer jusqu’à 800 %, le bouton central glissé pour déplacer la vue agrandie, et **Voir toute la carte** pour revenir à la vue d’ensemble. Les îles restent déplaçables à tous les niveaux de zoom.

**Placer le point de départ des bateaux** active un placement manuel : cliquez dans une zone de mer libre. Le repère bleu indique le point du gabarit ; **Échap** annule le placement. **Choisir automatiquement le point de départ** efface le choix manuel et recherche une position libre. Ces commandes ne créent aucun navire et ne déterminent pas l’arrivée de tous les transferts entre régions.

La liste **Destination** et le choix **Sortie** concernent le bord de sortie vers une région. **Sorties automatiques** rétablit les directions proposées.

Les marqueurs d’expédition et de déblocage ne sont plus traités comme des comptoirs physiques. Toutes les régions détectées doivent avoir une liaison valide pour exporter. Si un placement est réellement impossible, les trajets valides restent visibles et la destination bloquée est indiquée ; aucune route traversant les terres ou un autre comptoir n’est exportée pour contourner l’erreur.


## Caméra pendant les modifications — 46.213

Le premier chargement cadre l’île. Ensuite, appliquer une zone côtière, modifier le relief, poser des ressources, des arbres ou des décors et reconstruire la géométrie conserve le point de vue : position, orientation et zoom. Utilisez les commandes **Cadrer**, **Isométrique** ou **Dessus** lorsque vous souhaitez changer le cadrage.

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


## Distinguer les cartes dans le journal d’export — 46.218

Le journal distingue désormais **« Création de la carte de la région personnalisée : [nom] »** et **« Adaptation d’une carte du jeu pour les îles de 768 : [fichier] »**. Pour une région personnalisée, il affiche son nom et non celui du conteneur technique du jeu utilisé pour construire sa carte indépendante.

Pour ajouter uniquement une île Large non 768 aux pools du jeu, choisissez **Région du jeu**. Cet export ne déclenche pas d’adaptation des cartes. La case de visualisation des cartes adaptées concerne l’adaptation 768 ; pour une région personnalisée, utilisez **Voir les îles en 2D** dans sa fenêtre de création.


## Déplacer l’arrivée dans la région de destination — 46.219

Sélectionnez la route et activez **Modifier la route sélectionnée**, puis glissez le repère vert **Arrivée** situé à son extrémité dans la seconde région. Il devient orange à la sélection. Vous déplacez le point d’arrivée du trajet, sans déplacer le comptoir ni modifier les autres liaisons de cette région.

La nouvelle position sert à l’arrivée du trajet aller et au départ du trajet retour. Elle est conservée dans le projet et utilisée à l’export. **Ctrl+Z / Ctrl+Y** annulent et rétablissent le déplacement. **Rétablir le trajet automatique** restaure aussi l’arrivée d’origine. L’arrivée est déplaçable mais ne peut pas être supprimée. Gardez-la en mer, du côté navigable du comptoir : les obstacles restent contrôlés et une position invalide affiche la route en rouge et bloque son export.


## Déplacer le départ sans déplacer le comptoir — 46.220

Sélectionnez une route, activez **Modifier la route sélectionnée**, puis glissez le repère vert **Départ** côté région créée. Le repère devient orange lorsqu’il est sélectionné. Chaque route possède son propre point de départ : déplacer celui-ci ne déplace ni le comptoir ni les extrémités des autres routes.

Cette position sert au départ du trajet aller et à l’arrivée du trajet retour. Elle est conservée dans le projet et utilisée à l’export. **Ctrl+Z / Ctrl+Y** annulent et rétablissent le déplacement ; un glissement compte comme une seule action. **Rétablir le trajet automatique** restaure les deux extrémités d’origine et les points automatiques. Départ et Arrivée sont déplaçables mais non supprimables. Placez-les en mer, du côté navigable des comptoirs : les contrôles d’obstacles restent actifs.


## Template et relief World Machine — 46.221

La template distribuée est mise à jour avec les crêtes secondaires, ravines élargies et relief des sommets arrondis. Importez le **GLB brut** avec ses fichiers **du même export** `<nom>_weights.png` et `<nom>_relief.png` dans le même dossier. Le relief est monochrome 16 bits linéaire. L’import relit les fichiers et reconstruit le paquet préparé ; ouvrir un ancien projet conserve volontairement ses sources et ses retouches.

Les hauteurs sont absolues : `q × 460,8 / 65535 − seaLevel`, sans normalisation ni mise à l’échelle verticale. Les maillages distants et les pages de hauteurs utilisent un filtrage selon leur résolution : les détails peuvent donc être atténués à distance. Le traitement de filtrage reste inchangé dans cette version. La régénération conserve les écarts du maillage retouché par rapport au relief de référence, au lieu de réimporter le relief brut à l’export. Réimporter une île est une nouvelle importation et ne doit pas servir à actualiser un projet déjà retouché.
