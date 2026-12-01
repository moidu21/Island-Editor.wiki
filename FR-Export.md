# Enregistrer et exporter

Anno1800IslandTool **46.273**

[Français](FR-Export) · [English](EN-Export) · [Deutsch](DE-Export)

**Enregistrer ZIP** conserve un projet éditable. **Exporter pour le jeu** construit un mod contenant uniquement les fichiers nécessaires au jeu : les templates, GLB et autres fichiers de travail n’y sont pas ajoutés. Les données `IslandEditor` sont retirées du `modinfo.json` exporté et `assets.xml` est écrit sans déclaration XML initiale.

## Choix de destination

Choisissez **Nouveau mod**, **Ajouter à un dossier de mod** ou **Ajouter à un mod ZIP**. Le mode sélectionné apparaît en vert. Le mod existant est sauvegardé avant fusion ; ses autres fichiers et informations sont conservés. Pour une nouvelle région, le nom distingue les îles et sessions, avec une catégorie `Islands/Session` dans les informations du mod.

Le GUID doit être positif, disponible et appartenir à votre plage réservée. Par exemple, `2122389000` comporte dix chiffres ; `21223890000` en comporte onze et dépasse `2147483647`. Les identifiants supplémentaires d’une région doivent aussi être disponibles. L’éditeur ne peut pas certifier que votre plage est réservée auprès de la communauté.

## Pools et grandes îles

Pour faire apparaître une île dans un tirage du jeu, activez son inscription au pool correspondant à sa taille et à son biome. Les îles **Small**, **Medium** et **Large** peuvent être choisies dans un emplacement compatible. Un tirage ne garantit pas la présence d’une île particulière.

Une île de **768 cases** utilise le pool partagé des îles de cette taille et du même biome. Dans une région personnalisée, prévoyez un emplacement 768 pour le tirage entre mods compatibles, ou choisissez une île fixe pour imposer votre création. L’export d’une 768 conserve la disposition des régions vanilla.

Pour une **Large arctique**, l’export prépare des variantes carrées du **Passage** avec un emplacement Large. Lors d’une nouvelle partie, la sélection peut changer. Le continent occupe le coin supérieur gauche comme sur la carte d’origine. Les Inuits, Nate et les quatre plateaux gaziers restent présents, avec des emplacements qui dépendent de la variante.

## Progression

Les avertissements non bloquants ne doivent pas empêcher le choix du mode. Le journal montre la progression de l’export ; une erreur bloquante doit être corrigée avant de recommencer. Un panneau d’attente reste affiché pendant la préparation de la worldmap. Après un export réussi en nouveau mod, l’archive ZIP s’ouvre automatiquement. Une nouvelle partie est nécessaire pour utiliser les nouvelles dispositions et sessions.
