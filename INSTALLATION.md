# Installer Custom Emergency Light Kits

1. Choisis le parcours qui correspond au pack et relève les prérequis dans [Dépendances](COMPATIBILITE.md).
2. Télécharge les ZIP du cœur, du préparateur et de l’ensemble indiqués dans son guide. Si un adaptateur répond à ton besoin, télécharge sa version séparément.
3. Compare les empreintes SHA-256 publiées, puis prépare l’installation dans un environnement de test. Sous PowerShell, exécute `Get-FileHash -Algorithm SHA256` sur chaque ZIP.
4. Suis le démarrage du guide, puis vérifie que le pack apparaît et qu’un montage s’ouvre, s’allume et s’éteint. Pour une mise à jour, [sauvegarde la configuration et les données de CELK](MISES-A-JOUR.md#retour-arrière) avant de remplacer les fichiers.

Pour **CELK v0.3.3.5** et le Sadler V05 R4, prendre les [ZIP de la préversion](https://github.com/MrSpinoQc/custom-emergency-light-kits/releases/tag/v0.3.3.5) et suivre le [guide d’installation](https://github.com/MrSpinoQc/custom-emergency-light-kits/blob/72b27ecdac25e99c4d0d989447cf4b6bb33b6beb/versions/0.3.3.5/INSTALLATION.md). Préparer R4 dans une instance distincte du R3.

> [!WARNING]
> **CELK 0.3.3.1 peut afficher un écran noir dans FiveM.** Le correctif est disponible en [0.3.3.2](https://github.com/MrSpinoQc/custom-emergency-light-kits/releases/tag/v0.3.3.2). Le [guide 0.3.3.1](https://github.com/MrSpinoQc/custom-emergency-light-kits/blob/v0.3.3.1/versions/0.3.3.1/INSTALLATION.md) documente les installations historiques.

Pour **CELK 0.3.3.2**, suivre le [guide d’installation et de mise à jour](https://github.com/MrSpinoQc/custom-emergency-light-kits/blob/v0.3.3.2/versions/0.3.3.2/INSTALLATION.md). Remplacer ensemble le cœur et le préparateur et garder les montages existants.

Pour **CELK 0.3.2** et ses ensembles Phantom, Airport Bus et Kuruma, suivre le [guide 0.3.2](versions/0.3.2/INSTALLATION.md).

[Script et ensembles](README.md#téléchargements) · [Dépendances et intégrations](COMPATIBILITE.md) · [Catalogue](PACKS.md)

## Guides des versions archivées

- **CELK 0.3.1** · [Guide d’origine](versions/0.3.1/INSTALLATION.md) · [Préversion](https://github.com/MrSpinoQc/custom-emergency-light-kits/releases/tag/v0.3.1)
- **Hellfire Police V08** · [Préversion 0.2.0-rc.2-hellfire.5](https://github.com/MrSpinoQc/custom-emergency-light-kits/releases/tag/v0.2.0-rc.2-hellfire.5) · [Guide d’origine](versions/0.2.0-rc.2-hellfire.5/INSTALLATION.md)
- **Phantom Grand Format Police** · [Préversion 0.2.0-rc.1](https://github.com/MrSpinoQc/custom-emergency-light-kits/releases/tag/v0.2.0-rc.1) · [Guide d’origine](versions/0.2.0-rc.1/INSTALLATION.md)
- **Phantom · première revue publique** · [Guide 0.1.2](versions/0.1.2/INSTALLATION.md)
