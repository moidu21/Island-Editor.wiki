# Enregistrer et exporter

[Français](FR-Export) · [English](EN-Export) · [Deutsch](DE-Export)

[← Sommaire](FR-Home)

## Quel export choisir ?

| Export | Usage |
| --- | --- |
| **Exporter ZIP** | Garder une version de travail que l’éditeur peut rouvrir. |
| **Exporter l’île compilée** | Produire une archive contenant les fichiers au format du jeu. |

Un ZIP de travail et un ZIP compilé ne sont pas interchangeables pour l’installation d’un mod. Le mot ZIP décrit l’archive, pas son usage.

## Avant l’export

1. Validez les retouches et les placements dans la vue GPU 3D.
2. Appliquez la peinture dans la fenêtre Matériaux.
3. Si vous utilisez l’aspect naturel, appliquez son réglage puis la fenêtre Matériaux.
4. Vérifiez les côtes enregistrées et les ressources de l’île.
5. Choisissez un nouveau nom de fichier pour garder un point de retour.

Si aucune côte n’est enregistrée, l’éditeur demande si vous voulez continuer. Choisissez **Non** pour ajouter une côte, ou **Oui** si cette absence est volontaire. La présence de côtes ne garantit pas que chaque endroit soit adapté à un comptoir.

## Export compilé

Cliquez sur **Exporter l’île compilée**, puis lancez l’export dans la fenêtre qui s’ouvre. Choisissez la destination du ZIP. Le programme prépare les données, écrit les ressources nécessaires, puis les convertit au format du jeu.

Lisez le journal pour suivre les étapes. Une grande île peut demander beaucoup de temps et de mémoire, notamment avant la conversion finale. Attendez le message de fin. **Annuler** demande l’arrêt de l’opération en cours.

## Utiliser l’archive dans un mod

Décompressez l’archive compilée. Conservez les chemins de dossiers attendus par votre mod. Si un dossier **data** accompagne l’île, copiez également son contenu dans le **data** du mod en conservant toute son arborescence.

Avec l’aspect naturel, ce dossier contient notamment les ressources de matériaux personnalisées. Copier seulement les fichiers d’île peut donner un résultat incorrect. Conservez ensemble les fichiers provenant du même export.

L’export prépare l’île ; l’intégration à la carte ou à la session dépend de votre mod. Le wiki ne suppose pas que déposer un ZIP dans le jeu installe automatiquement une nouvelle île.

## Vérifier le résultat

Rouvrez le ZIP de travail pour contrôler la sauvegarde. Testez ensuite la version compilée en jeu : relief de près et de loin, peinture, côtes constructibles, ressources, rivières et détails de surface.

En cas de différence, consultez le [dépannage](FR-Help). Gardez un export précédent fonctionnel pour comparer.
