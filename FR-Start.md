# Bien commencer

[Français](FR-Start) · [English](EN-Start) · [Deutsch](DE-Start)

[← Sommaire](FR-Home)

Ce guide décrit Anno1800IslandTool **46.173**. Il vous accompagne de l’ouverture d’une île à son export pour le jeu.

## Installation et langue

Décompressez l’archive du programme dans un dossier, puis lancez `Anno1800IslandTool.UI.exe`. Gardez les autres fichiers de l’archive à côté du programme. Au démarrage, choisissez **Français**, **English**, **Deutsch** ou la détection automatique.

L’éditeur fonctionne sous Windows. La vue GPU 3D utilise Direct3D 11. Gardez votre île d’origine et exportez vos essais sous des noms différents.

## Ouvrir une île

| Bouton | À quoi sert-il ? |
| --- | --- |
| Ouvrir une île du jeu | Rechercher une île dans les archives de votre installation. |
| Parcourir… | Indiquer le dossier du jeu si nécessaire. |
| Rechercher les îles | Construire la liste des îles disponibles. Le premier passage peut être long. |
| Ouvrir l’île sélectionnée | Préparer l’île choisie et la charger dans l’éditeur. |
| Interpréter une île extraite | Ouvrir des fichiers d’île déjà extraits. |
| Ouvrir une archive ZIP | Reprendre un projet exporté ou ouvrir une archive d’île compatible. Une île compilée est d’abord convertie. |

Le champ de recherche filtre la liste des îles. Le journal décrit l’opération en cours. Il n’est pas nécessaire d’extraire tout le jeu pour utiliser la recherche d’îles ou l’option d’aspect naturel.

## Un premier parcours

1. Ouvrez une île qui servira de base.
2. Dans **Éditeur terrain GPU 3D**, retouchez le relief ou importez votre terrain.
3. Choisissez le biome et vérifiez l’emprise de l’île.
4. Validez le terrain.
5. Dans **Éditeur matériaux**, utilisez la topologie, puis **Appliquer au projet**.
6. Ajoutez les côtes constructibles et les objets utiles.
7. Vérifiez l’aperçu et exportez un ZIP de travail.
8. Utilisez **Exporter l’île compilée** pour préparer les fichiers destinés au jeu.

Importer un OBJ remplace le terrain du projet ouvert : ce n’est pas l’ouverture d’un projet complet. Les matériaux du fichier 3D ne sont pas importés.

## Trois étapes à distinguer

- **Aperçu** : montre un résultat ou un placement en attente.
- **Appliquer / Valider** : enregistre les modifications dans le projet actuellement ouvert.
- **Exporter** : écrit les fichiers sur le disque pour les conserver ou les utiliser en jeu.

Appliquer au projet ne remplace pas un export. Les opérations déjà appliquées, comme une côte ajoutée, ne sont pas annulées simplement en fermant la vue.
