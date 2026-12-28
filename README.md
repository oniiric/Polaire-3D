# Polaire 3D

Guide interactif de pointage manuel pour la Sky-Watcher Star Adventurer 2i avec un support en L. Le cadrage se règle pour la lunette ou l’objectif et la caméra de ton choix.

## Démarrage

Télécharge le fichier [index.html](index.html) en cliquant sur **Download raw file** dans GitHub. Ouvre-le dans un navigateur récent avec JavaScript activé. Le pointage 3D, les listes de matériel, les schémas et les photos des 344 fiches fonctionnent hors ligne. Internet sert à étendre les photos pour les grands champs ou à afficher la photo d’une cible libre.

1. Clique sur **Matériel** et règle ton profil. Clique sur la date pour saisir ton lieu et ton heure de visée. L’exemple initial est réglé à 45° N et 5° E. Le fuseau est celui de Paris, même si tu changes de longitude.
2. Choisis une cible du catalogue ou saisis ses coordonnées J2000.
3. Après la mise en station, reproduis la position de départ indiquée ou centre une étoile repère. Pour Orion, essaie **Mintaka centrée**.
4. Clique sur **Animer le pointage**. La vue **Axe AD** montre le contrepoids comme l’aiguille des heures, vu depuis le côté oculaire du viseur polaire, tête droite. La vue **Axe Déc.** permet de vérifier le second mouvement.
5. Contrôle le champ dans ton logiciel de capture. Pour certains décalages vers l’est, **Calculs et méthode sur le terrain** indique aussi le temps de dérive approximatif, suivi arrêté.

## Catalogue de cadrage

Le catalogue intégré fonctionne hors ligne. Ses 344 fiches comprennent 304 objets du ciel profond (les 110 numéros Messier et 194 autres cibles), 11 compositions, 25 repères et 4 objets du Système solaire.

1. Clique sur **Catalogue** et cherche un nom ou un numéro. Filtre les résultats par famille, taille dans le cadre et hauteur à l’heure choisie.
2. Choisis une carte. Une seule fiche réunit les noms **Grande Nébuleuse** et **Nébuleuse d’Orion**. Choisis **M42 seule** ou **M42 + l’Homme qui court** pour modifier le centre de la photo, du schéma et du pointage. Le filtre **Compositions** propose directement le second cadrage. Le cadre vert correspond au capteur entier. **Vue large** révèle les extensions qui dépassent, dans la zone assombrie.
3. Déplace le curseur de rotation ou essaie **Meilleur angle**. Le calcul cherche à réduire la dimension projetée la plus encombrante par pas de 1°. L’angle se mesure depuis le nord céleste vers l’est. Il faut ajuster la caméra soi-même.
4. Clique sur **Viser avec la monture 3D** pour reprendre le guidage manuel. **Voir le cadrage** rouvre la fiche.

Le champ de chaque axe est calculé par 2 × arctan(dimension utile du capteur / (2 × focale effective)). L’échantillonnage au centre vaut environ 206,265 × taille du pixel en µm × binning / focale effective en mm. Les dimensions en pixels décrivent le rectangle englobant les contours projetés, même si une partie est hors cadre. Le pourcentage indique la largeur ou la hauteur occupée. Les filtres de la galerie utilisent l’orientation nord en haut. Une petite cible occupe moins de 12 % du côté le plus chargé.

Les contours sont des estimations. Les détails et le fond étoilé sont illustratifs. Les limites des nébuleuses varient avec la source et le traitement. Si l’orientation est inconnue, le grand axe est placé au nord par convention. Les dimensions des disques de la Lune et des planètes sont recalculées pour l’instant et le lieu choisis, sans modéliser les anneaux. Les étoiles de référence sont des repères ponctuels.

## Comparer la photo et le schéma

Sur la fiche, la **photo est à gauche** et le **schéma à droite** dans un seul cadre. Fais glisser la ligne vers la droite pour afficher davantage de photo. Les boutons **Photo**, **50 / 50** et **Schéma** permettent de choisir une vue directement. Au clavier, utilise Tab puis les flèches, Début ou Fin. Le réglage est partagé avec les vignettes jusqu’au rechargement de la page.

- Le curseur agit sur toutes les vignettes de la page. Chaque fiche possède une photo, avec un deuxième champ pour Orion. Les images du ciel profond et des étoiles couvrent environ 2,27° de côté autour du centre. Si le capteur couvre un champ plus grand, la photo garde son échelle et les marges non couvertes apparaissent en bleu-gris.
- Pour charger un champ étendu en ligne, ouvre la fiche concernée ou clique sur **Étendre les champs** pour toute la page. Pour une cible personnelle, clique sur **Charger DSS2**. Seules les coordonnées célestes et les paramètres du champ figurent dans la requête, jamais le contenu du fichier `.env`. Le serveur reçoit les informations réseau habituelles, dont l’adresse IP.
- Les deux vues suivent la rotation du capteur. En **Vue large**, la comparaison reste limitée au cadre vert. Le schéma montre le reste du champ. En cas de coupure réseau, le schéma reste utilisable et **Réessayer** permet de relancer le chargement.
- Pour les champs fixes, les images du relevé DSS2 sont centrées sur les coordonnées J2000, en projection tangente, avec une marge couvrant la diagonale pour les rotations. Luminosité, couleur, signal et étoiles saturées dépendent des archives. Le résultat de tes poses sera différent. Pour les planètes et la Lune, les photos de référence sont redimensionnées en fonction du diamètre apparent. La phase, les détails de surface et l’orientation des anneaux sont illustratifs.

## Changer de matériel

Ouvre **Matériel** depuis la barre du haut, la fiche d’une cible ou le catalogue. Sur mobile, cherche le bouton en forme d’appareil photo. Aucun fichier de configuration n’est nécessaire.

1. Choisis une optique parmi 15 lunettes et télescopes ou 17 focales d’objectif de 14 à 600 mm. La sélection renseigne la focale et remet le facteur à 1.
2. Choisis l’une des 12 références de caméras astro ou l’un des 9 boîtiers photo. La sélection renseigne la résolution et le pas des pixels et remet le binning à 1. Pour les boîtiers, le pas est estimé à partir de la largeur du capteur et de la définition de la photo.
3. Vérifie le champ dans l’aperçu. Adapte le facteur si tu utilises un réducteur ou une Barlow. Clique sur **Appliquer**.

Cette sélection de matériels courants sert à simuler le cadrage. Elle ne constitue ni un classement des ventes ni une garantie de compatibilité mécanique ou de capacité de charge. Vérifie la variante exacte de ton matériel.

<details>
<summary>Matériel proposé et documentation des fabricants</summary>

| Fabricant | Modèles ou séries |
| --- | --- |
| [Askar](https://www.sharpstar-optics.com/Products_1/60F.html) | 60F, 71F, FRA300 Pro, FRA400 |
| [William Optics](https://williamoptics.com/products/cat-91-wifd) | RedCat 51, 61, 71 et 91 WIFD, Zenithstar 61 II |
| [Sky-Watcher](https://www.skywatcher.com/) | Evostar 72ED, 80ED, 150PDS, Quattro 150P |
| [Celestron](https://www.celestron.com/) | C6, EdgeHD 8 |
| [ZWO](https://www.zwoastro.com/product/asi533-pro-series/) | ASI533, 2600, 585, 294, 183, 6200, 071, 1600 et 678 |
| [Player One](https://player-one-astronomy.com/) | Ares-C Pro, Poseidon-C Pro, Uranus-C Pro |
| [Canon](https://asia.canon/en/support/6200098100) | EOS 600D, 6D, 6D Mark II, Ra |
| [Nikon](https://downloadcenter.nikonimglib.com/) | D5300, D5600, D780, Z6 II |
| [Sony](https://www.sony.fr/electronics/support) | α7 III |

</details>

### Réglages manuels

Choisis **Saisie libre** si ton matériel manque. Sélectionne **Nouveau** pour créer un profil. Donne-lui un nom distinct pour conserver les autres réglages de la session.

- Saisis la focale native en millimètres et le facteur optique. Utilise 1 si tu as déjà indiqué la focale effective. Un réducteur de 0,8× et une focale de 500 mm donnent 400 mm.
- Renseigne la largeur et la hauteur en pixels natifs, la taille d’un pixel en micromètres et le binning. Les pixels sont supposés carrés. Pour un recadrage centré, indique les dimensions de la zone lue avant binning. Les éventuels pixels incomplets en bord de bloc sont écartés.
- Vérifie l’aperçu puis clique sur **Appliquer**. Le cadre, les proportions, l’échantillonnage, le nombre de pixels occupés et le meilleur angle tiennent compte de la configuration. Les schémas ne modélisent ni le vignettage ni la distorsion. Les axes et le dessin de la monture 3D restent ceux de la Star Adventurer 2i.

## Conserver son profil en privé

Les profils sont conservés en mémoire pour la session. Pour retrouver le dernier matériel appliqué, coche **Retenir ce matériel dans ce navigateur** avant de valider. Seuls son nom et ses réglages optiques sont enregistrés localement, sans les coordonnées du lieu. Décoche la case et valide pour les effacer. En navigation privée ou si tu déplaces le fichier HTML, cette mémoire peut être perdue.

**Exporter .env** télécharge une copie du profil affiché et du lieu. Utilise un fichier par configuration. Tu peux aussi copier [.env.example](.env.example) sous le nom `.env` et modifier ces valeurs fictives.

```dotenv
LATITUDE=45
LONGITUDE=5
PROFILE=Exemple 400 mm
FOCAL_MM=400
FACTOR=1
WIDTH_PX=3600
HEIGHT_PX=2400
PIXEL_UM=3.5
BIN=1
```

Ouvre **Matériel → Charger .env** ou clique sur la date et sélectionne **Charger .env**, puis **Appliquer**. Sur Mac, **⌘ + ⇧ + .** affiche les fichiers cachés dans le sélecteur. Pour retrouver aussi ton lieu, rouvre ton fichier à chaque nouvelle session. Un ancien fichier contenant seulement le lieu reste utilisable. Pour importer seulement le matériel, retire les deux lignes du lieu.

Le fichier reste local. Ne publie pas ton `.env` ni ses copies ou archives. Utilise un fichier dédié à Polaire 3D, sans autres clés. Dans ce dépôt, seuls `.env.example` et les paramètres fictifs de l’application servent d’exemple. La longitude est positive à l’est et négative à l’ouest.

## Limites

L’application fonctionne en hémisphère Nord et simule la monture sans la piloter. L’alignement polaire ne donne pas l’orientation initiale du tube. Les temps d’animation sont illustratifs. Les calculs ne tiennent pas compte du relief ni de la réfraction. La géométrie du matériel est approximative et les collisions ne sont pas détectées.

Soutiens le tube avant de desserrer un frein et vérifie le passage des câbles et du contrepoids. Ne vise jamais le Soleil avec ce montage.

## Crédits

- Sélection adaptée d’[OpenNGC](https://github.com/mattiaverga/OpenNGC), Mattia Verga et contributeurs. Les données de catalogue adaptées (sélection, identifiants, traduction, arrondis et regroupements) sont diffusées sous [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). M102 est associé ici à [NGC 5866](https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-102/). M40 et M73 utilisent des tailles indicatives.
- Étoiles brillantes Hipparcos via [D3-Celestial](https://github.com/ofrohn/d3-celestial), Olaf Frohn.
- [Astronomy Engine](https://github.com/cosinekitty/astronomy) 2.1.19, Don Cross, licence MIT.
- [Three.js](https://threejs.org/) r160, licence MIT.
- [Inter](https://rsms.me/inter/), SIL Open Font License.
- Champs DSS2 recadrés, reprojetés et compressés. Les images DSS2 et leurs adaptations sont sous [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), selon les [conditions de diffusion du STScI](https://stdatu.stsci.edu/publishing/data-use). Images DSS2 via [CDS HiPS2FITS](https://alasky.cds.unistra.fr/hips-image-services/hips2fits). The Digitized Sky Surveys were produced at the Space Telescope Science Institute under U.S. Government grant NAG W-2166. The images of these surveys are based on photographic data obtained using the Oschin Schmidt Telescope on Palomar Mountain and the UK Schmidt Telescope. The plates were processed into the present compressed digital form with the permission of these institutions. [Conditions d’utilisation du DSS](https://outerspace.stsci.edu/pages/viewpage.action?pageId=445025800) pour la science et l’éducation, hors usage commercial.
- Lune [PIA00302](https://images.nasa.gov/details/PIA00302), Jupiter [PIA00343](https://images.nasa.gov/details/PIA00343) et Mars [PIA00407](https://images.nasa.gov/details/PIA00407) par NASA/JPL/USGS. Saturne [PIA11141](https://images.nasa.gov/details/PIA11141) par NASA/JPL/Space Science Institute.
- [Notice de la Star Adventurer 2i](https://inter-static.skywatcher.com/downloads/staradventurer2i_upgradekit_installation.pdf).

Les mentions de licence des bibliothèques et de la police figurent dans le fichier HTML.
