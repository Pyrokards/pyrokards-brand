# Pyrokards — Brand Kit

> Direction artistique de **pyrokards.fr**, extraite automatiquement le 2026-05-23.
> Source de verite pour Claude Design / Canva / tout outil qui doit produire un visuel cohérent (vidéos YouTube, miniatures, posts réseaux, fiches produit, landing).

---

## 1. Identité

- **Nom** : Pyrokards
- **Tagline interne** : analyses JCC Pokémon FR + protections acryliques premium
- **Mascotte** : flamme stylisée avec regard malicieux (le "Pyro")
- **Tonalité** : authentique, communauté collector, anti-corporate, premium mais pas snob
- **Tutoiement** systématique (jamais "vous")
- **Vocabulaire** : "ta collec", "tes cartes", "scellés", "chase", "plus-value", "drop"

## 2. Palette (extraite du CSS live)

### Couleurs primaires

| Token | Hex | RGB | Usage |
|---|---|---|---|
| `--pyro-flame` | `#ED6B47` | 237, 107, 71 | Couleur principale, logo, accents, CTA |
| `--pyro-flame-vivid` | `#FF6B00` | 255, 107, 0 | Hover boutons, états actifs, fire |
| `--pyro-red-accent` | `#E84830` | 232, 72, 48 | Accent rouge (texte highlight, badges urgents) |

### Couleurs neutres / fond

| Token | Hex | Usage |
|---|---|---|
| `--pyro-night` | `#0F202D` | Fond sombre principal (bleu-noir) |
| `--pyro-night-deep` | `#0A1825` | Fond très profond (sections premium) |
| `--pyro-black-off` | `#1A1A1A` | Noir off (cartes, blocs) |
| `--pyro-black` | `#000000` | Noir pur (rares emphases) |
| `--pyro-white` | `#FFFFFF` | Blanc pur |
| `--pyro-cream` | `#FFF9E6` | Crème (halo logo, highlights chaleureux) |
| `--pyro-gray-300` | `#EAEAEA` | Gris clair (bordures, separateurs) |
| `--pyro-gray-600` | `#3A3A3A` | Gris foncé (texte secondaire) |

### Sémantique

| Token | Hex | Usage |
|---|---|---|
| `--pyro-success` | `#19C37D` | Validation, stock dispo, OK |

### Combinaisons signature

- **Hero sombre** : fond `--pyro-night` + texte `--pyro-white` + CTA `--pyro-flame`
- **Carte produit** : fond `--pyro-black-off` + accent `--pyro-flame` + texte `--pyro-white`
- **Logo + halo** : `--pyro-flame` sur `--pyro-cream`
- **Bouton primaire** : bg `--pyro-flame` → hover `--pyro-flame-vivid`

## 3. Typographie

| Rôle | Famille | Google Fonts URL | Style |
|---|---|---|---|
| Titres / wordmark | **Alatsi** | `https://fonts.google.com/specimen/Alatsi` | Géométrique, large, lisible, semi-rond |
| Corps de texte | **Open Sans** | `https://fonts.google.com/specimen/Open+Sans` | Sans-serif classique, polyvalent |

Fallback CSS : `'Alatsi', sans-serif` / `'Open Sans', sans-serif`

**Pour les miniatures YouTube et visuels punchy** : la mémoire workspace mentionne **Bebas Neue Bold** comme font des miniatures (réf. agent `pyrokards-thumbnail-forge`). Garder cette distinction :
- Site / fiche produit / mail → **Alatsi + Open Sans**
- Miniatures YouTube / posts impact → **Bebas Neue Bold**

## 4. Logo

- Fichier principal : `assets/logo.webp` (transparent fond clair, version cremé `#FFF9E6` autour du tracé)
- Petit format : `assets/logo-150x46.webp`
- Favicon / icône app : `assets/favicon.png`
- **Règle** : toujours laisser le halo crème quand le logo est posé sur fond sombre. Sur fond clair, la version sans halo peut être préférée (à recréer si besoin).

## 5. Vibe & style global

- **Sombre dominant** (fond bleu-nuit `#0F202D`) avec flame orange en accent ponctuel
- **Spacing aéré**, photos produit en haute résolution
- **Minimal, premium, communauté**
- Pas de gradients arc-en-ciel WP par défaut, pas de Comic Sans, pas d'emojis génériques

## 6. Ton éditorial — exemples

À reproduire :
- "On en avait marre des protections cheaps qui jaunissent."
- "Designé pour durer, pas pour faire joli 5 minutes."
- "Ta collec mérite mieux."

À éviter :
- Le vouvoiement formel
- Le jargon corporate ("solution premium d'optimisation de protection collection")
- Les superlatifs creux ("incroyable", "extraordinaire")

## 7. Stack technique (rappel)

- **Site** : WordPress + WooCommerce + thème **Astra**
- **URL** : https://pyrokards.fr
- **Proprio opérationnel** : Mathieu
- **Vendeurs annexes** : Etsy, Whatnot

## 8. Pour Claude Design (claude.ai)

Quand tu colles ce kit dans un projet Claude Design / Claude Artifacts :
1. Copier le contenu de `brand.md` dans le "Project knowledge" / instructions custom
2. Uploader les 3 fichiers d'`assets/` comme références visuelles
3. Préciser à Claude la cible (miniature YouTube vs fiche produit vs post Insta) car les fonts changent

Une version publique du kit (URL stable) peut être créée plus tard en mettant ce dossier dans un repo GitHub public ou en hébergeant sur Cloudflare Pages.
