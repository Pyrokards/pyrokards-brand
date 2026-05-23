# Pyrokards Brand Kit

> Direction artistique officielle de **Pyrokards** — chaîne YouTube d'analyses JCC Pokémon FR + boutique acryliques premium [pyrokards.fr](https://pyrokards.fr).

Repo public utilisé comme **source de vérité brand** pour Claude Design, Canva, et tout outil qui doit produire un visuel cohérent (miniatures YouTube, fiches produit, posts réseaux, landing).

---

## Contenu

| Fichier | Quoi |
|---|---|
| [`brand.md`](brand.md) | Charte complète : palette, typo, voix, vibe, exemples |
| [`tokens.json`](tokens.json) | Design tokens lisibles par machine (couleurs, fonts, sémantique) |
| [`assets/logo.webp`](assets/logo.webp) | Logo principal (flamme + wordmark, halo crème) |
| [`assets/logo-150x46.webp`](assets/logo-150x46.webp) | Version réduite |
| [`assets/favicon.png`](assets/favicon.png) | Icône / favicon |

---

## Utilisation avec Claude Design

1. Ouvre [claude.ai](https://claude.ai) → ton projet Pyrokards
2. Dans **Project knowledge** : colle le contenu de `brand.md`
3. Upload `assets/logo.webp` et `assets/favicon.png` comme références visuelles
4. Précise toujours la cible (miniature YouTube → Bebas Neue ; site / fiche produit → Alatsi + Open Sans)

Raw URL stable pour tout outil qui consomme un kit via HTTP :
```
https://raw.githubusercontent.com/Pyrokards/pyrokards-brand/main/tokens.json
https://raw.githubusercontent.com/Pyrokards/pyrokards-brand/main/brand.md
```

---

## Identité en 3 lignes

- **Couleur signature** : `#ED6B47` (orange flamme) sur fond `#0F202D` (bleu-nuit)
- **Typo site** : Alatsi (titres) + Open Sans (corps) — **Typo miniatures YouTube** : Bebas Neue Bold
- **Ton** : tutoiement, communauté collector, premium mais pas snob, anti-corporate

---

## Mise à jour

Ce kit est régénéré automatiquement depuis [pyrokards.fr](https://pyrokards.fr) par l'outillage Jarvis interne. Toute modif sur le site doit être reflétée ici (et inversement).
