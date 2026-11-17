# Aspect naturel et aperçu

Anno1800IslandTool **46.228**

[Français](FR-Appearance) · [English](EN-Appearance) · [Deutsch](DE-Appearance)

[← Sommaire](FR-Home)

## L’option d’aspect naturel

Ouvrez **Matériaux → Réglages → Aspect naturel du terrain…**. Une seule case, **Activer l’aspect naturel du terrain**, regroupe :

- des détails fins adaptés aux matériaux utilisés ;
- des fissures rocheuses renforcées ;
- des variations de teinte liées au relief ;
- un blanchiment progressif des sommets rocheux élevés, uniquement en biome **moderate**.

Le blanchiment donne un aspect enneigé ; il n’ajoute pas une épaisseur de neige. Cette option conserve les hauteurs et le maillage. Elle ne rend pas la silhouette d’une montagne plus arrondie et ne supprime pas les facettes du terrain.

### Appliquer l’effet

1. Peignez les matériaux souhaités.
2. Activez l’aspect naturel et cliquez sur **Appliquer au projet** dans cette fenêtre.
3. Attendez la préparation des détails. Seules les ressources nécessaires sont extraites des archives du jeu ; le dossier est réutilisé s’il est déjà connu.
4. Cliquez ensuite sur **Appliquer au projet** dans la espace Matériaux pour générer les tintmaps.
5. Contrôlez l’aperçu et exportez l’île compilée pour tester en jeu.

Pour désactiver l’effet, décochez la même case et répétez les applications. Après une nouvelle peinture, réappliquez l’option pour que les matériaux nouvellement utilisés soient pris en compte.

## Comprendre le résultat

| Élément | Ce qu’il apporte |
| --- | --- |
| Matériau | Aspect de base : roche, herbe, sable… |
| Normalmap | Petits reliefs apparents qui réagissent à la lumière. |
| Tintmap | Variations de couleur et de clarté sur l’île. |
| Maillage | Forme réelle du terrain et silhouette des montagnes. |


## Boutons de vue des matériaux

| Bouton | Affichage |
| --- | --- |
| Vue 3D DirectX | Vue 3D de travail pour inspecter ou peindre. |
| Aperçu en jeu | Ouvre une vue d’aperçu avec les données du jeu. |
| Vue 2D technique | Vue à plat pour lire la répartition des matériaux. |
| Cadrer le relief | Replace la caméra autour du terrain. |
| Couleurs techniques | Revient à des couleurs de travail, qui ne sont pas les couleurs finales en jeu. |

**Utiliser les textures du jeu dans la vue 3D** et **Appliquer aussi les tintmaps DDS de l’île** contrôlent l’affichage de la vue de matériaux.

## Onglet Aperçu jeu du GPU 3D

**Activer l’aperçu jeu** affiche les surfaces avec les ressources du jeu. **Choisir le dossier du jeu** permet de définir ou corriger son emplacement. **Actualiser les textures** recharge l’affichage après une préparation ou un changement.

La qualité **Économique / Équilibrée / Détaillée** règle la résolution des textures de l’aperçu. **Réduire la charge graphique** allège le rendu. Désactiver **Animer l’eau** réduit l’activité d’une vue immobile.

Les cases **Afficher l’océan**, **Afficher les décors**, **Afficher les rivières** et **Afficher les repères techniques** changent ce qui est visible. Les réglages du soleil, de lumière ambiante et d’ombres servent à examiner le terrain sous plusieurs éclairages ; ils ne remplacent pas les réglages de la session en jeu.

Comparez vos essais avec un angle, une distance et un éclairage proches. Un changement de lumière peut masquer ou accentuer un détail.


## Nouveautés

La graine du sol produit des variantes reproductibles avec de grandes, moyennes et petites taches. Cette génération est disponible pour les biomes des différentes régions, y compris les sols enneigés de l’Arctique. Les plages, côtes et fonds marins sont protégés. Elle modifie les matériaux et leurs poids, pas la hauteur du terrain.

[Régions et navigation](FR-Regions) · [Import World Machine](FR-WorldMachine)

## Rendu détaillé de l’aperçu

**Rendu détaillé sur GPU** mélange les couches de terrain pendant l’affichage. Chaque matériau garde ses textures répétées : le détail au zoom ne dépend plus d’une seule image de toute l’île. Le shader combine les poids, les masques, les normales, la brillance et les tintmaps. La qualité choisit des textures par matériau allant jusqu’à 256, 512 ou 1024 pixels ; le niveau élevé demande davantage de mémoire graphique.

**Détails et brillance du sol** permet de comparer avec ou sans normales et reflets du sol. Les normales personnalisées enregistrées dans le projet par **Aspect naturel du terrain** sont utilisées lorsqu’elles correspondent au matériau. Après avoir modifié les matériaux ou leurs détails, appliquez-les au projet puis actualisez les textures de l’aperçu. L’affichage ne régénère pas les ressources du projet.

Le mode détaillé ajoute un éclairage ambiant modulé par le sol et des ombres de contact lorsque **Réduire la charge graphique** est décoché. Le soleil et l’éclairage ambiant restent réglables. L’eau varie en couleur et en transparence selon une estimation de la profondeur du terrain ; elle présente une transition côtière, deux mouvements de vagues et des reflets du ciel dépendant de l’angle de vue. Les reflets du ciel sont approximés, sans réflexion complète des objets de la scène. **Animer l’eau** permet de figer les vagues.

Les décors utilisent les modèles à pleine résolution disponibles, des textures plus détaillées et leurs normales et textures de brillance lorsqu’elles existent. Les bords du feuillage utilisent une transition de transparence étroite. Les modèles absents gardent les mécanismes de remplacement et les signalements habituels.

Décochez **Rendu détaillé sur GPU** pour revenir au mode léger : image de terrain assemblée, modèles de décors moins détaillés et eau simplifiée. **Réduire la charge graphique** réduit aussi la résolution des ombres et la fréquence d’animation, sans obliger à quitter le mode détaillé.

L’aperçu utilise des shaders de l’éditeur et les ressources du jeu ; il ne reproduit pas exactement le moteur d’Anno 1800. Ces réglages ne modifient ni les hauteurs, ni les rivières ou zones côtières, ni les fichiers exportés. Vérifiez le résultat final dans le jeu.

## Falaises, végétation et eau

Le rendu GPU utilise des projections latérales sur les fortes pentes pour réduire l’étirement des textures des falaises. Les couches, leurs poids et les zones peintes restent ceux du projet. Le filtrage anisotrope améliore les textures vues en biais ; les marges des textures de terrain limitent les raccords entre matériaux.

Le feuillage conserve la transparence de ses textures. Son éclairage prend en compte les deux faces et une légère transmission de lumière, tandis que la teinte des feuilles multiplie la texture. Les ombres filtrées et la lumière ambiante rendent les surfaces moins sombres.

Décochez **Réduire la charge graphique** pour renforcer l’anticrénelage, activer les reflets du relief dans l’eau et adapter le détail géométrique à la distance. En navigation, la vue rapprochée utilise le maillage natif le plus fin disponible dans le budget d’affichage ; la vue éloignée utilise un niveau plus léger s’il existe. Le LOD 2 est le premier niveau de géométrie exploitable : les LOD 0 et 1 sont des métadonnées. L’aperçu ne crée pas de nouvelles crêtes. Les outils conservent leur LOD de travail et l’historique d’annulation. La caméra ne se recentre pas.

La profondeur de l’océan est estimée à partir des triangles du terrain, avec une transition de transparence et de l’écume près du rivage. Les vagues des rivières suivent les coordonnées de leur tracé et leurs bords s’estompent. Les rubans de rivière disposent d’une profondeur visuelle minimale lorsque leur surface affleure le terrain natif. Les reflets utilisent une représentation simplifiée du relief et de sa couleur, sans les arbres ni les bâtiments. Le mode économique conserve les reflets du ciel.

Ces effets concernent l’affichage. Ils ne modifient pas les hauteurs, les matériaux enregistrés, les rivières, les zones côtières ou les fichiers exportés. Comparez le résultat avec le jeu sous un angle et un éclairage proches.

## Matériaux et éclairage du terrain

Le rendu détaillé adapte les calculs des shaders du jeu au moteur de l’éditeur. Les transitions entre les projections du terrain utilisent le masque alpha des textures, en plus de la pente. Les normales de détail suivent ces projections.

La texture de brillance définit la rugosité du sol pour un éclairage GGX : le terrain reste non métallique. Avec le jeu de matériaux arctique, les canaux glace et neige reçoivent leur interprétation spécifique. Les couleurs du terrain et du feuillage sont éclairées en espace linéaire avant leur conversion pour l’affichage.

Le feuillage conserve ses découpes transparentes, son éclairage des deux faces et sa transmission de lumière. Il ne reçoit pas l’occlusion ambiante d’écran, afin de ne pas faire ressortir les triangles des feuilles. Les ombres du soleil restent actives.

Ces adaptations fonctionnent dans l’aperçu détaillé, sans charger les shaders natifs complets d’Anno. Les effets spéciaux de végétation d’Enbesa, la lumière sous la glace et l’éclairage indirect complet du jeu ne sont pas reproduits. Le mode léger conserve son rendu simplifié. Les données de l’île et l’export restent inchangés.
