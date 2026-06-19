# Carnet de terrain — Canon EOS 600D · William H.

Guide photographique interactif multi-pages pour le Canon EOS 600D.
Antisèche de terrain : réglages, focales et pose longue.

## Structure du projet

```
photographie-helper-Canon600D/
├── index.html                        ← Page d'accueil (modèle + utilisateur + navigation)
└── canon-600d/                       ← Pages spécifiques au Canon 600D
    ├── regle-des-500-nuit.html       ← Calculateur règle des 500 + réglages nuit
    ├── bague-de-zoom.html            ← Schéma SVG bague de zoom EF-S 18–55
    └── reglages-par-genre.html       ← Fiches réglages par genre photo
```

## Pages

### `index.html` — Accueil
Page d'entrée identifiant l'utilisateur (**William H.**) et le boîtier (**Canon EOS 600D**).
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

- Boîtier : Canon EOS 600D (APS-C, facteur crop ×1,6)
- EF-S 18–55 mm f/3,5–5,6
- EF-S 55–250 mm f/4–5,6
- EF 50 mm f/1,8

## Utilisation

Ouvrir [index.html](index.html) directement dans un navigateur — aucun serveur ni dépendance requise. Tout le JavaScript est inline dans chaque page.
