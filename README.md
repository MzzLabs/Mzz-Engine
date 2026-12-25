# Mzz Engine — Mzz Vice 2.0

> **Version courante : Mzz Vice 2.0, basé sur Larp More Better 0.8.1.** Le moteur Larp More Better est utilisé **sans modification** ; Mzz apporte le launcher, la vérification d’intégrité, les profils, les trophées lus dans la sauvegarde et la synchronisation de configuration. Projet expérimental pour RTX 3060 et CPU 6 cœurs/12 threads, avec la Ryzen 5 5500 comme référence.

Le code du launcher et son intégration vivent dans le dépôt séparé [VI-Mzz](https://github.com/MzzLabs/VI-Mzz). Aucune release 2.0 n’est publiée à ce stade ; la validation en jeu reste manuelle.

## Ce que contient ce dépôt

- Les sources du moteur historique Mzz (crates Rust) et leur documentation.
- Une copie de la distribution amont dans `launcher/`, conservée pour référence.
- Les documents de conception, de mesure et d’attribution.

Le jeu, les sauvegardes, les caches, les mesures privées et les logiciels propriétaires à installer séparément ne sont pas inclus.

## Mzz Vice 2.0 — paquet runtime

Le paquet runtime publié par le launcher contient :

| Élément | Valeur |
|---|---|
| Base | **Larp More Better 0.8.1** (GPL-3.0-or-later), archive officielle vérifiée |
| Binaire | `bin/larp.exe` (x86-64-v3) ; l’alias `Grand Theft Auto VI.exe` porte la même empreinte |
| Variante Zen 5 | `bin/larp-znver5.exe`, non utilisée sur Ryzen 5 5500 |
| Cache | époque `v080-a`, `shader_hash` `1b3ed57b…` |
| Manifeste | famille `larp`, mode `verified_copy`, 32 dépendances hachées |
| Profils | référence **Series S** 1080p DLSS Qualité FG off ; **Mzz FG x2** via MFG Unlocker 1.7.3 |
| Données | `LARP_DATA_DIR` et `LARP_CACHE_DIR` propres au profil, sauvegardes copiées et vérifiées |

Détails : [docs/MZZ-VICE-2.0.md](docs/MZZ-VICE-2.0.md).

## Ce que Mzz apporte au launcher

| Domaine | Comportement |
|---|---|
| Trophées | Les 54 drapeaux de récompenses de profil sont lus dans la sauvegarde ; 13 correspondances prouvées sont attribuées, 41 restent non résolues avec leurs preuves. Aucun faux succès. |
| Configuration | La section `[overrides]` de `lmb.toml` est alignée sur le profil de lancement ; les clés inconnues et les fins de ligne sont préservées. |
| Profils | Création et sélection depuis le launcher, isolation par `LARP_DATA_DIR`/`LARP_CACHE_DIR`. |
| Frame Generation | Profil ×2 via MFG Unlocker 1.7.3 (MIT), en plus du profil de référence FG off. |
| Intégrité | SHA-256 du binaire, du manifeste et des dépendances vérifiés avant chaque lancement. |

## Compiler et tester

Prérequis : Rust stable, Visual Studio Build Tools (C++ x64), SDK Windows. Depuis la racine :

```powershell
cargo check --locked
cargo test --release --locked
```

Le moteur n’est pas modifié dans cette version : les builds servent à vérifier l’état des sources, pas à produire un binaire différent de Larp More Better.

## Documentation

- [Mzz Vice 2.0 — paquet runtime](docs/MZZ-VICE-2.0.md)
- [Attribution et provenance](ATTRIBUTION.md)
- [Changelog](CHANGELOG.md)
- [Documentation d’archive de la base historique](README.vodka.md)
- [Launcher VI Mzz](https://github.com/MzzLabs/VI-Mzz)

## Crédits et licence

**GPL-3.0-or-later.** Mzz Vice 2.0 repose sur **Larp More Better 0.8.1**, distribué sous GPL-3.0-or-later et utilisé sans modification ; ses crédits et notices sont conservés dans `bin/legal` du paquet runtime. Les crédits des projets amont et des composants tiers figurent dans [ATTRIBUTION.md](ATTRIBUTION.md).

Grand Theft Auto et les marques associées appartiennent à leurs propriétaires. Ce projet est indépendant et n’est affilié ni à Rockstar Games ni à Take-Two Interactive. Aucune installation du jeu, sauvegarde, cache ou clé privée n’est incluse.
