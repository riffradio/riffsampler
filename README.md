# Riff Sampler 3.2

Le Riff Sampler permet de lancer des samples audio à la souris ou au clavier, et dans ce second cas, ce même si la fenêtre n'a pas le focus ou est minimisée.

L'interface inclut un aide-mémoire visuel via deux fichiers textes (`reminder1.txt` et `reminder2.txt`) dans lesquels entrer les descriptions de vos sons. Ceux-ci s'afficheront automatiquement à côté des boutons correspondants. Un template est fourni pour faciliter la compréhension du format de ces fichiers.

![Interface du Riff Sampler v3.2](.github/assets/screenshot320.png)

Le Riff Sampler prend en charge les samples aux formats MP3, OGG et WAV. Il permet d'assigner jusqu'à 17 touches et autant de sons par banque de samples, et jusqu'à 999 banques parmi lesquelles naviguer. Chaque banque est placée dans un répertoire distinct avec ses propres samples, ses propres fichiers reminder, ainsi qu'un fichier `name.txt` qui permet de donner un nom à la banque.

Il peut jouer plusieurs samples en simultané, de les couper prématurément, avec ou sans fondu.

Le Riff Sampler a été initialement conçu par et pour Riff, donc avec un usage webradio en tête, mais pourra par exemple servir pour un usage streaming vidéo sur Twitch ou autre plateforme, notamment en l'absence d'appareil de type Streamdeck.

## Prérequis

- Pour ouvrir le fichier .mfa, vous aurez besoin de Clickteam Fusion 2.5 en édition standard ou supérieure (la Free Edition n'est pas compatible).
- L'exécutable fonctionne sous toutes les versions de Windows (Vista ou supérieur recommandé). Aucun fichier supplémentaire n'est requis en dehors de ce qui est contenu dans l'archive pour lancer le logiciel.
- Le logiciel est fourni sans banques de son. Vous devrez apporter vos propres sons, les placer dans les répertoires appropriés et les nommer correctement.

## Documentation complète

Le manuel d'utilisation complet est disponible dans sa dernière version via la [documentation de Riff](https://docs.riff-radio.org/opensource/manuel-riff-sampler-v3/). Un bouton dans l'interface du logiciel permet d'ouvrir un onglet de navigateur directement sur cette page.

Pour accéder à une version spécifique de la documentation, utilisez le Github de Riff. Par exemple [ici pour la version 3.2.0](https://github.com/riffradio/documentation-riff/blob/riffsampler-v3.2.0/docs/opensource/manuel-riff-sampler-v3.md).

## Message pour les développeurs

Vous aurez besoin d'une version récente de Clickteam Fusion 2.5 pour ouvrir le fichier "source" au format .mfa. La version standard, non-plus, non-dev, est en principe suffisante.

Le fichier est fourni "tel quel", sa logique, bien que bricolée avec fort peu d'élégance formelle, est suffisamment simple pour être compréhensible sans guide particulier.

## Licences

- Le sampler en lui-même (exécutable et fichier .MFA) est placé sous licence Mozilla Public License 2.0.
- Le logo Riff utilisé dans le logiciel est la propriété de l'Association Riff. Tous droits réservés.
