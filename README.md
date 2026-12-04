# Simulations interactives

Simulations pédagogiques d'optique et de physique des lasers, qui tournent directement dans le navigateur (HTML + JavaScript, sans installation ni serveur).

**Site :** https://VOTRE-IDENTIFIANT.github.io/simulations/

## Simulations

| Simulation | Dossier | Contenu |
|---|---|---|
| Battement de deux peignes (dual-comb) | `peignes/dual-comb/` | Spectre optique, interférogramme, spectre RF, repliement, absorption ; notes de cours dans `theorie.html` |

Liens directs vers les préréglages : ajouter `#typique`, `#absorption`, `#repliement` ou `#basse` à l'URL de la simulation.

## Arborescence

```
simulations/
├── index.html                 page d'accueil (liste des simulations)
├── README.md
├── LICENSE
└── peignes/                   un dossier par thème
    └── dual-comb/
        ├── index.html         une simulation = un dossier
        └── theorie.html       formalisme et équations
```

## Ajouter une simulation

1. Créer un dossier `<thème>/<nom>/` (par ex. `optique-non-lineaire/spm/`) contenant un `index.html` autonome.
2. Ajouter une carte dans `index.html` (racine) et une ligne dans le tableau ci-dessus.

## Auteur

Pierre-Henry Hanzard — Université de Rouen Normandie, laboratoire CORIA.

## Licence

MIT, voir `LICENSE`.
