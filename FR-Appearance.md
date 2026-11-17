# Aspect naturel et aperçu

Anno1800IslandTool **46.223**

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

Les détails par matériau restent des textures répétées. Les tintmaps ajoutent des variations propres au relief de l’île. L’aperçu actuel montre les tintmaps, mais **pas encore les nouvelles normalmaps privées** de cette option : le jeu reste nécessaire pour juger leur effet complet.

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

## Détails du sol dans l’aperçu

Dans l’onglet **Aperçu jeu**, **Détails et brillance du sol** utilise les textures de normales et de brillance des matériaux du jeu. Les petits reliefs réagissent à la lumière, et les reflets varient avec les couches de sol. Décochez la case pour comparer, sans recalculer les textures. Les normales suivent les mêmes masques et le même ordre de mélange que les couleurs. Une texture de détail absente utilise une valeur neutre.

Le niveau de qualité choisit une image de terrain de 1024, 2048 ou 4096 pixels, avec des textures sources allant respectivement jusqu’à 256, 512 ou 1024 pixels. Une qualité supérieure consomme davantage de mémoire. Le rendu utilise encore une image assemblée pour toute l’île : le détail au zoom reste limité par sa résolution. Ce rendu est une approximation dans le moteur de l’éditeur, pas l’exécution des shaders d’Anno 1800. Cette case ne modifie ni les hauteurs, ni les rivières et zones côtières, ni les fichiers exportés pour le jeu.
