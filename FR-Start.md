# Bien commencer

[Français](FR-Start) · [English](EN-Start) · [Deutsch](DE-Start)

[← Sommaire](FR-Home)

Ce guide décrit Anno1800IslandTool **46.273**. Il vous accompagne de l’ouverture d’une île à son export pour le jeu.

## Installation et langue

Utilisez Windows x64. Extrayez **tout** le ZIP dans un même dossier et ouvrez `Anno1800IslandTool.UI.exe`. Si **.NET Desktop Runtime 8 (x64)** est disponible, le choix de langue s’ouvre directement. Si le lanceur demande le composant, **Télécharger et installer** récupère l’installateur signé de Microsoft et ouvre l’éditeur après l’installation. **Fermer** quitte le lanceur. Si Windows demande un redémarrage, rouvrez ensuite l’éditeur.

Choisissez **Français**, **English**, **Deutsch** ou **Auto OS**. La vue 3D utilise Direct3D 11.

## Créer une île World Machine

Pour retoucher une île existante, suivez le parcours ci-dessous. Pour une nouvelle île issue de World Machine, utilisez directement le bouton latéral **Importer une île World Machine** ; aucune île de base à ouvrir. Conservez `Template_Iles_Anno_1800.tmd` et `WorldMachineEmptyBase.zip` avec le programme. Voir [World Machine](FR-WorldMachine).

## Ouvrir une île

| Bouton | À quoi sert-il ? |
| --- | --- |
| Ouvrir une île du jeu | Rechercher une île dans les archives de votre installation. |
| Parcourir… | Indiquer le dossier du jeu si nécessaire. |
| Rechercher les îles | Relire le catalogue pour le dossier sélectionné. |
| Ouvrir l’île sélectionnée | Préparer l’île choisie et la charger dans l’éditeur. |
| Interpréter une île extraite | Ouvrir des fichiers d’île déjà extraits. |
| Ouvrir une archive ZIP | Reprendre un projet exporté ou ouvrir une archive d’île compatible. Une île compilée est d’abord convertie. |

Le champ de recherche filtre la liste des îles. Le journal décrit l’opération en cours. Il n’est pas nécessaire d’extraire tout le jeu pour utiliser la recherche d’îles ou l’option d’aspect naturel.

## Un premier parcours

1. Ouvrez une île qui servira de base.
2. Dans **Terrain et objets**, retouchez le relief ou importez votre terrain.
3. Choisissez le biome et vérifiez l’emprise de l’île.
4. Validez le terrain.
5. Dans **Matériaux**, peignez si nécessaire puis utilisez **Appliquer au projet**. Préservez les poids World Machine si vous souhaitez les conserver.
6. Ajoutez les côtes constructibles et les objets utiles.
7. Vérifiez l’aperçu et exportez un ZIP de travail.
8. Utilisez **Exporter pour le jeu** pour préparer les fichiers destinés au jeu.

Importer un OBJ remplace le terrain du projet ouvert : ce n’est pas l’ouverture d’un projet complet. Les matériaux du fichier 3D ne sont pas importés.

## Trois étapes à distinguer

- **Aperçu** : montre un résultat ou un placement en attente.
- **Appliquer / Valider** : enregistre les modifications dans le projet actuellement ouvert.
- **Exporter** : écrit les fichiers sur le disque pour les conserver ou les utiliser en jeu.

Appliquer au projet ne remplace pas un export. Les opérations déjà appliquées, comme une côte ajoutée, ne sont pas annulées simplement en fermant la vue.

## Dossier du jeu et catalogue

L’installation Steam ou Ubisoft est recherchée automatiquement au premier démarrage. Si elle est introuvable, sélectionnez le dossier du jeu. La préparation charge les ressources nécessaires aux décors, mines, textures et à la worldmap. Le cache est réutilisé aux démarrages suivants.

Les chemins des îles sont recensés pendant la préparation initiale des ressources. La liste apparaît automatiquement à l’ouverture du sélecteur d’îles du jeu. Le catalogue est conservé sur disque et réutilisé tant que les archives du jeu ne changent pas. Les fichiers complets d’une île ne sont extraits qu’après sa sélection.

Les colonnes **Côtes** et **Bâti d’origine** aident à choisir une île. La première indique les zones prévues pour un comptoir. La seconde signale les constructions d’origine, notamment celles d’une quête ou d’un personnage tiers. Vérifiez le littoral de la copie avant son export.

[Régions et navigation](FR-Regions) · [Import World Machine](FR-WorldMachine)
