# Importer une île World Machine

Anno1800IslandTool **46.273**

[Français](FR-WorldMachine) · [English](EN-WorldMachine) · [Deutsch](DE-WorldMachine)

Le template `Template_Iles_Anno_1800.tmd` est fourni avec les sources et à côté du programme compilé. **Ouvrir le template World Machine** l’ouvre dans l’application associée aux fichiers TMD. Configurez le biome et la taille, puis effectuez un **Final Build** et exportez les fichiers du même résultat. Le terrain comporte des crêtes secondaires, des ravines et du relief sur les sommets arrondis.

## Importer les fichiers

Conservez `<nom>.glb`, `<nom>_weights.png` et `<nom>_relief.png` du même export dans le même dossier. Cliquez sur **Importer une île World Machine**, puis sélectionnez le GLB. Il n’est pas nécessaire d’ouvrir une île de départ : une base vierge est fournie. Le relief doit être une image monochrome 16 bits linéaire. L’import du GLB brut relit les fichiers et reconstruit le paquet préparé. Ouvrir un ZIP de projet utilise ses sources enregistrées et ses retouches.

Les métadonnées définissent la taille, le biome et le niveau de mer. Les tailles usuelles sont 192, 320, 384 et 768. Le niveau de mer reconnu va de 17 à 120 m ; sans cette information, la valeur est 20 m. Les hauteurs absolues suivent `q × 460.8 / 65535 − SeaLevel` : le niveau de mer est appliqué une seule fois, sans normalisation ni mise à l’échelle verticale. Le plafond absolu World Machine est 140 m. La résolution du relief doit être cohérente avec l’export ; elle n’est pas imposée à 1025. Les incohérences de métadonnées, de relief et de hauteurs bloquent l’import avec une explication. Un export sans fichier de relief utilise le maillage.

## Sol, retouches et export

Si le template produit aussi `<nom>_surface.png`, conservez-le avec le GLB, les poids et le relief du **même Final Build**. Il apporte des couches de surface régionales. Si l’import signale une différence de dimensions ou de signature, réexportez ensemble les fichiers de l’île. Pour retrouver les poids du template dans le projet, décochez **Générer automatiquement le sol à l’import**. Pour une variante du biome calculée sur ce relief, activez cette option et notez la graine.

Les normales et les niveaux de détail sont reconstruits à partir des données du terrain. Le filtrage adapté à leur résolution peut atténuer les détails à distance. La régénération conserve les écarts du maillage retouché par rapport au relief de référence, notamment les rivières et zones côtières ; elle ne réimporte pas le relief brut à l’export. Réimporter une île remplace le terrain : utilisez le ZIP de projet pour poursuivre les retouches.

Sous les deux boutons World Machine, **télécharger world machine depuis leur site web ?** ouvre la [page officielle de téléchargement](https://www.world-machine.com/download.php) dans votre navigateur.
