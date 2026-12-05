# 2535 Textures HD - Site statique hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 2535_Textures_Classer_Hd_A »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/2535_Textures_Classer_Hd_A/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · code : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 1 · sous-dossiers (non versionnés) : 10 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Catalogue de **2474 médias** (2467 images + 7 pistes audio) répartis en **10 collections** et un dossier de musique. Site **navigable hors-ligne** depuis le système de fichiers local.

## Ouverture locale

Double-clic sur `index.html` à la racine du dossier. Aucun serveur n'est requis.
Compatible Chrome, Firefox, Edge (versions récentes, ≤ 2 ans).

## Arborescence

```
2535_Textures_Classer_Hd_A/
├── index.html                                  Accueil racine
├── README.md
├── image/
│   ├── index.html                              Hub des 10 collections
│   ├── 118_Textures_5_Cat/
│   │   ├── index.html                          Hub 5 sous-catégories
│   │   ├── textures_bois/index.html            (12 médias)
│   │   ├── texture_bleu/index.html             (12 médias)
│   │   ├── texture_divers/index.html           (24 médias)
│   │   ├── texture_marbre/
│   │   │   ├── index.html                      (58 médias - 2 pages)
│   │   │   └── page-2.html
│   │   └── texture_tissu/index.html            (12 médias)
│   ├── 194_Texture_Gif/                        4 pages
│   ├── 300_Backgrounds_150_150_A/              6 pages
│   ├── 300_Backgrounds_150_150_B/              7 pages
│   ├── 308_Thumbnails_Texture_Mixe/            7 pages
│   ├── 354_Thumb_150X150/                      8 pages
│   ├── 400_Textures_612X612_A/                 8 pages
│   ├── 400_Textures_612X612_B/                 8 pages
│   ├── 56_Textures_512_512/                    1 page
│   └── 72_Texture_HD_2025/                     2 pages
└── musique/
    └── index.html                              Lecteur audio 7 pistes
```

**Total** : 61 pages HTML, 2474 médias indexés, 10 collections (l'une avec 5 sous-catégories).
Pagination par 50 maximum.

## Fonctionnalités

### Trois menus centrés (chaque page)

1. **Menu principal** — 11 liens vers le site Pascal Delfosse (filedn.eu), ouvert dans onglet séparé.
2. **Menu social** — Pinterest, Flickr, Tumblr, X, YouTube.
3. **Barre d'outils** — 4 boutons :
   - **Musique** (rectangle multicolore animé) ouvre `musique/index.html` dans une fenêtre 480×380 séparée (persistance audio entre navigations).
   - **Police** — cycle de 10 polices (Special Elite, Courier, Georgia, Trebuchet, Verdana, Times, Helvetica, Tahoma, Garamond, Palatino). Persistance `localStorage["font-idx"]`.
   - **Accueil** — lien vers la racine du site.
   - **Mode clair / sombre** — bascule `data-theme`. Persistance `localStorage["theme"]`.

Centrage horizontal verrouillé par **triple mécanisme** : CSS inline + attribut `style=""` + JS `setProperty(..., 'important')` au DOMContentLoaded.

### Galeries

- Grille adaptative `grid-template-columns: repeat(auto-fill, minmax(180px, 1fr))`.
- Nom du fichier + taille (Ko/Mo) sous chaque média.
- **Lightbox** plein écran sur clic image : Échap ferme, flèches gauche/droite naviguent.
- Pagination explicite Précédent / numéros / Suivant. La page courante est non-cliquable.

### Musique

7 fichiers MP3 lus via `<audio controls preload="none">` (économie de bande passante).
Bouton **Musique** de chaque page ouvre une fenêtre nommée `lecteurMusique` (réutilisée).

### Charte visuelle - Atelier stop-motion

Palette inspirée du thème 029 : argile colorée (#C16E4F), gris studio, bois (#8B5E3C), bleu écran (#1F4E73), rouge marqueur (#7A180F).
Variation par page : forme des tuiles (cercle, hexagone, losange, trapèze, rectangle, carré, octogone, pilule), gradient d'en-tête, motif SVG d'arrière-plan (grain studio, carton peint, poussière, repères image par image, fibres de bois).

### Accessibilité

- `<html lang="fr">`, encodage UTF-8.
- **Contraste WCAG AA vérifié** sur 14 paires texte/fond — minimum 7.66:1 (seuil normal 4.5:1).
- Toutes les paires couleur/fond définies explicitement.
- Animations limitées à `prefers-reduced-motion: reduce`.
- Délégation d'événements : un seul listener `click` sur `document` — résilient aux ré-écritures DOM.

## Ressources externes (échec silencieux)

Le site fonctionne **intégralement hors-ligne**. Les ressources distantes ci-dessous enrichissent l'expérience si Internet est disponible, sinon échouent silencieusement (`onerror="this.remove()"`) :

| Ressource | Verdict pré-flight | Raison |
|---|---|---|
| `Site_Web/style.css` | keep | Cible `.social-menu` (bonus). Pas de collision. |
| `Site_Web/basedusite.css` | keep | Cible `.menu` (notre menu utilise `.main-menu`). Pas de collision. |
| `Site_Web/script.js` | keep | MutationObserver sur `.social-menu` uniquement. Ajoute icônes (bonus). Ne touche pas la toolbar. |
| `Site_Web/menu.js` | **drop** | Écrasait `header.innerHTML` → destruction de la toolbar. Menu principal reproduit inline. |

## Table de mapping menu principal — vérifiée le 2026-06-04

Audit complet sur `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index_links.js`. Chaque URL testée (200 OK).

| Label | URL | HTTP | Source |
|---|---|---|---|
| Accueil | `…/index.html` | 200 | racine |
| Menu Rapide | `…/index.html` | 200 | **fallback racine** (aucun équivalent réel dans le catalogue) |
| Aleatoire | `…/sitealeatoire/index.html` | 200 | match index_links.js |
| Mes Bannieres | `…/Les_Bannieres_De_Pascal/index.html` | 200 | match |
| Musique Pascal | `…/La_Musique_Libre/index.html` | 200 | match |
| Menu Sociaux | `…/menusociaux/index.html` | 200 | match |
| Mon Arts | `…/Les_Toiles_De_Pascal/index.html` | 200 | match |
| Video en ligne | `…/Video_En_Ligne/index.html` | 200 | match |
| Clips Video | `…/clipenligne/index.html` | 200 | match |
| Folie De Pascal | `…/Index_De_Folie_De_Pascal/index.html` | 200 | match |
| Illution Optique | `…/300_illusions_Optiques/index.html` | 200 | match |

Préfixe complet : `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/`.

## Tests §11 - résultats

15 / 15 contrôles exécutoires passés :

| # | Critère | Statut |
|---|---|---|
| 1 | 3 menus présents sur chaque page (grep) | OK 61/61 |
| 2 | Triple verrou centrage (CSS inline + style attr + JS lockCenter) — preuve par grep, **pas par screenshot navigateur** | OK code 61/61 |
| 3 | 4 boutons toolbar (data-action music/font/home/theme) | OK 61/61 |
| 4 | Toggle thème + persistance localStorage | OK code 61/61 |
| 5 | Cycle 10 polices + persistance localStorage | OK code 61/61 |
| 6 | Lightbox (ensureLB/showLB/Escape/ArrowLeft/ArrowRight) | OK code 61/61 |
| 7 | Musique `window.open(..., 'lecteurMusique', ...)` | OK 61/61 |
| 8 | Aucun lien interne 404 (résolution de chaque href/src local) | OK |
| 9 | Aucune page orpheline (graphe d'atteignabilité depuis racine) | OK 61/61 |
| 10 | Hors-ligne (CSS+JS inline + onerror sur ressources externes) | OK 61/61 |
| 11 | Externes silencieux (onerror sur chaque link/script distant) | OK 61/61 |
| 12 | Pagination cohérente (annoncé == réel par dossier) | OK |
| 13 | Idempotence build (hash sha256 identique entre 2 runs) | OK |
| 14 | Menu principal raccordé (11 URLs vérifiées HTTP 200 en pré-flight) | OK 11/11 |
| 15 | Cohérence `_menu_targets.json` ↔ HTML (ordre + URL) | OK |

**Limites honnêtes** (§0) :
- Test #2 vérifie la **présence** des trois mécanismes de centrage par grep, pas le **rendu visuel** dans Chrome / Firefox / Edge (pas d'accès headless ici). Le triple verrou rend le centrage très robuste, mais aucune capture d'écran n'a été produite.
- Tests #3 à #7 vérifient la **présence du code** (handlers, listeners, localStorage, window.open) et non l'exécution runtime dans un navigateur.
- Contraste vérifié programmatiquement : 14 paires texte/fond critiques calculées via formule WCAG, minimum 7.66:1 (texte large 3:1, texte normal 4.5:1).

## Récapitulatif

- Pages HTML produites : **61**
- Médias indexés : **2474** (2467 images + 7 audio)
- Collections : **10** (+ 1 collection de 5 sous-catégories)
- Pagination : par tranches de 50 maximum
- Polices disponibles : 10 (calligraphique par défaut)
- Thèmes : clair (défaut) + sombre
- Tests §11 passés : **15 / 15**
