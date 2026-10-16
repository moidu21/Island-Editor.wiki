# Dépannage et petits repères

[Français](FR-Help) · [English](EN-Help) · [Deutsch](DE-Help)

[← Sommaire](FR-Home)

## Problèmes courants

| Situation | À vérifier |
| --- | --- |
| Aucun projet chargé | Ouvrez une île ou une archive avant d’utiliser les éditeurs. |
| La peinture ne change pas le projet | Activez le mode peinture, choisissez une vue modifiable et cliquez sur **Appliquer au projet** après le travail. |
| La topologie ne fait que changer l’image | Utilisez **Mettre à jour image depuis topologie**, puis **Appliquer au projet**. |
| Un comptoir ne peut pas être placé | Contrôlez l’indicateur et les tracés de côtes ; vérifiez aussi la pente, la place et l’accès à l’eau. |
| Plus de côte après une modification de taille ou d’emprise | Vérifiez les côtes enregistrées et redéfinissez les tronçons adaptés au nouveau rivage. |
| L’aspect naturel paraît absent dans l’éditeur | Les tintmaps sont visibles après application, mais les nouvelles normalmaps privées doivent être jugées en jeu. |
| Les montagnes restent anguleuses | Les textures changent la surface, pas la silhouette du maillage. |
| Pas de sommets blancs | Le blanchiment concerne les sommets rocheux élevés en moderate. Les plaines, l’herbe et les autres biomes ne sont pas visés. |
| Surface blanche ou textures manquantes en jeu | Vérifiez le dossier data complet, les chemins du mod et l’utilisation des fichiers du même export. |
| Un motif se répète | Les textures par matériau se répètent. Les variations de teinte ne remplacent pas la forme réelle du terrain. |
| L’aperçu est lent | Réduisez la qualité des textures, activez le mode économique, désactivez l’animation de l’eau ou masquez les décors. |
| Export long | Consultez le journal et attendez la fin de l’étape. Les grandes îles demandent davantage de calcul et de mémoire. |
| Des retouches ont disparu | Vérifiez que vous les avez validées puis exportées ; fermer sans valider abandonne les changements en attente. |

## Gestes utiles

| Contexte | Geste |
| --- | --- |
| Navigation GPU 3D | Glisser gauche/droit : rotation ; molette maintenue : déplacement ; roulette : zoom. |
| Pinceau de terrain | Maintenir le clic gauche et peindre. |
| Historique GPU 3D | Ctrl+Z / Ctrl+Y. |
| Décors | Molette : rotation ; Ctrl+molette : taille. |
| Mines | Molette : orientation. |
| Carte matériaux 2D | Clic droit : prélever ; Ctrl+molette : zoom. |
| Vue matériaux 3D | Ctrl+clic droit : prélever. |

## Petit vocabulaire

- **Biome** : famille d’environnement et de surfaces, par exemple moderate.
- **Emprise** : forme occupée par l’île dans la carte.
- **LOD** : niveau de détail utilisé pour représenter le terrain.
- **Materialset** : collection de matériaux disponibles pour une île.
- **Tintmap** : carte de teinte et de clarté répartie sur l’île.
- **Normalmap** : texture qui donne l’impression de petits reliefs sous la lumière.
- **Slot** : emplacement spécial dans les données de jeu ; dans une cellule de peinture, le même mot désigne un composant du mélange.
- **Spawn** : point d’apparition.

## Pour signaler un problème

Indiquez la version de l’éditeur, le biome, la taille approximative de l’île, les étapes suivies et le message affiché. Ajoutez une capture et, si possible, un projet de test. Pour un problème de rendu, comparez l’éditeur et le jeu avec un cadrage similaire.
