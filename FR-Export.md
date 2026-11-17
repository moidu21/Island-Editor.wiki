# Enregistrer et exporter

Anno1800IslandTool **46.219**

**Enregistrer ZIP** conserve un projet éditable. **Exporter pour le jeu** construit un mod contenant uniquement les fichiers nécessaires au jeu : les templates, GLB et autres fichiers de travail n’y sont pas ajoutés. Les données `IslandEditor` sont retirées du `modinfo.json` exporté et `assets.xml` est écrit sans déclaration XML initiale.

## Choix de destination

Choisissez **Nouveau mod**, **Ajouter à un dossier de mod** ou **Ajouter à un mod ZIP**. Le mode sélectionné apparaît en vert. Le mod existant est sauvegardé avant fusion ; ses autres fichiers et informations sont conservés. Pour une nouvelle région, le nom distingue les îles et sessions, avec une catégorie `Islands/Session` dans les informations du mod.

Le GUID doit être positif, disponible et appartenir à votre plage réservée. Par exemple, `2122389000` comporte dix chiffres ; `21223890000` en comporte onze et dépasse `2147483647`. Les identifiants supplémentaires d’une région doivent aussi être disponibles. L’éditeur ne peut pas certifier que votre plage est réservée auprès de la communauté.

## Pools et grandes îles

L’ajout aux pools aléatoires utilise la catégorie correspondant à la taille de l’île. L’option **Adapter les régions du jeu pour les îles de 768** agit uniquement pour une île de 768 et si l’adaptation n’existe pas déjà. Une autre taille ne redimensionne pas les régions de base. Sans adaptation, une île de 768 nécessite des emplacements compatibles pour apparaître.

L’option de visualisation 2D permet de revoir les variantes adaptées, déplacer ou supprimer des emplacements modifiables, et ajouter des îles du mod en position fixe. Les éléments protégés des cartes restent protégés. Les ressources et fertilités non imposées restent aléatoires. Voir [Régions et navigation](FR-Regions).

## Progression

Les avertissements non bloquants ne doivent pas empêcher le choix du mode. Le journal montre la progression de l’export ; une erreur bloquante doit être corrigée avant de recommencer. Un panneau d’attente reste affiché pendant la préparation de la worldmap. Après un export réussi en nouveau mod, l’archive ZIP s’ouvre automatiquement. Une nouvelle partie est nécessaire pour utiliser les nouvelles dispositions et sessions.


## Distinguer les cartes dans le journal d’export — 46.218

Le journal distingue désormais **« Création de la carte de la région personnalisée : [nom] »** et **« Adaptation d’une carte du jeu pour les îles de 768 : [fichier] »**. Pour une région personnalisée, il affiche son nom et non celui du conteneur technique du jeu utilisé pour construire sa carte indépendante.

Pour ajouter uniquement une île Large non 768 aux pools du jeu, choisissez **Région du jeu**. Cet export ne déclenche pas d’adaptation des cartes. La case de visualisation des cartes adaptées concerne l’adaptation 768 ; pour une région personnalisée, utilisez **Voir les îles en 2D** dans sa fenêtre de création.
