# Peindre les matériaux

[Français](FR-Materials) · [English](EN-Materials) · [Deutsch](DE-Materials)

[← Sommaire](FR-Home)

L’éditeur de matériaux choisit ce qui recouvre le terrain : herbe, terre, roche, sable, neige… Il ne sculpte pas le relief. Les onglets **Peindre**, **Topologie** et **Réglages** regroupent les outils.

## Choisir le biome

Utilisez le jeu de matériaux du biome souhaité. **Charger materialset…** ouvre un jeu de matériaux depuis un fichier ; **Utiliser** sélectionne le jeu proposé. L’option d’inscription dans l’export conserve cette référence pour l’île. Le choix est partagé avec la vue GPU 3D.

## Peinture manuelle

| Contrôle | Utilisation |
| --- | --- |
| Mode peinture activé | Autorise la peinture dans la vue modifiable. |
| Matériau simple | Peint le matériau sélectionné. |
| Cellule terrain personnalisée | Peint un mélange préparé dans les réglages. |
| Rayon | Agrandit ou réduit le pinceau. |
| Force | Dose l’action du pinceau. |
| Falloff doux | Rend la transition du bord plus progressive. |
| Pickup | Prélève une cellule existante pour réutiliser son mélange. |
| Peindre avec la cellule pickup | Réutilise le mélange prélevé plutôt qu’un seul matériau. |
| Effacer pickup | Oublie le prélèvement actuel. |
| Protéger les zones de plage créées | Évite de repeindre les zones de plage protégées. Le sable ailleurs peut rester modifiable. |
| Annuler / Rétablir | Revient sur la peinture ou rétablit une opération disponible dans l’historique. |
| Appliquer au projet | Enregistre la peinture et prépare les tintmaps du projet. |

En 2D, le clic droit prélève une cellule. Dans la vue 3D des matériaux, utilisez **Ctrl+clic droit** pour prélever. Le clic gauche peint lorsque le mode peinture est actif. **Ctrl+molette** ajuste le zoom de la carte 2D.

## Peinture automatique par topologie

La topologie analyse les pentes et les formes du terrain pour choisir où mettre chaque matériau.

| Choix | Zone concernée |
| --- | --- |
| Surface plate | Plaines et surfaces peu inclinées. |
| Pente douce | Versants modérés. |
| Pente forte | Versants raides. |
| Crête | Parties localement saillantes. |
| Creux | Dépressions et parties localement encaissées. |

**Réglages conseillés du biome** remet une base adaptée au biome. Utilisez ce bouton avant vos ajustements personnels.

- **Plat jusqu’à** : augmenter ce seuil classe davantage de pentes parmi les zones plates.
- **Pente forte dès** : diminuer ce seuil fait commencer plus tôt les matériaux de pente forte.
- **Crête/creux dès** : diminuer le seuil rend la détection plus sensible.
- **Rayon (cases)** : une petite valeur analyse les formes locales ; une grande valeur considère un voisinage plus large.
- **Cellules multicouches du biome** : utilise des mélanges inspirés des îles d’origine plutôt que des aplats simples.
- **Limiter aux terres émergées** : évite de repeindre les fonds marins.
- **Exclure les cellules uniquement eau / plage** : conserve ces cellules ; une cellule mixte contenant aussi de la terre peut être modifiée.

**Afficher la vue topologique** sert au contrôle. **Mettre à jour image depuis topologie** applique la répartition à la copie de peinture. Cliquez ensuite sur **Appliquer au projet** : afficher la vue seule ne suffit pas.

## Cellules et seuils

Dans **Réglages → Créer / former une cellule terrain**, les emplacements appelés *slots* sont les composants d’un mélange de matériaux, sans rapport avec les emplacements de bâtiments.

**Mettre l’ID** ajoute le matériau choisi dans le composant sélectionné ; ajustez ses poids puis **Utiliser cette cellule**. **Vider** efface le mélange. **Assigner au seuil** réutilise la cellule pour l’eau profonde, l’eau faible, la plage, la terre basse ou la roche de pente. **Vider seuils** retire ces affectations.

Les outils de seuils répartissent les surfaces selon la hauteur. **Afficher la vue seuils** prévisualise cette répartition ; **Mettre à jour image peinture depuis seuils** l’applique à la copie de peinture. L’option de mélange conserve une transition avec les matériaux présents.

**Réinitialiser la copie** abandonne la peinture non appliquée. **Rafraîchir la vue** remet l’affichage à jour. Fermez ou appliquez les fenêtres de peinture avant de reprendre une autre modification importante du même projet.
