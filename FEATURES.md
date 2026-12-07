# Fonctionnalités et suivi du développement

Mis à jour le **7 décembre 2026**. [Préversion v0.3.3.5](https://github.com/MrSpinoQc/custom-emergency-light-kits/releases/tag/v0.3.3.5) · [Dépendances](COMPATIBILITE.md)

## Génération 0.4.0.0 en préparation

La qualification de la distribution autonome est en cours. Elle doit couvrir une installation neuve depuis les ZIP, les variantes réellement livrées et la combinaison exacte du cœur et de l’adaptateur facultatif. Les téléchargements et validations ci-dessous restent rattachés à leurs versions respectives. Le prochain état de livraison paraîtra ici et dans les Releases.

## Sadler V05 R4 · CELK v0.3.3.5

Disponible avec le lecteur `0.3.3-socle.8` et le panneau J intégré. En GTA solo, Julien a confirmé les cabochons noirs au repos sur les deux montages, la double flèche, la pause, la reprise et l’extinction au repli. L’adaptateur facultatif ox_lib a été contrôlé en simulation. L’essai à deux clients est reporté. [Installation](https://github.com/MrSpinoQc/custom-emergency-light-kits/blob/72b27ecdac25e99c4d0d989447cf4b6bb33b6beb/versions/0.3.3.5/INSTALLATION.md)

## Correctif 0.3.3.2

Le panneau **J/F6** conserve son fond transparent. L’essai GTA solo **F6 puis Échap** a réussi sur la Kuruma avec le build final. Les essais GTA de J sur le Sadler et de F10 administration restent à faire. [Mise à jour](https://github.com/MrSpinoQc/custom-emergency-light-kits/blob/v0.3.3.2/versions/0.3.3.2/INSTALLATION.md)

## Disponible dans CELK 0.3.3.1 (Interface)

| Fonctionnalité | Ce que tu peux essayer |
| --- | --- |
| **Sadler V01** | Montages Police et Remorqueur dans un même ensemble, avec la diffusion de la flèche droite active. |
| **J et F6** | J regroupe Volet, Motif et Éclairage sur le Sadler. F6 affiche les montages en cartes et signale celui qui est installé. |
| **F10 facultatif** | L’administration des packs distingue l’état actif et la sélection au redémarrage. Le droit serveur `celk.admin.packs` est requis. |
| **Adaptateurs facultatifs** | Raccords CELK pour Qbox, LVC et les panneaux ox_lib. Le panneau J/F6 intégré prend la relève si le fournisseur est indisponible. |

FiveM rapporte 35 contrôles logiciels réussis. L’essai GTA sur cette version a révélé un écran noir. Les quatre blocs GTA solo du Sadler concernent le lecteur précédent. [Installation](https://github.com/MrSpinoQc/custom-emergency-light-kits/blob/v0.3.3.1/versions/0.3.3.1/INSTALLATION.md)

## Disponible dans CELK 0.3.2

| Fonctionnalité | Ce que tu peux utiliser |
| --- | --- |
| **Phantom Grand Format Police** | Montage à 14 pièces, quatre types d’optiques et cinq scènes. |
| **Airport Bus Police V05** | Montage à 20 pièces, trois scènes et quatre modules blancs commandables individuellement. |
| **Kuruma V05** | Trois variantes dans un ensemble, avec reprise du choix enregistré et feux éteints après recréation du véhicule vérifiée en solo. |
| **Commandes FiveM** | **F6** pour les montages, **J** pour les scènes et commandes disponibles, **Q** pour les éclats. |
| **Dépôt de packs** | Configuration initiale puis extraction, préparation et redémarrage. Le préparateur applique la politique de provenance choisie et génère les déclarations de packs et de modèles. |
| **Qbox et LVC** | Adaptateurs facultatifs pour CELK 0.3.2, distribués séparément. Les résultats valent pour les versions de la [matrice](COMPATIBILITE.md). |

[Catalogue](PACKS.md) · [Installation](versions/0.3.2/INSTALLATION.md) · [Archives](README.md#archives)

## À qualifier

- **Multijoueur** · synchronisation et visibilité avec plusieurs clients.
- **Performance sous charge** · mesures en jeu avec plusieurs véhicules équipés.


## Documentation et travaux en cours

Le [catalogue](PACKS.md) relie chaque montage à sa version. Les rendus Studio montrent les optiques seules sur établi. Les planches de pose illustrent les pivots des montages publiés sur des silhouettes génériques. Les [intégrations externes](COMPATIBILITE.md) gardent leur propre périmètre d’essai.

## Confirmé pour plus tard

| Fonctionnalité | Périmètre prévu |
| --- | --- |
| **Catalogue en jeu** | Parcourir les véhicules et leurs kits d’éclairage dans FiveM. |
| **Accès par métier et grade** | Définir les accès Police et Ambulance et prévoir un menu de gestion pour les responsables. Les règles précises seront définies pendant la conception. |
| **Véhicules tiers** | Ajouter un parcours pour importer, équiper et qualifier des modèles tiers compatibles. |

Les guides de création de pièces 3D avec l’IA sont envisagés. L’Atelier reste l’outil de préparation des montages.

## Reporté

L’ajustement des montages en jeu par un administrateur est prévu à une étape ultérieure. La pose se règle actuellement dans l’Atelier.

## Soutenir le développement

Un Patreon est envisagé pour partager des nouvelles plus régulières. La formule et le rythme restent à définir. Les annonces et les téléchargements publics restent accessibles sur GitHub.

[Proposer une fonctionnalité ou signaler un problème](https://github.com/MrSpinoQc/custom-emergency-light-kits/issues)
