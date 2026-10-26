# Créer une île depuis World Machine

Anno1800IslandTool **46.191**

[Français](FR-WorldMachine) · [English](EN-WorldMachine) · [Deutsch](DE-WorldMachine)

[← Home](FR-Home)

## Ouvrir le template

Dans la barre latérale, cliquez sur **Ouvrir le template World Machine**. Ce bouton fonctionne sans île ouverte. Il ouvre `Template_Iles_Anno_1800.tmd`, placé à côté de l’exécutable, avec l’application associée aux fichiers `.tmd`. World Machine doit être installé ; si l’association manque, ouvrez le template depuis World Machine.

Utilisez **Enregistrer sous** dans World Machine pour conserver le modèle d’origine, puis configurez votre île et effectuez **Final Build**.

## Préparer les deux fichiers

Le template produit deux fichiers qui doivent rester ensemble :

| Fichier | Exemple | Rôle |
| --- | --- | --- |
| `<nom>.glb` | `MonIle.glb` | Géométrie et images intégrées du terrain. |
| `<nom>_weights.png` | `MonIle_weights.png` | Poids des matériaux et métadonnées de taille et de biome. |

Vous pouvez les placer à côté du template et du programme. Le sélecteur s’ouvre dans le dossier du programme, mais permet aussi de choisir un autre dossier. Si vous renommez l’export, renommez les deux fichiers de façon cohérente.

## Importer sans île de départ

1. Cliquez sur **Importer une île World Machine**, juste sous le bouton du template.
2. Sélectionnez le GLB par son nom. Le PNG correspondant est trouvé dans le même dossier.
3. Si un projet est déjà ouvert, un avertissement précède son remplacement. Enregistrez-le avant de continuer si vous voulez le conserver.
4. Attendez la fin du message **Travail en cours**. L’éditeur prépare et valide la nouvelle île séparément.
5. Choisissez **Terrain et objets** pour ajouter les côtes, ressources, arbres et décors.
6. Utilisez **Enregistrer ZIP**, puis **Exporter pour le jeu**. Voir [Enregistrer et exporter](FR-Export).

La base vierge de 192 m est fournie dans `WorldMachineEmptyBase.zip`. Vous n’avez pas besoin d’ouvrir une île du jeu. Gardez ce fichier avec le programme : l’import adapte la base à la taille du GLB et reconstruit les données du terrain, les normales, les couleurs et les masques. Les objets et côtes d’une ancienne île ne sont pas repris.

## Nom, taille et biome automatiques

Le nom interne est déduit du nom du fichier, par exemple **MonIle**. Les espaces, accents et underscores précédents sont conservés. Utilisez un nom compatible avec les fichiers Windows, de 1 à 64 caractères ; les noms réservés sont refusés. Les références et fichiers de matériaux suivent ce nom.

Le bouton latéral utilise directement le biome du PNG : **ancien monde**, **nouveau monde**, **Arctique** ou **Enbesa**. Les tailles prises en charge sont **192, 320, 384, 768 et 2040 m**. Les dimensions du GLB doivent correspondre à la taille annoncée, à l’arrondi près.

L’éditeur vérifie les deux copies des métadonnées dans les pixels réservés du PNG. Une copie valide suffit ; deux copies valides contradictoires provoquent une erreur. Ces pixels sont retirés de la copie de travail avant la conversion des poids, avec une seule correction d’orientation. Le GLB et le PNG d’origine restent inchangés.

**Aucun JSON n’est créé à côté du GLB dans la 46.191.** Vous n’avez pas à préparer de JSON. Les métadonnées sont appliquées au projet ; les éventuels JSON d’une version précédente ne sont pas supprimés automatiquement.

## Résultat et contrôles

Le niveau marin source est de 20 m ; les hauteurs sont décalées vers le niveau marin d’Anno sans étirement vertical. Un terrain incompatible est refusé plutôt que redimensionné. L’emprise est calculée depuis les terres émergées avec une marge côtière ; un terrain entièrement sous l’eau est refusé.

| Donnée | Résultat |
| --- | --- |
| Poids | Répartition des matériaux du biome : herbe, roche, sable, ou neige et glace. |
| Couleurs | Teintes qui modulent les matériaux Anno ; le résultat n’est pas une reproduction exacte du rendu GLB. |
| Normales | Normales géométriques conservées ; détails fins provenant des matériaux Anno. |
| Brillance, métal et occlusion | Données source conservées, mais pas reproduites à l’identique dans le rendu terrain. |

Vérifiez les zones constructibles, créez les côtes et testez l’île en jeu. La peinture topologique peut remplacer les poids importés : ne la relancez pas si vous souhaitez conserver leur répartition. À l’installation dans le mod, copiez aussi le dossier `data` de l’export, avec son arborescence.

## Anciens exports et erreurs

L’ancien couple GLB + `weights_raw.png` reste pris en charge avec ses marqueurs de biome. L’import depuis **Terrain et objets → Projet** reste disponible pour les paquets préparés et les GLB enrichis ; ce parcours travaille depuis une île ouverte et propose ses propres réglages de nom et de biome.

Si l’import échoue, vérifiez que les fichiers appartiennent au même export, que leurs noms correspondent et que Final Build est terminé. Un PNG absent ou invalide, une incohérence de taille ou de biome, ou des hauteurs incompatibles bloquent l’import. Le projet ouvert n’est remplacé qu’après réussite et validation.
