# toXine — Streaming audio et vidéo sur Thomson TO8

**De la vidéo en couleur, avec du son synchronisé, sur un ordinateur 8 bits équipé d'un Motorola 6809 à 1 MHz.**

Toxine est un projet de compression et de lecture audio/vidéo conçu spécifiquement pour le Thomson TO8. Il exploite les modes graphiques, la mémoire vidéo et le convertisseur audio de la machine, ainsi que l'interface SDSTREAM, pour restituer des vidéos en streaming sans accélération du processeur.

[Forum system-cfg : discussion dédiée à l’audio et à la vidéo avec SDSTREAM](https://forum.system-cfg.com/viewtopic.php?f=25&t=10991&start=165).

Ce dépôt contient les versions publiques du lecteur Toxine sous forme de ROM MEMO7 et des fichiers vidéo de démonstration au format SDS.

> **Version expérimentale — utilisation recommandée dans DCMOTO pour le moment.** L’installation sur un TO8 réel nécessite une cartouche MEMO7 programmable et une extension SDSTREAM. L’encodeur et ses sources ne sont pas encore distribués.

## Téléchargement

Les fichiers sont disponibles dans la section **Releases** de ce dépôt.

| Fichier | Description |
| --- | --- |
| `.rom` | Cartouche MEMO7 contenant le lecteur Toxine. |
| `.sds` | Flux audio/vidéo prêt à être lu via SDSTREAM. |

Téléchargez la ROM associée à la vidéo que vous souhaitez regarder. Si une release propose plusieurs ROM, utilisez celle indiquée pour le fichier SDS correspondant dans les notes de version.

Aucune compilation, installation de Python ou conversion vidéo n'est nécessaire.

## Comment regarder une vidéo ?

1. Télécharger [DCMOTO](https://dcmoto.pages-perso.free.fr/), dans une version prenant en charge SDSTREAM (par exemple la version du 13 avril 2025 ou ultérieure).
2. Sélectionner le **Thomson TO8** comme machine émulée, à sa fréquence normale de 1 MHz.
3. Charger la ROM Toxine comme cartouche MEMO7 dans les supports amovibles de l'émulateur.
4. Sélectionner le fichier `.sds` comme support SDSTREAM, en le positionnant au début du flux. Si le sélecteur de fichiers masque les SDS, afficher tous les fichiers.
5. Réinitialiser le TO8 émulé et démarrer la cartouche si nécessaire.
6. Activer le son de l'émulateur.

Pour changer de vidéo ou relancer une démonstration, sélectionner le SDS souhaité, remettre le flux au début et redémarrer la cartouche. Changer également de ROM si la nouvelle vidéo nécessite un autre profil.

**Attention :** SDSTREAM et SDDRIVE sont deux systèmes différents. Un fichier SDS Toxine est un flux binaire séquentiel, et non une image de disquette. Il doit être utilisé directement, sans conversion.

## Utilisation sur un véritable TO8

Pour utiliser Toxine sur un TO8 physique, il est nécessaire de disposer :

- D'un Thomson TO8.
- D'une cartouche MEMO7 programmable et du matériel permettant d'y flasher la ROM Toxine correspondant aux fichiers SDS à lire.
- De l'extension [SDSTREAM](https://dcmoto.pages-perso.free.fr/bricolage/sdstream/index.html), à commander auprès de Daniel Coulom.
- D'une carte mémoire contenant les fichiers SDS de démonstration.

La [page officielle de SDSTREAM](https://dcmoto.pages-perso.free.fr/bricolage/sdstream/index.html) présente cette extension matérielle et constitue le point de référence pour son acquisition.

La principale difficulté reste actuellement la programmation de la cartouche MEMO7. Aucune solution de cartouche prête à l'emploi ni procédure détaillée de flashage n'est proposée dans ce dépôt pour le moment.

En attendant une solution d'installation plus accessible, il est recommandé d'utiliser DCMOTO pour découvrir Toxine.

## Caractéristiques techniques

La génération actuelle du codec, **T8R8**, repose sur les caractéristiques suivantes :

- Processeur Motorola 6809 à 1 MHz, sans accélération CPU.
- Vidéo en couleur, avec une palette matérielle de 4 096 couleurs possibles.
- Trois modes graphiques matériels, chacun disponible avec ou sans tramage temporel.
- Cadence vidéo adaptative, synchronisée avec le balayage de l'écran à 50 Hz.
- Audio mono sur le DAC 6 bits du TO8, à une fréquence effective proche de 8 kHz.
- Reconstruction différentielle des images, réutilisation des données présentes dans les différentes pages vidéo et préparation anticipée des images.
- Synchronisation audio/vidéo et ordonnancement déterministe des opérations en cycles 6809.
- Lecture continue du flux SDSTREAM, sans chargement préalable de la vidéo complète en RAM.

### Modes graphiques

| Mode matériel | Définition | Couleurs simultanées | Variante temporelle |
| --- | --- | --- | --- |
| Color clash | 320 × 200 | 16, avec deux couleurs par groupe horizontal de 8 pixels | Oui |
| Bitmap 16 couleurs | 160 × 200 | 16, sans contrainte locale de palette | Oui |
| Bitmap 4 couleurs | 320 × 200 | 4, sans contrainte locale de palette | Oui |

Le mode graphique est fixé pour chaque flux. Les définitions indiquées sont celles des modes matériels ; la zone utile de la vidéo peut être plus petite.

Les variantes temporelles alternent deux palettes à chaque VBL (50 Hz, soit un cycle complet de deux palettes à 25 Hz). Cette technique permet d'obtenir des nuances intermédiaires, notamment dans les tons sombres, au-delà des couleurs directement disponibles dans une palette. Elle complète le tramage spatial, avec une attention particulière portée au scintillement.

### Cadence vidéo

Le rafraîchissement matériel à 50 Hz n'implique pas que la vidéo contienne 50 images distinctes par seconde.

Toxine adapte le temps consacré à chaque image à sa complexité. L'objectif habituel est de reconstruire une image en deux VBL, soit environ 25 images par seconde, avec davantage de temps pour les images difficiles lorsque cela améliore la qualité. La cadence réelle dépend du contenu et des paramètres retenus à l'encodage.

### Audio

Les échantillons audio sont intégrés aux routines de reconstruction vidéo. Le lecteur alimente le DAC 6 bits pendant le traitement de l'image, sans dépendre d'une interruption périodique pour produire le son.

Les données audio sont préparées en fonction des instants effectifs d'émission des échantillons, afin de limiter les distorsions associées aux variations d'intervalle entre deux écritures DAC.

## Comment ça fonctionne ?

Toxine ne cherche pas à faire décoder du MPEG ou du H.264 directement par le 6809. Le travail de compression et de planification est réalisé à l'avance sur une machine moderne.

L'encodeur analyse les images et recherche un compromis entre qualité visuelle, volume de données à transférer et coût réel d'exécution sur le TO8. Le flux résultant contient des commandes spécialisées de reconstruction vidéo, des données audio et des opérations de contrôle.

Le lecteur exécute ces commandes au moyen de routines assembleur 6809 optimisées, appelées *kernels*. Elles permettent notamment de copier, répéter ou modifier des données graphiques, de réutiliser les images déjà présentes dans les pages mémoire et de préparer une nouvelle image pendant l'affichage de la précédente.

Les changements de page vidéo, les mises à jour de palette et les émissions audio sont planifiés à l'avance en tenant compte des contraintes de cycles du processeur.

L'objectif est d'exploiter au mieux les capacités du TO8 d'origine, plutôt que de lui adjoindre un décodeur vidéo externe.

## Compatibilité des fichiers

Le format SDS et le lecteur évoluent avec le projet. Un SDS doit être lu par une ROM possédant le même jeu de commandes et la même convention de décodage (ABI).

La génération T8R8 utilise notamment des profils distincts pour le color clash et les modes bitmap. Deux fichiers d'une même release ne sont donc pas nécessairement compatibles avec la même ROM si plusieurs profils sont distribués.

- Utiliser les associations ROM/SDS indiquées dans les notes de chaque release.
- Ne pas supposer qu'une ancienne ROM peut lire les nouvelles vidéos, ou inversement.
- La compatibilité avec les autres modèles Thomson n'est pas annoncée.

## État du projet

Toxine est en développement actif. Cette première distribution est destinée à faire découvrir le lecteur et à recueillir les retours sur les démonstrations dans DCMOTO.

- **Émulation :** plateforme de test publique actuelle.
- **TO8 physique :** nécessite de pouvoir flasher une cartouche MEMO7 et de disposer de l’extension SDSTREAM de Daniel Coulom. Aucune procédure détaillée d’installation n’est proposée à ce stade.
- **Encodeur :** non distribué pour le moment. La création de SDS à partir de vidéos personnelles n'est donc pas proposée dans ce dépôt.

Des défauts d'affichage, de cadence, de son ou de synchronisation peuvent subsister.

## Crédits et droits

Merci à Daniel Coulom pour [DCMOTO](https://dcmoto.pages-perso.free.fr/) et [SDSTREAM](https://dcmoto.pages-perso.free.fr/bricolage/sdstream/index.html), ainsi qu'à la communauté Thomson pour ses documentations, ses outils et ses expérimentations.

Les médias utilisés pour les démonstrations peuvent relever de droits distincts de ceux du logiciel Toxine. Consulter les crédits et les conditions accompagnant chaque release. La distribution de fichiers binaires n'implique pas que le logiciel ou les médias d'origine soient sous licence libre.

---

**toXine — Audio & Video Streaming on Thomson TO8.**
