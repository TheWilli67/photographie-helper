# Carnet de terrain — Canon EOS R7 & 600D · William H.

Guide photographique interactif multi-pages, un dossier par boîtier.
Antisèche de terrain : réglages par genre, focales, nuit et étoiles.

## Structure du projet

```
photographie-helper/
├── index.html                        ← Sélecteur d'appareil (R7 / 600D)
├── canon-r7/                         ← Pages spécifiques au Canon R7 (boîtier actuel)
│   ├── index.html                    ← Accueil R7 : matériel, chiffres clés, navigation
│   ├── reglages-par-genre.html       ← Antisèche par genre + calculateur étoiles (NPF)
│   └── CanonR7.md                    ← Fiche technique, objectifs, réglages, style photo
└── canon-600d/                       ← Pages spécifiques au Canon 600D
    ├── index.html                    ← Accueil 600D
    ├── regle-des-500-nuit.html       ← Calculateur règle des 500 + réglages nuit
    ├── bague-de-zoom.html            ← Schéma SVG bague de zoom EF-S 18–55
    └── reglages-par-genre.html       ← Fiches réglages par genre photo
```

## Pages Canon R7

### `canon-r7/index.html` — Accueil R7
Badges du matériel (R7, EF-S 18–55, EF 50, EF-S 55–250, bague EF-EOS R), chiffres clés du boîtier et cartes vers les sections.

### `canon-r7/reglages-par-genre.html` — Antisèche par genre
Sommaire cliquable puis une fiche par genre :

| Genre | Objectif | Mode | Ouverture | ISO | Vitesse |
|-------|----------|------|-----------|-----|---------|
| Portrait | EF 50 · ou 55–250 à ~135 mm | Av | f/2–2,8 (f/5,6) | auto 100–800 | ≥ 1/200 |
| Paysage | 18–55 à 18 mm | Av | f/7,1–f/8 | 100 | auto / trépied |
| Nuit (ville, marchés) | EF 50 | Av / M + ISO auto | f/1,8–2,8 | auto max 6400 | ≥ 1/100 |
| Étoiles | 18–55 à 18 mm | M | f/3,5 | 3200–6400 | ~12 s (calculateur) |
| Animalier | 55–250 à 250 mm | M + ISO auto | f/5,6–7,1 | auto max 6400 | 1/500–1/1000 |
| Oiseaux (posé / vol / branches) | 55–250 à 250 mm | M + ISO auto | f/5,6–7,1 | auto | 1/1000 · 1/2000+ |
| Immobilier | 18–55 à 18 mm (idéal 10–18) | Av / M | f/8 | 100 | AEB 3 vues ±2 IL |

Le **calculateur étoiles** utilise la règle NPF simplifiée `(35 × N + 30 × p) / f` avec un pixel de 3,2 µm, plus adaptée aux 32,5 Mpx du R7 que la règle des 500 (affichée en comparaison).
Une dernière section rappelle les réglages de base du boîtier (RAW + JPEG, ISO auto, obturateur, C1–C3).

### `canon-r7/CanonR7.md` — Fiche R7
Fiche technique à jour (firmware 1.8.0), objectifs et équivalences ×1,6, réglages choisis, style photo et points à travailler.

---

## Pages Canon 600D

### `index.html` — Sélecteur
Page d'entrée : choix du boîtier (Canon EOS R7 ou Canon EOS 600D).

### `canon-600d/index.html` — Accueil 600D
Page identifiant l'utilisateur (**William H.**) et le boîtier (**Canon EOS 600D**).
Affiche les badges du matériel disponible (EF-S 18–55, EF-S 55–250, EF 50 mm) et propose la navigation vers les 3 sections via des cartes cliquables.

---

### `canon-600d/regle-des-500-nuit.html` — Règle des 500 & Nuit

**Section 01 — Calculateur règle des 500 (interactif)**
Calcule le temps de pose maximal sans filé d'étoiles.
Formule : `500 / (focale_mm × 1.6)` — le ×1,6 corrige le facteur de crop APS-C du 600D.
Slider de focale (18–250 mm) + boutons de raccourci par objectif.

**Section 02 — Fiche réglages Nuit & ciel étoilé**

| Paramètre | Valeur |
|-----------|--------|
| Mode | M · ou BULB > 30 s |
| Ouverture | f/4 (max à 18 mm) |
| ISO | 1600 – 3200 |
| Vitesse | ~15 s (voir calculateur) |
| Mise au point | MF · écran zoomé sur étoile |

---

### `canon-600d/bague-de-zoom.html` — Bague de zoom

Schéma SVG annoté du fût de l'EF-S 18–55 mm : graduations de focale (18 · 24 · 35 · 50 · 55 mm), trait repère amber, et exemple de réglage à 35 mm.
Guide pas à pas en 3 étapes. Note complémentaire sur le 55–250 mm.

---

### `canon-600d/reglages-par-genre.html` — Réglages par genre

4 fiches de réglages rapides :

| Genre | Objectif | Mode | Ouverture | ISO | Vitesse |
|-------|----------|------|-----------|-----|---------|
| Paysage | 18–55 @ 18 mm | Av | f/8–f/11 | 100 | auto/lente |
| Portrait | 55–250 @ 100 mm · EF 50 | Av | f/5,6 (f/1,8) | 100–400 | ≥ 1/125 |
| Groupe | 18–55 @ 24–35 mm | Av | f/5,6–f/8 | 100–1600 | ≥ 1/125 |
| Animalier | 55–250 @ 250 mm | Tv / M+auto | f/5,6 | auto max 3200 | 1/500–1/1000 |

> La fiche **Nuit & ciel étoilé** est sur `regle-des-500-nuit.html` (avec le calculateur).

## Matériel couvert

- Boîtiers : Canon EOS R7 (APS-C 32,5 Mpx, ×1,6) et Canon EOS 600D (APS-C, ×1,6)
- Bague EF-EOS R (objectifs EF / EF-S sur le R7)
- EF-S 18–55 mm f/3,5–5,6
- EF-S 55–250 mm f/4–5,6
- EF 50 mm f/1,8

## Utilisation

Ouvrir [index.html](index.html) directement dans un navigateur — aucun serveur ni dépendance requise. Tout le JavaScript est inline dans chaque page.
