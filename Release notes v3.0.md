# Rapport d'audit et d'optimisation — BeersMap

Fichier audité : `index.html` (version 2.14) → livré : `index.html` (version 3.0).
Méthode : analyse statique (ESLint, scripts d'analyse, lecture du code), tests automatisés Playwright (Chromium) comparant **l'ancienne et la nouvelle version** sur les mêmes scénarios, mesures de performance sur 1 000 bières.

---

## 1. Résumé

| Domaine | Avant | Après |
|---|---|---|
| Structure HTML | Document HTML complet **imbriqué** dans le `<body>`, balises `</body></html>` en double, `<meta>`/`<link>`/`<style>` dans le body | 1 seul `doctype/html/head/body`, tout le `<head>` dans le `<head>` |
| Sécurité (import) | Fichier `.beersmap` non validé → **27 exécutions de script prouvées** (XSS) | **0 exécution**, données reconstruites champ par champ |
| Plantage sur réglages corrompus | Oui (`hmIgnored` non tableau) | Réglages validés (types, valeurs) à l'import et au démarrage |
| Restauration | `dbClear()` puis écritures une à une (une erreur au milieu = collection partielle) | **Une seule transaction** : en cas d'échec l'ancienne collection reste intacte |
| Détection de doublons (1 000 bières) | ~1,4 à 2,4 s | ~0,9 s (scan lui-même ×5 à ×6 plus rapide) |
| Affichage de la liste (1 000 bières) | ~300 à 630 ms | ~120 à 140 ms |
| Rendu visuel | — | Identique (voir §6) |

---

## 2. Anomalies HTML / CSS corrigées

1. **Document imbriqué** : un second `<!doctype html><html><head>…<body>` (reste de l'enveloppe de l'artefact) se trouvait dans le `<body>`. Le navigateur l'ignorait en partie mais gardait son `<style>` actif. Supprimé.
   - Les règles de cette enveloppe qui avaient un **effet réel** (marges de zone sûre iOS `env(safe-area-inset-*)` sur `:root`, `scroll-padding-top`, `color-scheme:light`) ont été **conservées** dans un bloc `<style>` unique du `<head>`. Les règles redondantes (police/couleur de `body`, écrasées par le CSS de l'app ; `img{max-width}` en double ; variante `[hidden]` identique) ont été retirées.
2. `</body></html>` écrits deux fois → une seule fois.
3. `<meta name="claude:viewport-fit-sides">` (inutile, propre à l'environnement de l'artefact) retiré.
4. `<link rel="preconnect">` + feuille Google Fonts + `<style>` déplacés dans le `<head>`. Ajout de `preconnect` vers `fonts.gstatic.com` (là où sont réellement servies les polices) : démarrage plus rapide quand le réseau est présent.
5. Vérification d'équilibrage des balises du markup statique : aucune balise orpheline.
6. CSS : règle `.maptools` (3 déclarations) jamais utilisée → supprimée (vérifié : classe absente du HTML et du JS).

## 3. Sécurité

### 3.1 Faille trouvée et prouvée (XSS via fichier importé)
Un fichier `.beersmap` (sauvegarde ou **fiche partagée reçue**) était injecté tel quel dans la base, puis affiché par endroits sans échappement. Test réalisé : fichier contenant des charges (`"><img src=x onerror=…>`, `<svg onload=…>`, etc.) dans tous les champs, puis parcours de toutes les vues (liste, cartes, compact, détail, éditeur, comparaison, doublons, harmonisation, stats, carte, calendrier, réglages, partage, exports).
- **Avant : 27 exécutions de code, 4 nœuds injectés.**
- **Après : 0.**

Points d'injection identifiés (tous corrigés) :
- `data-ebc="${b.ebc}"` (vignettes) ;
- lien GPS OpenStreetMap (`osmUrl`) construit avec lat/lng brutes ;
- champs `value="…"` de l'éditeur (note, EBC) ;
- `data-fy` du filtre par année ;
- comparaison de deux bières : IBU, EBC, devise non échappés.

### 3.2 Validation des données (défense en profondeur)
- `sanitizeBeer()` : liste blanche de champs, types vérifiés, longueurs limitées (nom 200, notes 10 000…), plages numériques (alcool 0–100, note 0–5, lat/lng…), date `AAAA-MM-JJ`, identifiant `[A-Za-z0-9_.:-]`, **photos limitées à `data:image/(png|jpeg|webp|gif);base64`** et 4 maximum. Appliquée à **l'import** (sauvegarde et fiche partagée) **et au chargement de la base** (protège aussi des données déjà stockées).
- `cleanSettings()` : seuls les réglages connus sont acceptés, avec type/valeur vérifiés. Appliquée à l'import et au démarrage.
- Import : limite de 20 000 fiches par fichier, `part`/`parts` forcés en entiers.
- Une photo abîmée n'annule plus toute la restauration (conversion tolérante `safeBlobs`).
- `'★'.repeat(note)` : note bornée (une note négative ou énorme levait une erreur / saturait la mémoire).
- **Export CSV** : les cellules texte commençant par `=`, `+`, `-`, `@` sont préfixées d'une apostrophe (injection de formules Excel, par exemple via une fiche reçue). Les nombres ne sont pas touchés.
- **CSP minimale** `object-src 'none'; base-uri 'none'` (sans impact fonctionnel : l'app n'utilise ni `<object>` ni `<base>`).

### 3.3 Fiabilité de la restauration
`dbReplaceAll()` : vidage + écriture en **une transaction IndexedDB** (atomique). Avant, un échec (espace plein…) après `dbClear()` laissait une collection tronquée.

### 3.4 Points vérifiés sans modification
- Les valeurs de texte étaient échappées (`esc()`) dans la grande majorité des 620 interpolations de gabarits ; `toast()` et `ask()` échappent leurs contenus.
- Liens externes : `rel="noopener"` présent.
- Pas de `eval`, pas de `document.write`, pas de dépendance JS externe.

## 4. Performances

Mesures sur 1 000 bières (dont la moitié avec photo), Chromium sans cache, 3 passages :

| Opération | Avant | Après |
|---|---|---|
| Affichage de la liste (mode liste) | 298 / 318 / 349 ms | 137 / 122 / 131 ms |
| Recherche de doublons, 800 fiches (jeu aléatoire) | 357 ms | 65 ms |
| Recherche de doublons, 500 fiches | 174 ms | 33 ms |
| Ouverture « Chercher les doublons », 1 000 fiches très proches | 1,43 / 1,44 / 1,56 s | 0,91 / 0,91 / 0,94 s |
| Mémoire JS | ≈ 13 Mo | ≈ 13 Mo |
| Poids du fichier | 251 574 octets | 255 953 octets (+4,4 Ko : validation) |

Optimisations :
- **Doublons** : chaînes pré-calculées par fiche, distance de Levenshtein **bornée** (arrêt dès que le seuil est dépassé). Équivalence prouvée : mêmes groupes de doublons sur 5 jeux aléatoires (60 à 800 fiches) + 40 appels `dupFind`, et 120 000 comparaisons de seuil (`simil ≥ 0,8 / 0,85`) sans aucun écart.
- **Liste** : `content-visibility:auto` sur `.row` (hauteur fixe 94 px) : les lignes hors écran ne sont pas mises en page.
- **Dates** : un `Intl.DateTimeFormat` réutilisé au lieu d'un `toLocaleDateString` par ligne (rendu identique, y compris « Invalid Date » sur date invalide).
- `preconnect` vers `fonts.gstatic.com`.

Non optimisé volontairement : les modes « cartes » et « compact » (gain faible mesuré), la recherche (≈ 25 ms/frappe à 1 000 fiches, suffisant), la virtualisation complète de la liste (changerait le comportement du défilement).

## 5. Code mort supprimé (chaque élément vérifié)

| Élément | Vérification |
|---|---|
| `const CONT` (noms de continents) | 1 seule occurrence dans tout le fichier |
| variable `ys` dans `statBarHTML` | calculée mais jamais lue |
| `dots` + `r0` dans `statMapSVG` | points retirés de la carte des stats, variables restées sans usage |
| `why` dans `renderMap` | doublon du texte déjà écrit en ligne plus bas |
| `sec_run` (réglages) | affectée, jamais lue |
| CSS `.maptools` | classe inexistante dans HTML/JS |

Vérifié **et conservé** : classes `l2`/`l3` (générées dynamiquement `dupchip l${…}`), fonctions `lev`/`simil`/`subTok` (encore utilisées par l'harmonisation et l'éditeur), constantes `FACTS`/`fact` (utilisées). Aucune fonction globale inutilisée détectée. Aucune fonction ni constante dupliquée (les doublons de noms signalés sont des variables locales).

## 6. Tests réalisés

**Lint** : ESLint (no-undef, no-unused-vars, no-dupe-keys, no-redeclare, no-unreachable…) : 0 erreur réelle après correction (les 4 « erreurs » restantes sont des globaux du navigateur absents de ma configuration : `IDBRequest`, `cancelAnimationFrame`, `URLSearchParams`).

**Non-régression visuelle** : 22 vues × (mobile iPhone 13 / PC 1280 px) × (thème clair / sombre) = **88 captures** comparées pixel à pixel, ancienne vs nouvelle version, horloge et aléatoire figés :
- Après le nettoyage HTML seul : **88/88 identiques**.
- Version finale : **80/88 identiques**, 8 captures de la liste PC présentent 40 à 420 pixels (≤ 0,04 %) avec un écart de **1 niveau sur 255** dans les vignettes. J'ai vérifié que cet écart vient uniquement de `content-visibility` (sans cette règle, 20/20 identiques). Invisible à l'œil.
- Vues couvertes : liste, cartes, compact, filtres, recherche, À goûter, détail, détail À goûter, nouvelle fiche, édition, comparaison, doublons, harmonisation, stats (3 variantes), carte (3 modes), succès, réglages (fermés/ouverts).

**Fonctionnel (ancienne vs nouvelle version, résultats identiques sur 26 contrôles)** : démarrage + fiches d'exemple, ajout via l'éditeur (champs + photo), modification, recherche, filtre pays, tri, liste « À goûter » + « Je l'ai goûtée », suppression + annulation, stats, carte, succès, comparaison, export JSON (nom de fichier), export CSV, partage de fiche (fichier), persistance après rechargement, restauration complète **avec données identiques**, import d'une fiche partagée (ajout), refus d'un fichier invalide, thème sombre persistant, harmonisation, doublons, période des stats, calendrier. 0 erreur JS.

**Sécurité** : fuzz d'import (10 fiches, 7 familles de charges, tous champs + réglages) puis parcours de toutes les vues : 0 exécution. Second test en injectant les données piégées **directement en mémoire** (sans passer par la validation) pour vérifier l'échappement au rendu : 0 exécution.

**Bug que mes propres tests ont attrapé et corrigé avant livraison** : `data.beers.map(sanitizeBeer)` passait l'index en 2ᵉ argument (mode « fiche déjà en base »), ce qui supprimait les photos de toutes les fiches sauf la première à l'import. Corrigé (`b=>sanitizeBeer(b)`), et le test « restauration = données identiques » le garde désormais.