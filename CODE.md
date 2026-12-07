# Repères dans le code

Le code publié (HTML, CSS, JS, SVG) n'a pas de commentaires : tout ce qui est
servi se lit dans le code source (règle du 5 décembre 2026, voir
`~/Developer/CLAUDE.md`). Les explications qui étaient en commentaires sont
ici, par fichier ; chacune est rattachée à la ligne de code qu'elle précédait
(entre accents graves). Les fichiers communs sont expliqués dans
`outils/communs/CODE.md`.

## `app.js`

- `'?':  { label: 'Type à déterminer',                                   ` : Piste à venir dont l'aménagement n'est pas encore décidé ("type": null dans a-venir.json)
- `const headerEl = document.querySelector('.gf-header');` : Fond de carte : OpenFreeMap (données OpenStreetMap), posé par le composant vendor/carte/ avec son crédit
- `function popupOptions() {` : Le bandeau flotte au-dessus de la carte (et peut faire 2 lignes en mobile) : on en tient compte pour l'auto-pan
- `function fitPadding() {` : Padding de fitBounds : bandeau en haut, panneau latéral à gauche s'il est ouvert (desktop)
- `function estCoord(c) {` : pistes.json, a-venir.json : [{ nom, type, coords: [[lat, lng], ...], … }]
- `function estCoord(c) {` : intersections.json : [{ nom, type, coord: [lat, lng] }]
- `function estCoord(c) {` : Format complet et champs des pistes à venir : DONNEES.md.
- `adoption: p.adoption || null,` : date d'adoption en conseil (AAAA-MM-JJ)
- `prevu: p.prevu || null,` : construction prévue (pistes à venir) : 2027 ou un texte comme « été 2029 »
- `annee: p.annee || null,` : construction (pistes réalisées) : 2026 ou un texte comme « août 2026 »
- `source: p.source || null,` : résolution, lien ou document
- `remplace: Array.isArray(p.remplace) ? p.remplace : [],` : noms de pistes actuelles remplacées
- `const glowLine = L.polyline(piste.coords, piste.aVenir ? {` : Piste à venir : halo violet pointillé autour du tracé, en plus du style de son type
- `const item = document.createElement('label');` : Chaque type est une case à cocher : décochée, ses pistes sont masquées (dans toutes les vues)
- `const avenirItem = document.createElement('div');` : Piste à venir (vue « À venir »)
- `function lireFichierJSON(input, traiter) {` : File loading (secours : fichiers JSON choisis sur le disque)
- `const sidebarToggle = document.getElementById('gfSidebarToggle');` : Sidebar toggle (ouverte par défaut sur desktop, fermée sur mobile)
- `const syncHeaderH = () => document.documentElement.style.setProperty('` : Le bouton flottant se place sous le bandeau, dont la hauteur varie en mobile (nav sur 2 lignes)
- `const typesMasques = new Set();` : Filtre par type (cases de la légende)
- `const AVENIR_COLOR = '#a855f7';` : Vues : « Actuel », « À venir » (actuelles + adoptées en conseil) et
- `const AVENIR_COLOR = '#a855f7';` : « Mandat 2025-2029 » (seulement les pistes construites ou prévues pendant le mandat)
- `const MANDAT = { label: 'Mandat 2025-2029', premiereAnnee: 2026, derni` : Le mandat commence avec l'élection du 2 novembre 2025, après la saison des travaux : on compte
- `const MANDAT = { label: 'Mandat 2025-2029', premiereAnnee: 2026, derni` : les pistes construites (annee) ou prévues (prevu) de 2026 à 2029. Une piste de 2025 relève du mandat précédent.
- `const anneeDe = (v) => { const m = /\b(\d{4})\b/.exec(String(v ?? ''))` : annee / prevu : un nombre (2027) ou un texte qui contient l'année (« été 2029 », « août 2026 »)
- `const remplacees = new Set(donnees.aVenir.flatMap((p) => p.remplace));` : Une piste à venir peut remplacer une piste actuelle (champ « remplace ») : on masque l'ancienne
- `liste = liste.filter((p) => !typesMasques.has(p.type));` : Types décochés dans la légende (un type inconnu reste toujours visible)
- `if (vue === 'mandat') map.removeLayer(intersectionLayerGroup); else in` : Vue « Mandat » : seulement les nouvelles pistes (pas les intersections dangereuses)

## `confidentialite.html`

- `@media (prefers-color-scheme: dark) {` : Mode sombre : valeurs du dashboard verre (MAP-DESIGN-SYSTEM.md)

## `index.html`

- `<script src="vendor/carte/maplibre-gl.js?v=1.1.3"></script>` : Carte : composant commun (API de Leaflet dessinée par MapLibre, fond OpenFreeMap ; flèches comprises)

## `style.css`

- `--sidebar-w: 300px;` : plus large que le standard (260px) : légende et noms de rues longs
- `color-scheme: light;` : Mode sombre (MAP-DESIGN-SYSTEM.md, section « Mode sombre »)
- `@media (prefers-color-scheme: dark) {` : Valeurs du « dashboard verre » (requetes-311/docs/glass.css).
- `--line-halo: drop-shadow(0 0 1.5px rgba(255, 255, 255, 0.4));` : Halo clair : les tracés foncés de la légende (6b, 8…) restent visibles sur fond sombre
- `.gf-sidebar-toggle {` : Burger : en haut à droite du panneau quand il est ouvert ; bouton flottant sous le bandeau quand il est fermé
