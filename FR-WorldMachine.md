# Importer une île World Machine

Anno1800IslandTool **46.221**

Le template `Template_Iles_Anno_1800.tmd` fourni avec les sources et le programme prépare les fichiers pour l’éditeur. Ouvrez-le avec le bouton de l’éditeur, configurez le biome et la taille, puis effectuez un **Final Build** avant d’exporter tous les fichiers du même résultat.

## Fichiers et relief

Conservez le GLB, les textures de poids et le fichier `relief.png` dans leur dossier commun. Sélectionnez le GLB dans **Importer une île World Machine**. Le relief PNG en niveaux de gris 16 bits est détecté automatiquement lorsqu’il est présent ; il conserve davantage de détails que le seul maillage. Un ancien export sans relief reste utilisable.

Les métadonnées du template définissent la taille, le biome et le niveau de mer. Les tailles usuelles sont 192, 320, 384 et 768. Le niveau de mer reconnu va de 17 à 120 m ; les anciens exports sans cette information utilisent 20 m. La conversion du relief est `q × 460.8 / 65535 − SeaLevel`. Le plafond absolu World Machine est 140 m : il ne faut pas normaliser l’image pour remplir toute sa plage. La résolution du relief doit rester cohérente avec l’export ; elle n’est pas imposée à 1025.

Une métadonnée reconnue mais corrompue, des copies contradictoires, un relief incompatible avec le GLB ou des hauteurs hors limites bloquent l’import avec une explication. Aucun redimensionnement automatique des hauteurs ne masque ces erreurs.

## Sol et sauvegarde

**Générer automatiquement le sol à l’import** répartit les matériaux selon le biome et le relief. La graine permet de reproduire une variante. Décochez cette option pour conserver les poids World Machine. Les variations combinent de grandes, moyennes et petites taches ; les zones côtières et sous-marines sont protégées.

Le relief détaillé sert à reconstruire les niveaux de détail et les normales. Les retouches sont conservées relativement à la surface de référence. Enregistrez un ZIP de projet pour conserver les données éditables. Pour bénéficier d’un relief absent lors d’un ancien import, réimportez l’île avec le fichier correspondant.

Suite : [Exporter pour le jeu](FR-Export) · [Créer une région](FR-Regions)


## Template et relief World Machine — 46.221

La template distribuée est mise à jour avec les crêtes secondaires, ravines élargies et relief des sommets arrondis. Importez le **GLB brut** avec ses fichiers **du même export** `<nom>_weights.png` et `<nom>_relief.png` dans le même dossier. Le relief est monochrome 16 bits linéaire. L’import relit les fichiers et reconstruit le paquet préparé ; ouvrir un ancien projet conserve volontairement ses sources et ses retouches.

Les hauteurs sont absolues : `q × 460,8 / 65535 − seaLevel`, sans normalisation ni mise à l’échelle verticale. Les maillages distants et les pages de hauteurs utilisent un filtrage selon leur résolution : les détails peuvent donc être atténués à distance. Le traitement de filtrage reste inchangé dans cette version. La régénération conserve les écarts du maillage retouché par rapport au relief de référence, au lieu de réimporter le relief brut à l’export. Réimporter une île est une nouvelle importation et ne doit pas servir à actualiser un projet déjà retouché.
