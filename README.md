# Polaire 3D

Guide interactif de pointage manuel pour la Sky-Watcher Star Adventurer 2i avec un support en L, une Askar 60F et une ASI533MC Pro.

## Démarrage

Télécharge le fichier [index.html](index.html) en cliquant sur **Download raw file** dans GitHub. Ouvre-le dans un navigateur récent avec JavaScript activé. Le pointage 3D, tous les schémas et 24 photos sont disponibles hors ligne. Les autres photos nécessitent Internet.

1. Clique sur la date pour saisir ton lieu et ton heure de visée. L’exemple initial est réglé à 45° N et 5° E. Le fuseau est celui de Paris, même si tu changes de longitude.
2. Choisis une cible du catalogue ou saisis ses coordonnées J2000.
3. Après la mise en station, reproduis la position de départ indiquée ou centre une étoile repère. Pour Orion, essaie **Mintaka centrée**.
4. Clique sur **Animer le pointage**. La vue **Axe AD** montre le contrepoids comme l’aiguille des heures, vu depuis le côté oculaire du viseur polaire, tête droite. La vue **Axe Déc.** permet de vérifier le second mouvement.
5. Contrôle le champ dans ASIStudio. Pour certains décalages vers l’est, **Calculs et méthode sur le terrain** indique aussi le temps de dérive approximatif, suivi arrêté.

## Catalogue de cadrage

Le catalogue intégré fonctionne hors ligne. Ses 345 entrées comprennent 304 objets du ciel profond (les 110 numéros Messier et 194 autres cibles), 12 compositions, 25 repères et 4 objets du Système solaire.

1. Clique sur **Catalogue** et cherche un nom ou un numéro. Filtre les résultats par famille, taille dans le cadre et hauteur à l’heure choisie.
2. Choisis une carte. Le carré vert correspond au capteur entier. **Vue large** révèle les extensions qui dépassent, dans la zone assombrie.
3. Déplace le curseur de rotation ou essaie **Meilleur angle**. Le calcul cherche à réduire la dimension projetée la plus encombrante par pas de 1°. L’angle se mesure depuis le nord céleste vers l’est. Il faut ajuster la caméra soi-même.
4. Clique sur **Viser avec la monture 3D** pour reprendre le guidage manuel. **Voir le cadrage** rouvre la fiche.

L’Askar 60F à sa focale native de 408 mm et les 3 008 × 3 008 pixels de 3,76 µm de l’ASI533MC Pro donnent un champ carré de 95,29′ et un échantillonnage de 1,90″/pixel. Les dimensions en pixels décrivent le rectangle englobant les contours projetés, même si une partie est hors cadre. Le pourcentage indique la largeur ou la hauteur occupée. Les filtres de la galerie utilisent l’orientation nord en haut. Une petite cible occupe moins de 12 % du côté le plus chargé.

Les contours sont des estimations. Les détails et le fond étoilé sont illustratifs. Les limites des nébuleuses varient avec la source et le traitement. Si l’orientation est inconnue, le grand axe est placé au nord par convention. Les dimensions des disques de la Lune et des planètes sont recalculées pour l’instant et le lieu choisis, sans modéliser les anneaux. Les étoiles de référence sont des repères ponctuels.

## Comparer la photo et le schéma

Sur la fiche, la **photo est à gauche** et le **schéma à droite** dans un seul cadre. Fais glisser la ligne vers la droite pour afficher davantage de photo. Les boutons **Photo**, **50 / 50** et **Schéma** permettent de choisir une vue directement. Au clavier, utilise Tab puis les flèches, Début ou Fin. Le réglage est partagé avec les vignettes jusqu’au rechargement de la page.

- Le curseur du catalogue agit sur les vignettes dont la photo est chargée. **Charger les photos** complète la page affichée. Pour télécharger un seul champ, ouvre directement sa fiche.
- Les 24 premières photos de la sélection initiale sont intégrées, dont M42 avec NGC 1977, M31, M45 et les quatre objets du Système solaire. Les autres champs sont demandés au CDS à l’ouverture de la fiche. Pour une cible personnelle, clique sur **Charger DSS2**. Seules les coordonnées célestes et les paramètres du champ figurent dans la requête, jamais le contenu du fichier `.env`. Le serveur reçoit les informations réseau habituelles, dont l’adresse IP.
- Les deux vues suivent la rotation du capteur. En **Vue large**, la comparaison reste limitée au carré vert. Le schéma montre le reste du champ. En cas de coupure réseau, le schéma reste utilisable et **Réessayer** permet de relancer le chargement.
- Pour les champs fixes, les images du relevé DSS2 sont centrées sur les coordonnées J2000, en projection tangente, avec une marge de 43 % en largeur pour les rotations. Luminosité, couleur, signal et étoiles saturées dépendent des archives. Le résultat de tes poses sera différent. Pour les planètes et la Lune, les photos de référence sont redimensionnées en fonction du diamètre apparent. La phase, les détails de surface et l’orientation des anneaux sont illustratifs.

## Garder son lieu sur son ordinateur

Pour réutiliser un lieu sans le publier, conserve un fichier `.env` sur ton ordinateur. Après avoir téléchargé ou cloné le projet, crée ce fichier dans son dossier avec la commande suivante si tu n’en as pas encore.

```sh
cp -n .env.example .env
```

Modifie les deux lignes en degrés décimaux. Voici les valeurs de démonstration.

```dotenv
LATITUDE=45.0
LONGITUDE=5.0
```

Dans l’application, clique sur la date, puis sur **Charger .env**. Sélectionne le fichier et clique sur **Appliquer**. Sur Mac, utilise **⌘ + ⇧ + .** pour afficher les fichiers cachés dans le sélecteur. La longitude est positive à l’est et négative à l’ouest.

Le navigateur lit uniquement le fichier que tu sélectionnes, en mémoire, pour la session en cours. Recharge-le à la prochaine ouverture. Utilise un fichier réservé aux deux coordonnées. L’application refuse les autres clés. Le fichier `.env` est ignoré par Git. Garde tes données personnelles en dehors de `.env.example` et de `index.html`.

## Limites

L’application fonctionne en hémisphère Nord et simule la monture sans la piloter. L’alignement polaire ne donne pas l’orientation initiale du tube. Les temps d’animation sont illustratifs. Les calculs ne tiennent pas compte du relief ni de la réfraction. La géométrie du matériel est approximative et les collisions ne sont pas détectées.

Soutiens le tube avant de desserrer un frein et vérifie le passage des câbles et du contrepoids. Ne vise jamais le Soleil avec ce montage.

## Crédits

- Sélection adaptée d’[OpenNGC](https://github.com/mattiaverga/OpenNGC), Mattia Verga et contributeurs. Les données de catalogue adaptées (sélection, identifiants, traduction, arrondis et regroupements) sont diffusées sous [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). M102 est associé ici à [NGC 5866](https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-102/). M40 et M73 utilisent des tailles indicatives.
- Étoiles brillantes Hipparcos via [D3-Celestial](https://github.com/ofrohn/d3-celestial), Olaf Frohn.
- [Astronomy Engine](https://github.com/cosinekitty/astronomy) 2.1.19, Don Cross, licence MIT.
- [Three.js](https://threejs.org/) r160, licence MIT.
- [Inter](https://rsms.me/inter/), SIL Open Font License.
- Images DSS2 via [CDS HiPS2FITS](https://alasky.cds.unistra.fr/hips-image-services/hips2fits). The Digitized Sky Surveys were produced at the Space Telescope Science Institute under U.S. Government grant NAG W-2166. The images of these surveys are based on photographic data obtained using the Oschin Schmidt Telescope on Palomar Mountain and the UK Schmidt Telescope. The plates were processed into the present compressed digital form with the permission of these institutions. [Conditions d’utilisation du DSS](https://outerspace.stsci.edu/pages/viewpage.action?pageId=445025800) pour la science et l’éducation, hors usage commercial.
- Lune [PIA00302](https://images.nasa.gov/details/PIA00302), Jupiter [PIA00343](https://images.nasa.gov/details/PIA00343) et Mars [PIA00407](https://images.nasa.gov/details/PIA00407) par NASA/JPL/USGS. Saturne [PIA11141](https://images.nasa.gov/details/PIA11141) par NASA/JPL/Space Science Institute.
- [Notice de la Star Adventurer 2i](https://inter-static.skywatcher.com/downloads/staradventurer2i_upgradekit_installation.pdf).

Les mentions de licence des bibliothèques et de la police figurent dans le fichier HTML.
