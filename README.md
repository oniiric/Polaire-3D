# Polaire 3D

Guide interactif de pointage manuel pour la Sky-Watcher Star Adventurer 2i avec un support en L, une Askar 60F et une ASI533MC Pro.

## Démarrage

Télécharge le fichier [index.html](index.html) en cliquant sur **Download raw file** dans GitHub. Ouvre-le dans un navigateur récent avec JavaScript activé. Toutes les dépendances sont intégrées. Aucun serveur ni accès à Internet ne sont nécessaires.

1. Clique sur la date pour saisir ton lieu et ton heure de visée. L’exemple initial est réglé à 45° N et 5° E. Le fuseau est celui de Paris, même si tu changes de longitude.
2. Choisis une cible du catalogue ou saisis ses coordonnées J2000.
3. Après la mise en station, reproduis la position de départ indiquée ou centre une étoile repère. Pour Orion, essaie **Mintaka centrée**.
4. Clique sur **Animer le pointage**. La vue **Axe AD** montre le contrepoids comme l’aiguille des heures, vu depuis le côté oculaire du viseur polaire, tête droite. La vue **Axe Déc.** permet de vérifier le second mouvement.
5. Contrôle le champ dans ASIStudio. Pour certains décalages vers l’est, **Calculs et méthode sur le terrain** indique aussi le temps de dérive approximatif, suivi arrêté.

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

- [Astronomy Engine](https://github.com/cosinekitty/astronomy) 2.1.19, Don Cross, licence MIT.
- [Three.js](https://threejs.org/) r160, licence MIT.
- [Inter](https://rsms.me/inter/), SIL Open Font License.
- Vignettes du ciel issues du DSS2, STScI via CDS HiPS2FITS.
- [Notice de la Star Adventurer 2i](https://inter-static.skywatcher.com/downloads/staradventurer2i_upgradekit_installation.pdf).

Les mentions de licence des bibliothèques et de la police figurent dans le fichier HTML.
