# Pistes cyclables — Le Plateau

Carte interactive des pistes cyclables du Plateau-Mont-Royal (Montréal), par
type d'aménagement, avec les intersections dangereuses. Pour les cyclistes et
pour qui veut voir où le réseau est protégé ou non.

**En ligne :** [pistes.gabfortin.com](https://pistes.gabfortin.com)

## Contenu

| Élément | Ce qu'il fait |
|---|---|
| **Carte** | Fond OpenFreeMap (données OpenStreetMap) centré sur le Plateau ; épaisseur des tracés et taille des cercles ajustées au zoom ; flèches sur les types à sens unique (1a, 3a, 4a, 4b, 7) |
| **Légende et filtre par type** | Construite à partir des définitions de types ; une case par type de piste (et « Tout masquer / Tout afficher ») masque ses pistes dans les trois vues, listes et compteurs compris |
| **Panneau latéral** | Liste cliquable des pistes et des intersections : un clic recentre la carte et ouvre le popup ; repliable (burger) sur mobile |
| **Intersections dangereuses** | Marqueurs circulaires avec popup descriptif et liste dédiée |
| **Vues « Actuel » / « À venir » / « Mandat 2025-2029 »** | Boutons dans la barre du haut ; « À venir » ajoute les pistes adoptées en conseil mais pas encore construites (`a-venir.json`, halo violet, liste à part) ; « Mandat » montre seulement les pistes construites ou prévues de 2026 à 2029 (champs `annee` et `prevu`). Liens directs : `?vue=a-venir`, `?vue=mandat` |
| **Chargement manuel** | Boutons pour charger `pistes.json`, `a-venir.json` et `intersections.json` depuis le disque si le chargement automatique échoue |

Mode sombre selon l'appareil : les couleurs des types ne changent pas (elles
font la légende), un halo clair (`--line-halo`) garde visibles les tracés
foncés (6b, 8).

## Données

### Sources

| Source | Producteur | Utilisée pour |
|---|---|---|
| `pistes.json`, `intersections.json` | Relevé de Gabriel Fortin, écrit à la main | Tracés des pistes et intersections dangereuses |
| `a-venir.json` | Fourni par Gabriel Fortin (pistes adoptées en conseil) | Vue « À venir » |
| [OpenFreeMap](https://openfreemap.org) ([OpenStreetMap](https://www.openstreetmap.org)) | OpenMapTiles ; contributeurs d'OpenStreetMap, ODbL | Fond de carte |

### Mise à jour

**À la main** : modifier `pistes.json`, `a-venir.json` ou `intersections.json`,
puis pousser sur `main`. La carte lit ces fichiers sur le site à chaque visite,
sans cache ; ils apparaissent dès que GitHub Pages a republié (environ une
minute). Format des fichiers, champs des pistes à venir et définition des
types : [DONNEES.md](DONNEES.md).

### Mises en garde

- Le classement des aménagements en types est celui de ce projet, pas une
  classification officielle.
- Initiative indépendante : ni produite ni approuvée par l'arrondissement ni
  par la Ville de Montréal.

## Utilisation locale

```bash
python3 -m http.server 8000   # http://localhost:8000
```

En local, la carte lit les fichiers JSON du dossier : une modification se voit
en rechargeant la page.

## Architecture

| Fichier | Rôle |
|---|---|
| `index.html` | Page de la carte |
| `confidentialite.html` | Politique de confidentialité (avec mode sombre) |
| `app.js` | Carte Leaflet, lecture des fichiers JSON, vues « Actuel » / « À venir », légende, panneau, définitions des types |
| `style.css` | Jetons du `:root`, redéfinis pour le mode sombre |
| `pistes.json`, `a-venir.json`, `intersections.json` | Données (voir [DONNEES.md](DONNEES.md)) |
| `types-pistes.md` | Liste de référence des types de pistes |
| `favicon.svg`, `apple-touch-icon.png` | Icônes |
| `fonts/` | Polices Inter et Poppins hébergées avec le site, et `polices.css` qui les déclare (copies de `outils/communs/polices/`, pas de Google Fonts) |
| `img/Gabriel Fortin.jpg` | Photo de la signature (JPEG, 80 Ko) |
| `img/apercu.jpg` | Aperçu de partage (1200 × 630) |

Carte au [système de design des cartes](../MAP-DESIGN-SYSTEM.md), section
« Mode sombre » comprise. `package.json` ne sert qu'à `npx serve .`, une autre
façon de lancer un serveur local : aucune dépendance npm.

## Publication

GitHub Pages, branche `main`, domaine dans `CNAME`. Numéro de version x.y.z
(`version.txt`, `.version.json`) mis à jour par le hook `pre-commit` à chaque
commit, avec les `?v=` des CSS et JS de `index.html` et `confidentialite.html`
(pas encore affiché dans le bas de page).

## Confidentialité

Aucun cookie ni compte.

| Quand | Ce qui est envoyé | À qui |
|---|---|---|
| Chaque visite | Page, site d'origine, appareil, pays | GoatCounter (mesure d'audience anonyme) |
| Chaque visite | Fond de carte de la zone affichée | OpenFreeMap |

Les fichiers chargés avec les boutons « Charger » restent dans le navigateur.
Détails : [confidentialite.html](confidentialite.html), à mettre à jour (avec
sa date) si un service externe est ajouté.

## Crédits

- Composant de carte commun (`vendor/carte/`, modèle `~/Developer/outils/communs/carte/`) :
  API de Leaflet (flèches de `L.polylineDecorator` comprises) dessinée par
  [MapLibre GL JS](https://maplibre.org) (BSD-3-Clause) ; fond [OpenFreeMap](https://openfreemap.org),
  © [OpenMapTiles](https://www.openmaptiles.org), données © [OpenStreetMap](https://www.openstreetmap.org/copyright)

Repères dans le code : [`CODE.md`](CODE.md) (le code publié n'a pas de commentaires ; les fichiers communs sont expliqués dans `outils/communs/CODE.md`).

## Auteur

Développé par [Gabriel Fortin](https://gabfortin.com).

## Documentation détaillée

| Fichier | Contenu |
|---|---|
| [DONNEES.md](DONNEES.md) | Format de `pistes.json`, `a-venir.json` et `intersections.json`, types de pistes et d'intersections |
| [types-pistes.md](types-pistes.md) | Liste de référence des types de pistes |
